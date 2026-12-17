# 一台边缘节点天天 NotReady：从 lease 超时查到 k3s-agent 自带负载均衡，最后用星光板做反向隧道

## 事情是怎么被发现的

集群里有个 higress 网关，跑在新加坡的一台 ARM 云主机上，三天里时不时就有请求打不通。最开始看的是网关本身：pod 活着，日志没报错，重启也正常。真正异常的是这个 pod 所在节点 `free-arm-vm`，它每过几十分钟就会跳一次 `NodeNotReady`，而 push 进去的业务 pod 只要 NotReady 超过 5 分钟，就会被整批驱逐重建。

把这三天的现象按时间排一下，规律很清楚：

```bash
# 在控制面看节点最后一次状态翻转与最后一次心跳
$ sudo kubectl get node free-arm-vm -o jsonpath='{range .status.conditions[?(@.type=="Ready")]}{.status} lastTransition={.lastTransitionTime} heartbeat={.lastHeartbeatTime}{"\n"}{end}'
True lastTransition=2026-12-17T03:47:37Z heartbeat=2026-12-17T04:06:20Z
```

`jsonpath` 里我只取 `Ready` 这一条 condition 的三个字段：`status` 是当前状态，`lastTransitionTime` 是状态上一次翻转的时刻（不是心跳更新的时刻，很多人会看错），`lastHeartbeatTime` 是 kubelet 最后一次上报节点状态的时刻。这两个时间差得越远，说明节点越像在“失联边缘”。

再看事件表：

```bash
$ sudo kubectl get events -A --sort-by=.lastTimestamp | grep -iE "NodeNotReady|NodeReady" | tail -5
default   28m   Normal   NodeNotReady   node/free-arm-vm   Node free-arm-vm status is now: NodeNotReady
default   27m   Normal   NodeReady      node/free-arm-vm   Node free-arm-vm status is now: NodeReady
```

这里有两个细节需要知道：`kubectl get events` 默认受 API server 的事件保留期限制（默认 1 小时），所以它只能证明“最近一次翻转”，证明不了三天里翻了多少次；`-A` 不能省，因为节点 NotReady 时每个 pod 都会拥出一条 `NodeNotReady` 警告事件，不指定命名空间会被这些 pod 事件淹掉。

同一分钟，节点上的业务 pod 全部换了新 AGE：

```bash
$ sudo kubectl get pods -A -o wide --field-selector spec.nodeName=free-arm-vm | awk '{print $1,$2,$4,$5}'
higress-system higress-dashboard-backend-6dd7b7b78f-x49fn   23m
higress-system higress-dashboard-frontend-75dcd784f7-l7xcn  23m
llm-system     astra-backend-8444f8cd7-gng6m               23m
redis          redis-69c8f9bfb7-tshd6                      23m
```

AGE 齐刷刷 23 分钟，正好是那次 `NodeNotReady` 跨越 5 分钟后被驱逐重建的时间点。而 `higress-gateway` 这个 pod 是 4 天前起的没动——它是 `system-cluster-critical` 优先级，驱逐器会跳过。所以“网关时好时坏”不是网关的问题，是节点反复掉线、Service LB 的 `svclb` 反向把网关入口摘掉又挂回去。

## 根因在控制面链路上

节点进入 NotReady 的判据，是 kubelet 向 apiserver 续租的 `lease`（`kube-node-lease` 命名空间下与节点同名的对象）超时未更新。租约更新频率是个位数秒级，请求本身很小，只有几十字节，唯一怕的是 RTT 抖动和丢包。

先在两台机器上直接量：

```bash
$ sudo journalctl -u k3s --since "2026-12-17 03:47:00 UTC" --no-pager -o short-iso \
    | grep "free-arm-vm" | grep -cE "Post-timeout|deadline exceeded|UnhandledError"
21
```

