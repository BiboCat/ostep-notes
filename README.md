# OSTEP 读书笔记

用我自己的话把 [*Operating Systems: Three Easy Pieces*](https://pages.cs.wisc.edu/~remzi/OSTEP/) 讲一遍。

不是译本，也不是知识总结，是读到哪儿、想到哪儿就记到哪儿；想不通的地方就原地留着。

笔记体现的是我自己的思考方式，并且说法和结论不一定全对，仅供参考。

有C语言基础读这本书会好一些。

## 目录

**第一部分：CPU 虚拟化**

| 章   | 主题                                                | 笔记                                                                                             |
| --- | ------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 4   | 进程抽象 The Abstraction: The Process                 | [process.md](./CPU-Virtualization/4-Processes/process.md)                                      |
| 5   | 进程API Interlude: Process API                      | [ProcessesAPI.md](./CPU-Virtualization/5-ProcessesAPI/ProcessesAPI.md)                         |
| 6   | 受限直接执行 Mechanism: Limited Direct Execution        | [Direct-Execution.md](./CPU-Virtualization/6-Direct-Execution/Direct-Execution.md)             |
| 7   | CPU调度引入 Scheduling: Introduction                  | [CPU-Scheduling.md](./CPU-Virtualization/7-CPU-Scheduling/CPU-Scheduling.md)                   |
| 8   | MLFQ算法 Scheduling: The Multi-Level Feedback Queue | [Multi-level-Feedback.md](./CPU-Virtualization/8-Multi-level-Feedback/Multi-level-Feedback.md) |
| 9   | 份额分配调度 Scheduling: Proportional Share             | [Lottrty-Scheduling.md](./CPU-Virtualization/9-Lottrty-Scheduling/Lottrty-Scheduling.md)       |

**第二部分：内存虚拟化**

| 章   | 主题                                            | 笔记                                                                                                                            |
| --- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 13  | 地址空间 The Abstraction: Address Spaces          | [Address-Spaces.md](./Memory-Virsualization/13-Address-Spaces/Address-Spaces.md)                                              |
| 14  | 内存API Interlude: Memory API                   | [Memory-API.md](./Memory-Virsualization/14-Memory-API/Memory-API.md)                                                          |
| 15  | 地址转换 Mechanism: Address Translation           | [Address-Translation.md](./Memory-Virsualization/15-Address-Translation/Address-Translation.md)                               |
| 16  | 分段 Segmentation                               | [Segmentation.md](./Memory-Virsualization/16-Segmentation/Segmentation.md)                                                    |
| 18  | 分页引入 Paging: Introduction                     | [Introduction-to-Paging.md](./Memory-Virsualization/18-Introduction-to-Paging/Introduction-to-Paging.md)                      |
| 19  | 快速转换 (TLB) Paging: Faster Translations (TLBs) | [Translation-Lookaside-Buffers.md](./Memory-Virsualization/19-Translation-Lookaside-Buffers/Translation-Lookaside-Buffers.md) |
| 20  | 更小的页表 Paging: Smaller Tables                  | [Advanced-Page-Tables.md](./Memory-Virsualization/20-Advanced-Page-Tables/Advanced-Page-Tables.md)                            |
| 21  | 交换机制 Beyond Physical Memory: Mechanisms       | [Swapping-Mechanisms.md](./Memory-Virsualization/21-Swapping-Mechanisms/Swapping-Mechanisms.md)                               |

**第三部分：并发**

| 章   | 主题                                 | 笔记                                                                                                |
| --- | ---------------------------------- | ------------------------------------------------------------------------------------------------- |
| 26  | 并发与线程 Concurrency: An Introduction | [Concurrency-and-Threads.md](./Concurrency/26-Concurrency-and-Threads/Concurrency-and-Threads.md) |
| 27  | 线程API Interlude: Thread API        | [Thread-API.md](./Concurrency/27-Thread-API/Thread-API.md)                                        |
| 28  | 锁 Locks                            | [Locks.md](./Concurrency/28-Locks/Locks.md)                                                       |
| 30  | 条件变量 Condition Variables           | [Condition-Variables.md](./Concurrency/30-Condition-Variables/Condition-Variables.md)             |
| 31  | 信号量 Semaphores                     | [Semaphores.md](./Concurrency/31-Semaphores/Semaphores.md)                                        |

🚧 表示这篇还没写完，会在原文件上接着补，不另开新文件。

## 声明

个人学习笔记，非官方中文版，也不是译本。书中概念、图示与原文，版权归 Remzi H. Arpaci-Dusseau 和 Andrea C. Arpaci-Dusseau 所有。

本笔记文字采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 许可。
