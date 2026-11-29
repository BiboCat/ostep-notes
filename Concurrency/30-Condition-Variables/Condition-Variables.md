#### 零、另一个问题，等待

线程的关系有两种，除了竞争，还有等待。

竞争的解决办法是锁，那等待呢？等待对应的线程API是`join()`，一个线程休眠直到另一个指定的线程结束，怎么实现呢？

本章CRUX：如何在多线程程序中等待某个条件成立？

#### 一、基本机制

条件变量`Condition Variables`，简称`CV`。原文原话定义是：

> A condition variable is an **explicit queue** that threads can put themselves on when some state of execution is not as desired.

`explicit queue`说明，`CV`的本体是一条队列，队列里面放的是睡眠的线程。它不存条件，就是一个线程队列，除了线程，什么也不存。

了解了`CV`，咱们就可以直接了解等待机制的基础逻辑了：

- 线程A主动进入`CV`中睡眠，等待B结束后，B在`CV`中把A唤醒。
  
  - 线程A通过`wait`，把自己放进某个`CV`中睡眠，排队尾；
  
  - 线程B通过`signal`，叫醒某个`CV`的**某个**线程，通常为队首；
  
  - 注意队尾入睡和随机唤醒的机制，要保证B指定唤醒A，需要程序调整好逻辑，让A成为这个`CV`中的唯一等待者。

- `CV`是多个线程间共用的数据结构，有多个，**必须按照"话题"划分**，以应对队列机制。这个所谓的"话题"，叫做**谓词**。
  
  - 谓词是一个条件表达式，用来"描述某个**状态**，现在成立了么？"
- `wait`和`signal`不直接检查谓词，它们只是对`CV`的操作；即谓词不会影响它们的调用，**这部分逻辑由程序的条件判断语句完成**，条件判断与谓词直接相关，按实际需求设定。

无论是"需要程序调整好逻辑"，还是"由程序的条件判断语句完成"，都说明了在`CV`这种**自身没有强约束的结构**下，**需要额外的代码逻辑实现等待**。

而后会讨论，使用`wait`、`signal`、`CV`有什么"纪律"？
并且线程间的关系有多种，各种情况下怎么写这些额外的代码逻辑？

#### 二、最简单的例子：A等待B结束

**场景：**线程A想要等待线程B运行结束后唤醒睡眠的自己。

**谓词：**变量`done`是否为1，0表示还在跑，1表示已结束，初值0。

**`signal`的纪律：**负责唤醒的线程，在谓词发生任何变化时，都将调用`signal`唤醒线程。表示谓词变化了，但**不承诺**谓词达到了等待线程想要的状态。

**`wait`的纪律：**`wait`必须用`while`判断，`while`的条件写谓词的否定；即谓词肯定前，一直反复睡眠。表示等待线程每次醒来检查一次谓词，以自己的标准为主，**不轻信**唤醒。

来看代码：

```c
typedef struct {
    pthread_mutex_t lock;
    pthread_cond_t  cv;
    int             done;//谓词：0=还在跑, 1=已结束。初值 0
    int             result; // B 的产出
} task_t;

//B侧：被等的线程
void *worker(void *arg) {
    task_t *t = arg;

    t->result = compute();          //干活，期间不碰共享状态

    pthread_mutex_lock(&t->lock);      //拿锁
    t->done = 1;                       //改谓词
    pthread_cond_broadcast(&t->cv);    //谓词发生变化，通知
    pthread_mutex_unlock(&t->lock);    //放锁

    return NULL;
}

//A侧：等的线程
int join(task_t *t) {
    pthread_mutex_lock(&t->lock);          //拿锁
    while (!t->done)                       //循环重检
        pthread_cond_wait(&t->cv, &t->lock);  //放锁+睡+重新拿锁
    int r = t->result;                     //此刻 done 成立且持锁
    pthread_mutex_unlock(&t->lock);        //放锁
    return r;
}
```

很明显，上述代码有两个问题：

①`broadcast`是特殊的`signal`，只不过它把`CV`中所有睡眠的线程都叫醒。
②代码中涉及大量关于锁的内容，这个后面说。

此外，其实这个例子并不是那么好，毕竟谓词状态很确定，不会经常变化——这就没有体现`signal`不承诺、`wait`不轻信的纪律了。

---

未完待续！