```bash
# 在 free-arm-vm 上看 k3s-agent 自己的租约报错，按小时统计
$ sudo journalctl -u k3s-agent --since "3 hours ago" --no-pager -o short-iso \
    | grep -E "Failed to (update|ensure) lease" | cut -c1-13 | uniq -c
     86 2026-12-17T01
    115 2026-12-17T02
    160 2026-12-17T03
```

几个命令细节：

- `--since "2026-12-17 04:47:00 UTC"` 必须带 `UTC`。控制面这台机器的系统时区是 `+08`，我第一次写 `--since "04:47:00"` 没带时区，journalctl 把它当成当地时间（也就是比 UTC 早 8 小时），结果数出来 293 条，纯属自己算错。检查时区这事很值得先做：`date -u` 和 `date` 各看一眼。
- `-o short-iso` 让每行开头是 `2026-12-17T04:41:50+00:00` 这种规整格式，用 `cut -c1-13` 就能按小时分桶计数。
- `grep -c` 只输出计数，贴到文章里比贴一堆日志干净。

数字是很明确的：每小时几十条、上百条 lease 写入超时，而且随小时递增。

再量链路本身：

```bash
# 从控制面 ping 三个 worker 的 tailscale 地址（tailscale ping 走 WireGuard 内部）
$ for ip in 100.105.130.0 100.104.150.19 100.115.214.26; do timeout 12 tailscale ping -c 3 $ip; done
ping "100.105.130.0" timed out
pong from free-arm-vm (100.105.130.0) via 129.221.153.223:41641 in 138ms
pong from gateman-nuc (100.104.150.19) via 120.230.87.122:3876 in 5ms
pong from radxa-cubie-a7a (100.115.214.26) via 120.230.87.122:3955 in 8ms
```

三个 worker：同在家宽的两个节点 5ms、8ms，毫无压力；新加坡这台 3 个包里丢了 1 个，通的那个 138ms。`tailscale ping` 的 `pong ... via <IP>:<port>` 说明走的是直连 UDP 打洞（或者 DERP 中继时你会看到 `via DERP(hkg)`），这一点后面很有用。

把三条公网路径单独测一遍，结论就摆在那了：

| 路径 | 走法 | 实测 |
|---|---|---|
| 新加坡 ↔ 控制面 | 跨境公网，裸 TCP | 232ms，6~14% 丢包 |
| 家宽 ↔ 控制面 | tailscale 直连 | 6~8ms，0% 丢包 |
| 家宽 ↔ 新加坡 | 公网 UDP 41641 | 50ms，0% 丢包 |

问题不在 k3s，不在网关，在这条 232ms + 两位数的丢包率上。10 秒超时的 lease PUT，在这种链路上失败是必然的，不是偶然。

顺便说一个当时把人绕晕的细节。控制面到 nuc 的 tailscale 是 5ms 直连，但新加坡节点到 nuc 的 tailscale 却是：

```bash
# 在 free-arm-vm 上
$ tailscale ping -c 3 100.104.150.19
pong from gateman-nuc (100.104.150.19) via DERP(hkg) in 234ms
pong from gateman-nuc (100.104.150.19) via DERP(hkg) in 251ms
direct connection not established
```

也就是说，原本想“让新加坡节点经 nuc 转发”的方案，如果还是走 tailscale，实际会落到香港的 DERP 中继上，234ms，比直连公网还差。这条路不能用。

## 方案怎么想出来的

摆在面前的选择有三个。

**一是把控制面或者网关搬到同一个区域。** 最彻底，但要动生产控制面，还要迁移数据，不是当天能收场的选项。

**二是在家宽里找个节点做中转。** 家宽到控制面 6ms、到新加坡 50ms，两个方向都好，中转是合理的。问题是“中转”怎么实现。nuc 一开始是首选，理由是它有线千兆；但上面那条 DERP 实测把 nuc + tailscale 的组合否掉了。

