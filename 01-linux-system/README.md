## 🎯 学习重点

- select → epoll → io_uring 进化树
- socket 栈 + backlog
- CPU 调度 → context switch

## 展示重点

> 从 “为什么卡住” 角度写文章
> 展示 perf flamegraph
> 展示 syscall trace

## 项目梯度

### Level 1

写 epoll echo server

### Level 2

对比 select/epoll/io_uring 性能

### Level 3

生产级 echo server + tracing
