# OpenResty System Labs

> 一个面向 **系统级后端 / OpenResty / 动态追踪 / 运行时工程** 的长期学习与实验仓库。
>
> 目标不是“会用框架”，而是 **理解系统、掌控性能、驯服复杂性**。

## 我是谁

- 后端 / 系统方向工程师
- 对运行时、调试、性能、可观测性有强烈兴趣
- 希望向 **OpenResty / Nginx / VM / eBPF** 方向持续深入

## 为什么有这个仓库

传统后端学习路径：

- 框架 → API → 业务

而这个仓库关注的是：

- **语言运行时如何工作**
- **请求在系统中如何流动**
- **性能瓶颈如何被发现与解释**
- **如何让“机器帮我们调试和分析”**

## 仓库结构

本仓库按「从底层到运行时再到可观测性」组织：

- C 语言与运行时基础
- Linux 系统与网络
- Nginx / OpenResty 内部机制
- LuaJIT / VM / JIT
- 调试、性能分析与 eBPF
- 多语言运行时可观测性

每个目录都包含：

- ✅ 可运行代码
- ✅ 调试 / 性能分析过程
- ✅ README 形式的总结

## 学习原则

- **Everything is code**：笔记不如实验
- **Debug first**：先能复现、再谈优化
- **Read the source**：源码是第一文档
- **留下痕迹**：记录你的思考路径

## 你能在这里看到什么

- OpenResty 请求生命周期分析
- LuaJIT JIT 行为与性能对比
- 使用 eBPF 跟踪 Nginx / JVM / Node.js
- 用 perf / gdb 解释“为什么慢”

## 当前进度

- [x] C runtime & memory
- [ ] Linux network & scheduler
- [ ] Nginx / OpenResty
- [ ] LuaJIT internals
- [ ] eBPF observability

---

欢迎对系统、性能和调试同样着迷的人交流 👋