**三是反向 SSH 隧道。** 目标很明确：让新加坡节点在**本机**有一个 apiserver 入口，后面的路径由家宽那边去解决，tailscale 完全不参与控制面心跳。

最后选的是第三个。具体做法：

```
free-arm-vm 的 k3s-agent  ──▶  127.0.0.1:6443
                                     ▲  (sshd 的远程转发监听)
starfive（星光板）  ── TCP/22 出站 ─┘   ssh -N -R 127.0.0.1:6443:43.139.214.231:6443
starfive 自己是客户端，隧道的后端目标由它去连：43.139.214.231:6443（控制面公网 IP）
```

为什么不用 nuc 而用星光板？星光板是一台 RISC-V 的小板子，跑着 AList，负载 0.6、内存用了 700M、连续开机 49 天，比 nuc（上面跑着 k3s worker、还有一堆容器）更安静，做个只占几 MB 的 ssh 隧道毫无压力。要求只有三个，都实测过：到控制面公网 6.2ms / 0% 丢包、TCP 22 到新加坡通、`AllowTcpForwarding yes`。

反向隧道里有个容易搞混的地方：`-R` 的 `目标地址:端口` 是在**客户端**那侧解析并连接的，不是服务端。所以写 `-R 127.0.0.1:6443:43.139.214.231:6443` 的含义是“在新加坡那台机器上听 127.0.0.1:6443，有连接就打回星光板，由星光板去连 43.139.214.231:6443”。

星光板还有个坑。它的 tailscaled 是这么跑的：

```bash
$ ps -eo pid,cmd | grep tailscaled
31638 /usr/sbin/tailscaled --state=/var/lib/tailscale/tailscaled.state --socket=/run/tailscale/tailscaled.sock --port=41641 --tun=userspace-networking
$ ip -4 addr show tailscale0
Device "tailscale0" does not exist.
$ sudo ip route get 100.77.64.95
100.77.64.95 via 10.0.1.1 dev br0 src 10.0.1.227
```

`--tun=userspace-networking` 是“用户态网络模式”：不创建 TUN 设备，也就没有 `tailscale0` 网卡，内核路由表里没有 100.64.0.0/10 这条路由。`tailscale status` 里它照样显示 `active; direct`，但那是 tailscaled 自己的连接状态，不代表进程能直接用 `100.x` 地址发起连接。这就是为什么隧道目标不能写控制面的 tailscale IP `100.77.64.95:6443`，只能写公网 IP。

## 落地脚本与每一条命令

正式跑的时候我把步骤写成了脚本 `relay-starfive-apiserver.sh`，一共五步。核心命令逐条拆开看。

**第一步，把星光板的公钥放进新加坡节点的 `authorized_keys`。** 反向隧道的 ssh 客户端在星光板，它得能免密登进新加坡节点。原来新加坡节点的 `authorized_keys` 里 8 把钥匙，没有一把是星光板的（用 `ssh-keygen -lf` 比对指纹确认过），所以要先追加一行，写之前 `cp` 备份：

```bash
grep -qF 'AAAAIMQTnWnnlit15BjmpsBuve7ZGwCxF7YJ5LZKYt/whnlc' ~/.ssh/authorized_keys || {
  cp ~/.ssh/authorized_keys ~/.ssh/authorized_keys.bak-$(date +%Y%m%d-%H%M%S)
  echo 'ssh-ed25519 AAAA...whnlc gateman@starfive' >> ~/.ssh/authorized_keys
}
```

**第二步，在星光板上建 systemd 单元。** 隧道必须常驻，光跑一个 `ssh -R` 手工会话断一次就完了：

