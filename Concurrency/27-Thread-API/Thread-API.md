#### 零、工具章——线程API

在讨论解决线程互斥竞争和等待的问题之前，本章讨论了有关线程的API——*因此本章是一个工具章，可以大致了解一下，但不用深究。*

上一章中，我们知道，进程是资源容器，线程才是被调度执行的单位，并且在单线程进程中，线程和进程身份重叠。进程API我们了解，是内核开放给程序的关于进程的接口，是一些系统调用；那么线程API，也应该是内核开放给程序的关于线程接口。

#### 一、创建线程

`Pthread_create`创建一个线程，结构如下：

```c
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start_routine)(void *), void *arg);
```

**参数：**

| 参数              | 类型                       | 作用                             | 怎么给             |
| --------------- | ------------------------ | ------------------------------ | --------------- |
| `thread`        | `pthread_t *`            | **出参**，存放线程的"身份证"，后续 `join` 要用 | `&p`            |
| `attr`          | `const pthread_attr_t *` | 属性：栈大小、调度优先级等                  | 绝大多数 `NULL`     |
| `start_routine` | 函数指针                     | 新线程**从哪个函数开始跑**                | `mythread`（函数名） |
| `arg`           | `void *`                 | 传给那个函数的**唯一**参数                | 取地址，或 `NULL`    |

**返回值**：0成功；失败返回错误码。

**注意**：

- 新线程**有自己独立的栈**，但**共享整个地址空间**（堆、全局变量、fd 表都借）
- 不复制父执行流：新线程**从 `start_routine` 入口开始**，不是从 `create` 返回处继续
- 创建后可能立刻开跑，也可能先排队等调度——**不确定**
- `void *` 的意义：参数和返回值都能装任意类型

#### 二、等待线程

`pthread_join`等待一个线程完成后合并它，结构如下：

```c
int pthread_join(pthread_t thread, void **value_ptr);
```

**参数**：

| 参数          | 作用               | 怎么给                        |
| ----------- | ---------------- | -------------------------- |
| `thread`    | 等哪个线程            | 直接传 `p`（值，不是地址）            |
| `value_ptr` | **二级指针**，用来接收返回值 | `(void **)&rvals` 或 `NULL` |

**返回值**：0成功；失败返回错误码。

**注意**：

- **阻塞**，直到目标线程终止
- 回收线程资源（等价于"收尸"，不做就泄漏）

#### 三、拿锁/解锁

`pthread_mutex_lock`和`pthread_mutex_unlock`，线程获得锁和释放锁（锁是什么，目前章节还没介绍，所以看看就好）：

```c
int pthread_mutex_lock(pthread_mutex_t *mutex);
int pthread_mutex_unlock(pthread_mutex_t *mutex);
```

**参数**：锁的**地址**（所以写 `&lock`，不是 `lock`）。

**返回值**：0 成功；失败返回错误码。

**注意**（仅作记录）：

- 锁必须初始化；返回值必须检查

- 无竞争时，`lock` 就是一条原子指令（CAS），**不进内核**；有竞争才 `futex` 睡眠

#### 四、锁的初始化/销毁

**代码**：

```c
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;        // 静态
int pthread_mutex_init(pthread_mutex_t *mutex, const pthread_attr_t *attr);  // 动态
int pthread_mutex_destroy(pthread_mutex_t *mutex);
```

**参数**：`init` 给锁地址 + 属性（一般 `NULL`）；`destroy` 给锁地址。

**返回值**：0 成功；失败返回错误码。

**注意**：

- 静态方式在**编译期**就把锁设成默认值，零运行时开销

- 动态方式在**运行时**调用，可带属性；用完要 `destroy`

#### 五、不等待尝试拿锁

**代码**：

```c
int pthread_mutex_trylock(pthread_mutex_t *mutex);
int pthread_mutex_timedlock(pthread_mutex_t *mutex, struct timespec *abs_timeout);
```

**参数**：`timedlock` 的第二个是**绝对时间**（不是相对时长，注意这个坑）。

**返回值**：成功 0；拿不到返回 `EBUSY`；超时返回 `ETIMEDOUT`。

**注意：**

- `trylock`：拿不到**立刻失败**，不阻塞

- `timedlock`：等到超时或拿到，谁先到算谁

- **`timeout = 0` 就退化成 `trylock`**

#### 六、睡觉等锁

**代码**：

```c
int pthread_cond_wait(pthread_cond_t *cond, pthread_mutex_t *mutex);
int pthread_cond_signal(pthread_cond_t *cond);
```

**参数**：

- `wait`：`cond`（哪个呼叫器）+ `mutex`（**你手上那把锁**，此刻已被你 `lock` 住）
- `signal`：只要 `cond`

**返回值**：0 = 成功；失败返回错误码。

**注意**：

- `wait` = 原子地【**放开锁** + **睡**】，醒来【**重新拿锁**】后才返回 → 所以返回时**锁在你手上**
- 必须带锁：抱着锁睡，对方就进不来改条件、也进不来叫你，**睡死**
- **用 `while` 不用 `if`**：可能被误唤醒，醒来要**再看一眼**
- `signal` 时没人在等 → **什么也不做，不报错**

#### 七、总结

本章放在这里太不合适了，而且本身是工具章——所以就快速跳过了！
先着重于理解，这些应用的等完整知识框架建立后再结合实际项目学习。
