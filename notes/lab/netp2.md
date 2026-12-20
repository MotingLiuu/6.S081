# recv(int dport, int *src, short *sport, char *buf, int maxlen)

recv check the registed ports
1. If dport is registed.
    a. If there is a UDP packet in queue, copy maxlen bytes to *buf
    b. If not, sleep.
2. else dport has not been registed, just panic.


## 整理：参数与流程

**参数**
- `dport`: 目标端口，用来在已注册端口表中查找
- `src`: 出参，回填发送方 IP
- `sport`: 出参，回填发送方端口
- `buf` / `maxlen`: 接收缓冲区与最大拷贝长度
- 返回值: 实际拷贝的字节数

**流程（两条分支）**
1. `dport` 已注册
   - a. 队列里有 UDP 包 → 拷贝最多 `maxlen` 字节到 `buf`
   - b. 队列里没有 → sleep
2. `dport` 未注册 → panic

## 同步设计（由你的标注整理）

- 每个 port 的 queue 配一把 spinlock，防止多个线程同时修改 queue
- 队列为空时，在这把 spinlock 上 sleep
- 每当有该 port 的 packet 到达，wakeup 所有睡在这把 spinlock 上的线程

## 图示

```text
        recv(dport, *src, *sport, buf, maxlen)
                        │
                        ▼
        ┌──── 查端口表: dport 已注册? ────┐
        │                                │
     已注册                            未注册
        │                                │
        ▼                                ▼
  acquire port.queue.lock              panic
        │
        ▼
   ┌──── 队列里有 UDP 包? ────┐
   │                          │
 有包                        没包
   │                          │
   ▼                          ▼
取出一个包            在该 port 的 spinlock 上 sleep
   │                          │
   │                          │ ◄── 该 port 的包到达: 入队 + wakeup
                              | If the queue is full, panic
   │                          │
   │                          └──► 醒来后重新检查队列
   │
   ▼
拷贝 min(maxlen, 包长度) 字节 → *buf
   │
   ▼
用包头回填 *src、*sport
   │
   ▼
释放该包，返回实际拷贝的字节数
```