```ini
[Unit]
Description=Reverse SSH relay: master k3s apiserver -> OCI 127.0.0.1:6443
After=network-online.target tailscaled.service
Wants=network-online.target

[Service]
User=gateman
ExecStart=/usr/bin/ssh -N -T -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=10 -o ServerAliveCountMax=3 \
  -o StrictHostKeyChecking=accept-new -i /home/gateman/.ssh/id_ed25519 \
  -R 127.0.0.1:6443:43.139.214.231:6443 gateman@129.221.153.223
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

这里的每个选项都不是随手写的：

- `-N` 不执行远端命令，`-T` 不要分配 pty，这是一个纯转发连接，不需要 shell。
- `-o BatchMode=yes` 禁止任何交互式提问（密码、host key 确认）。systemd 环境没有 tty，一旦 ssh 想弹一句确认，服务就永久挂住。
- `-o ExitOnForwardFailure=yes` 如果远程监听没绑上（比如端口被占），直接退出让 `Restart=always` 重来，而不是“连着但没转发”那种看起来 active 的假活。
- `-o ServerAliveInterval=10 -o ServerAliveCountMax=3`：每 10 秒发一次保活，连续 3 次没响应（30 秒）就认为死链，断开重连。家宽的 NAT 表项也有老化时间，没有保活的话连接会“静默死亡”。
- `-o StrictHostKeyChecking=accept-new` 第一次连接自动接受 host key（已写进 `known_hosts`），之后如果对方指纹变了就拒绝——不用关闭校验，比 `StrictHostKeyChecking=no` 安全。
- `Restart=always` 加上 `RestartSec=5`，保证任何原因退出后 5 秒自愈。

**第三步，在新加坡节点验证隧道通了。** 这里踩了个小坑，见后文。

**第四步，改 `K3S_URL` 并关掉 agent 自带的负载均衡。** 见下一节，这是整个方案里最关键的一步。

**第五步，验收。**

## 两个小坑

**坑一：`/livez` 返回 401，不是隧道坏了。** 最初的验证写的是判断 `curl -sk https://127.0.0.1:6443/livez` 的输出等于 `ok`，结果脚本直接判定“隧道不通”中止了。其实 k3s 的 `/livez` 是要认证的，匿名请求会得到：

```bash
$ curl -sk https://127.0.0.1:6443/livez
{
  "kind": "Status",
  "apiVersion": "v1",
  "metadata": {},
  "status": "Failure",
  "message": "Unauthorized",
  "reason": "Unauthorized",
  "code": 401
}
```

能拿到这份 JSON，恰恰说明 TCP 通了、TLS 握手过了、apiserver 应答了。验证条件改成“HTTP 状态码是 401 或 200 就算通”：

```bash
code=$(curl -sk -m 5 -o /dev/null -w '%{http_code}' https://127.0.0.1:6443/livez || echo 000)
[ "$code" = "401" ] || [ "$code" = "200" ]
```

**坑二：`remote port forwarding failed for listen port 6443`。** 我在星光板上手工试跑 `ssh -v -R ...` 时看到这句，第一反应是“新加坡那边 6443 被占了”。查一下：

```bash
$ sudo ss -ltnp | grep 6443
LISTEN 0 128 127.0.0.1:6443 0.0.0.0:* users:(("sshd",pid=1218583,fd=7))
```

监听者是个 `sshd`，进程启动时间正好是 systemd 单元启动的那一秒，对端地址还是星光板的家宽 IP。也就是说 systemd 起的那条隧道早就把端口占了、监听是好的，是我手工又跑了一遍才失败。判断“端口被谁占”的时候，光看 `ss -ltnp` 不够，得看进程是什么、监听在哪个地址、对端是谁。

另外有个观感上的坑：改了 `ExecStart` 重启之后 `systemctl is-active k3s-agent` 会先显示 `activating` 一两分钟才变 `active`，因为 k3s 的 unit 是 `Type=notify`，它在等 kubelet 注册完成的信号。这不是失败，等一等就好，别急着回滚。

## 最关键的坑：只改 K3S_URL 不够

这一步我修了两次才真正生效，值得单独讲。

新加坡节点的 unit 是这样读配置的：

```bash
$ systemctl cat k3s-agent | grep EnvironmentFile
EnvironmentFile=-/etc/default/k3s-agent
EnvironmentFile=-/etc/sysconfig/k3s-agent
EnvironmentFile=-/etc/systemd/system/k3s-agent.service.env
```

前面那个 `-` 表示文件不存在就忽略。`K3S_URL` 就是从 `k3s-agent.service.env` 里读的：

```bash
sudo sed -i "s|^K3S_URL=.*|K3S_URL='https://127.0.0.1:6443'|" /etc/systemd/system/k3s-agent.service.env
sudo systemctl daemon-reload
sudo systemctl restart k3s-agent
```

重启之后看日志，k3s-agent 确实“认”了这个地址：

```
level=info msg="Updated load balancer k3s-agent-load-balancer default server: 127.0.0.1:6443"
level=info msg="Running load balancer k3s-agent-load-balancer 127.0.0.1:6444 -> [] [default: 127.0.0.1:6443]"
```

看起来完美，但 lease 还是照样超时。看一眼进程实际建的连接：

```bash
$ sudo ss -tnp | grep k3s-agent | awk '{print $5}' | sort | uniq -c
      6 100.77.64.95:6443
      4 127.0.0.1:6444
```

六条连接全跑回 `100.77.64.95:6443` 去了，一条都没走本机隧道。

原因是 k3s agent 里有个客户端侧的负载均衡器（本地端口 6444），启动后还会执行一步 `Getting list of apiserver endpoints from server`：它从集群里 `kubernetes` Service 的 Endpoints 拿到 apiserver 的真实地址列表，然后把 6444 的后端换成这些地址。集群里那个 Endpoints 指向的当然是控制面节点的内网 tailscale 地址 `100.77.64.95:6443`。于是 `K3S_URL` 只影响第一跳的引导，之后全被 LB 接管，又回到那条 232ms 的链路上。

解决方法是把这个客户端 LB 关掉，让 agent 直接连 `K3S_URL`：

```bash
$ k3s agent --help | grep -i 'apiserver-lb'
--disable-apiserver-lb  (agent/networking) (experimental) Disable the agent's client-side
   load-balancer and connect directly to the configured server address (default: false)
```

改 `ExecStart` 之前先备份：

```bash
sudo cp /etc/systemd/system/k3s-agent.service /etc/systemd/system/k3s-agent.service.bak-$(date +%Y%m%d-%H%M%S)
sudo sed -i 's|^ExecStart=/usr/local/bin/k3s agent|ExecStart=/usr/local/bin/k3s agent --disable-apiserver-lb|' /etc/systemd/system/k3s-agent.service
sudo systemctl daemon-reload && sudo systemctl restart k3s-agent
```

再数一次：

```bash
$ sudo ss -tnp | grep k3s-agent | awk '{print $5}' | sort | uniq -c
      4 127.0.0.1:6443
      1 100.77.64.95:6443
```

四条主连接已经走 `127.0.0.1:6443`（本机隧道），剩下那一条是 k3s 自己的 remotedialer：

```
level=info msg="Remotedialer connected to proxy" url="wss://100.77.64.95:6443/v1-k3s/connect"
```

这条是 apiserver 反向连 kubelet 用的 websocket 通道（`kubectl logs/exec` 走它），不走 lease 更新，留着不影响心跳。要是以后嫌它抖，可以单独再处理，跟这次的问题不是一回事。

## 走过的弯路：iptables 把 100.77.64.95 拐到 127.0.0.1

在找到 `--disable-apiserver-lb` 之前，我先试的路子是“不动 agent，改路由”：在本机把发往 `100.77.64.95:6443` 的包 DNAT 到 `127.0.0.1:6443`，这样 LB 学回来的地址也能被隧道吃掉。

```bash
sudo iptables -t nat -A OUTPUT -d 100.77.64.95 -p tcp --dport 6443 -j DNAT --to-destination 127.0.0.1:6443
```

`OUTPUT` 链只处理本机自己发出的包（脚本是本地跑的 curl / agent 自己发起连接，所以放这里而不是 `PREROUTING`）。规则加上去，计数器却在涨而连接不通：

```bash
$ curl -sk -m 6 -o /dev/null -w "http=%{http_code} t=%{time_total}s\n" https://100.77.64.95:6443/livez
http=000 t=6.002410s
$ sudo iptables -t nat -L OUTPUT -n -v | grep 6443
2  120  DNAT  tcp -- 0.0.0.0/0  100.77.64.95  tcp dpt:6443 to:127.0.0.1:6443
```

2 个包 120 字节被改写了，就是连不上。为了确认是 DNAT 机制的问题还是目标 IP 的问题，做了个对照：临时起一个 python 监听 `127.0.0.1:6999`，把规则换到 `1.2.3.4:6999` 再连——通了。说明 DNAT 本身没问题，问题出在 100.64.0.0/10 这个 tailscale 网段上（改完目的地址后重路由的路径没落到 loopback）。补 `POSTROUTING` 的 `SNAT --to-source 127.0.0.1` 也没用，换 `REDIRECT --to-ports 6443` 也一样。

试错规则最后都 `-D` 删掉了：

```bash
sudo iptables -t nat -D OUTPUT -d 100.77.64.95 -p tcp --dport 6443 -j DNAT --to-destination 127.0.0.1:6443
sudo iptables -t nat -L OUTPUT -n -v | grep 6443   # 应无输出
```

回头看，这条弯路其实不亏：正是它逼着我去读 `k3s agent --help`，才发现了 `--disable-apiserver-lb` 这个更干净的开关。

## 证书与验收

隧道搭起来之后，agent 连的是 `https://127.0.0.1:6443`，TLS 校验能不能过？不用动控制面证书，先验一眼 SAN：

```bash
$ echo | openssl s_client -connect 127.0.0.1:6443 2>/dev/null | openssl x509 -noout -ext subjectAltName
X509v3 Subject Alternative Name:
    DNS:kubernetes
    DNS:kubernetes.default
    DNS:localhost
    DNS:vm-0-2-debian
    IP Address:10.43.0.1
    IP Address:100.77.64.95
    IP Address:127.0.0.1
    IP Address:43.139.214.231
```

证书里本来就有 `127.0.0.1`（k3s 默认带），所以 agent 的 TLS 校验直接过，`openssl s_client` 从隧道拿到的也是同一张证书。

改完之后逐项验收：

```bash
# 节点状态与心跳
$ sudo kubectl get node free-arm-vm
NAME          STATUS   ROLES    AGE    VERSION
free-arm-vm   Ready    <none>   136d   v1.36.2+k3s1

# 租约是不是真的在续（这个时间应该是“当前时间”）
$ sudo kubectl get lease free-arm-vm -n kube-node-lease -o jsonpath='{.spec.renewTime}'
2026-12-17T05:32:09.357100Z

# 改后累计的超时类报错（04:47 UTC 起）
$ sudo journalctl -u k3s --since "2026-12-17 04:47:00 UTC" --no-pager -o short-iso \
    | grep "free-arm-vm" | grep -cE "Post-timeout|deadline exceeded|UnhandledError"
0

# 网关的 LB IP 列表保持 3 个，不再被摘掉挂回
$ sudo kubectl get svc -n higress-system higress-gateway -o jsonpath='{.status.loadBalancer.ingress[*].ip}'
100.104.150.19 100.105.130.0 100.77.64.95
```

对着改之前的数据看：控制面侧超时错误从 **21 条/小时** 变 **0**；节点从“几十分钟跳一次 NotReady、跳一次就驱逐一轮 Pod”变成长时间保持 Ready、pod `RESTARTS 0`、AGE 不再重置；`higress-gateway` 的入口 IP 也不再反复摘挂。改后连续观察 46 分钟，`lease.renewTime` 一直是当前秒、累计报错 0 条。

## 最终架构

```mermaid
flowchart LR
    subgraph HOME["家庭宽带内网 10.0.1.0/24"]
        SF["星光板 starfive · RISC-V<br/>10.0.1.227 · 100.95.20.57<br/>tailscaled 用户态模式，无 tailscale0 网卡"]
        NUC["NUC · 10.0.1.113<br/>100.104.150.19"]
        RADXA["Radxa · 10.0.1.22<br/>100.115.214.26"]
    end

    subgraph OCI["海外节点 · 新加坡区 ARM 云主机"]
        AGENT["free-arm-vm · k3s agent<br/>公网 129.221.153.223<br/>tailscale 100.105.130.0"]
        LISTEN["sshd 远程转发监听<br/>127.0.0.1:6443"]
        WORK["业务 Pod<br/>higress-gateway / kong / redis"]
    end

    subgraph CP["控制面 · 华南区 Lighthouse"]
        MASTER["vm-0-2-debian · k3s server<br/>公网 43.139.214.231:6443<br/>tailscale 100.77.64.95"]
    end

    SF -->|"TCP 22 出站 50.2ms 0% 丢包<br/>ssh -N -R 127.0.0.1:6443:43.139.214.231:6443"| LISTEN
    AGENT -->|"K3S_URL=https://127.0.0.1:6443<br/>--disable-apiserver-lb"| LISTEN
    LISTEN -->|"隧道后端 6.2ms 0% 丢包"| MASTER
    AGENT --- WORK
    AGENT -.->|"旧路径 231ms 8% 丢包"| MASTER
    NUC -.->|"tailscale 5ms"| MASTER
    RADXA -.->|"tailscale 8ms"| MASTER
```

图里那条虚线就是被替换掉的旧路径：`free-arm-vm` 直接用 tailscale 连 `100.77.64.95:6443`，和另外两个家宽节点共享同一条跨境出口，RTT 231ms、8% 丢包。现在心跳走的是实线：新加坡 → 星光板（家宽 50ms）→ 控制面公网（6ms），全程 0% 丢包；而 nuc 和 Radxa 依旧保留原来的 tailscale 直连，没受任何影响。

## 回滚和后续

所有改动都留了备份，回滚脚本也是现成的：

```bash
# 星光板：停用并移除隧道单元
sudo systemctl disable --now k3s-apiserver-relay
sudo rm -f /etc/systemd/system/k3s-apiserver-relay.service && sudo systemctl daemon-reload

# 新加坡节点：K3S_URL 改回 100.77.64.95:6443，去掉 --disable-apiserver-lb，重启 agent
sudo sed -i "s|^K3S_URL=.*|K3S_URL='https://100.77.64.95:6443'|" /etc/systemd/system/k3s-agent.service.env
sudo sed -i 's| --disable-apiserver-lb||' /etc/systemd/system/k3s-agent.service
sudo systemctl daemon-reload && sudo systemctl restart k3s-agent
```

剩下的问题是那条 remotedialer 的 `wss://100.77.64.95:6443/v1-k3s/connect` 还在走跨境公网。它和 lease 不是同一回事，目前没影响；真要彻底消掉，可以考虑在控制面把这两个地址都通告成内网可达的形式，或者同样把它引到隧道口——这属于下一个话题了。

这次排障最值得记的两点：一是 `K3S_URL` 在 k3s agent 里不是“最终连哪个 apiserver”，agent 的客户端负载均衡会从集群 Endpoints 里重新学地址，改 `K3S_URL` 必须配 `--disable-apiserver-lb` 才算关掉；二是测 tailscale 通断时 `tailscale ping` 的 `via DERP(...)` 比单纯看 `tailscale status` 里的 `active` 有用得多，`status` 那么写只说明它连着控制面，不代表它在走直连、也不代表延迟能用。
