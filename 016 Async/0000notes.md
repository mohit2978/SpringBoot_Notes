# Spring `@Async`

`@Async` runs a method on a **different thread, in the background**. The caller doesn't wait: it goes on immediately, while a thread from a managed thread pool does the work.

**Everyday example:** you order a coffee, get a number, and sit down. You don't stand at the counter until the coffee is ready.

**Contents**

1. [Why use `@Async`?](#1-why-use-async)
2. [First example](#2-first-example)
3. [How it works inside](#3-how-it-works-inside)
4. [How a thread pool grows](#4-how-a-thread-pool-grows)
5. [The default pool, and why it is a problem](#5-the-default-pool-and-why-it-is-a-problem)
6. [Which executor is used? The 4 use cases](#6-which-executor-is-used-the-4-use-cases)
7. [Several pools for different work](#7-several-pools-for-different-work)
8. [Return types](#8-return-types)
9. [Exceptions](#9-exceptions)
10. [Tomcat threads and async threads](#10-tomcat-threads-and-async-threads)
11. [The self-invocation trap](#11-the-self-invocation-trap)
12. [More rules and traps](#12-more-rules-and-traps)
13. [`@Async` compared with other options](#13-async-compared-with-other-options)
14. [Key points](#14-key-points)
15. [Interview questions](#15-interview-questions)

---

## 1. Why use `@Async`?

Normally, all steps of an HTTP request run one after the other on the same thread. If one step is slow (sending an email, calling another API, creating a report, writing an audit log), the client waits for all of it.

![Sync vs async](svgs/01-sync-vs-async.svg)

| Step | Without `@Async` | With `@Async` |
|---|---|---|
| Save the order | 50 ms, request thread | 50 ms, request thread |
| Send the email | 3000 ms, request thread is blocked | background thread `task-1` |
| Send the SMS | 1000 ms, request thread is blocked | background thread `task-2` |
| **The client waits** | **4050 ms** | **about 50 ms** |

### Benefits

- **Much shorter response time:** slow work moves to the background, and the response goes out in milliseconds.
- **More throughput:** the threads of the web server are returned quickly and can serve new requests.
- **Better use of resources:** background work runs on its own pools, which you can adjust to the kind of work (waiting for the network, or computing).

> **Only move work to the background if the client doesn't need its result.** Saving the order must be finished before you answer "order saved".

---

## 2. First example

### Step 1: Switch async on

Put `@EnableAsync` on a `@Configuration` class or on the main class:

```java
package com.example.async;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableAsync;

@SpringBootApplication
@EnableAsync // Activates Spring's async proxy machinery
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

> ⚠️ Without `@EnableAsync`, the annotation `@Async` is **completely ignored**. There is no error. All methods simply run **synchronously** on the caller's thread.

### Step 2: Write the async method

```java
package com.example.async.service;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

@Service
public class EmailService {

    private static final Logger log = LoggerFactory.getLogger(EmailService.class);

    @Async
    public void sendWelcomeEmail(String toEmail) {
        log.info("inside sendWelcomeEmail: {}", Thread.currentThread().getName());
        try {
            // Simulate slow SMTP network call
            Thread.sleep(3000);
            log.info("Email sent successfully to {}", toEmail);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

### Step 3: Call it from another class

```java
package com.example.async.controller;

import com.example.async.service.EmailService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class UserController {

    private static final Logger log = LoggerFactory.getLogger(UserController.class);

    @Autowired
    private EmailService emailService;

    @GetMapping("/register")
    public String registerUser() {
        log.info("inside registerUser: {}", Thread.currentThread().getName());

        // Trigger async execution in a separate background thread
        emailService.sendWelcomeEmail("john.doe@example.com");

        log.info("This line prints immediately without waiting for email to complete");
        return "User registered successfully!";
    }
}
```

### Output

```text
2026-09-05T22:15:01.102+05:30  INFO 44004 --- [nio-8080-exec-1] c.e.a.c.UserController   : inside registerUser: http-nio-8080-exec-1
2026-09-05T22:15:01.105+05:30  INFO 44004 --- [nio-8080-exec-1] c.e.a.c.UserController   : This line prints immediately without waiting for email to complete
2026-09-05T22:15:01.106+05:30  INFO 44004 --- [         task-1] c.e.a.s.EmailService      : inside sendWelcomeEmail: task-1
2026-09-05T22:15:04.108+05:30  INFO 44004 --- [         task-1] c.e.a.s.EmailService      : Email sent successfully to john.doe@example.com
```

- `http-nio-8080-exec-1` is a **Tomcat thread**. It is finished after about `3ms` and returns the HTTP response.
- `task-1` is a **background thread of Spring's TaskExecutor**. It continues with the 3-second email on its own.

---

## 3. How it works inside

Spring uses **AOP (Aspect-Oriented Programming)** with a **proxy**. A proxy is an object that Spring puts in front of your bean. It is usually a subclass generated by CGLIB.

![Inside the async proxy](svgs/02-inside-the-async-proxy.svg)

1. **At startup:** with `@EnableAsync`, Spring finds the beans that contain `@Async` methods, and creates a proxy for each of them.
2. **The call is intercepted:** when another class calls `service.sendEmail()`, the call arrives at the proxy, not at the real object.
3. **The call becomes a task:** the `AsyncExecutionInterceptor` packs the method call into a `Callable`.
4. **The task is submitted:** the interceptor gives it to the configured `TaskExecutor` (the thread pool).
5. **The caller continues immediately:**
   - Return type `void`: control returns at once (`< 1ms`).
   - Return type `Future` or `CompletableFuture`: a future without a value is returned at once.
6. **Execution in the background:** a worker thread (`task-1`, `MyThread-1`) takes the task and runs the real method.

> **Remember:** the proxy does everything. If a call doesn't go through the proxy, the method runs synchronously (see [section 11](#11-the-self-invocation-trap)).

---

## 4. How a thread pool grows

This is the most important part for understanding the rest. A pool has three numbers:

| Setting | Meaning |
|---|---|
| `corePoolSize` | the normal number of threads |
| `queueCapacity` | how many tasks may wait |
| `maxPoolSize` | the highest number of threads, used only if the queue is full |

### The order for every new task

1. **Core pool:** fewer threads than `corePoolSize`? Create a new thread, and it runs the task immediately. (This happens even if another thread is idle at the moment.)
2. **Queue:** the core is full? Put the task into the queue.
3. **Extra threads:** the queue is 100% full, and there are fewer threads than `maxPoolSize`? Create an extra thread.
4. **Rejection:** `maxPoolSize` is reached AND the queue is full? The `RejectedExecutionHandler` decides.

> ⚠️ **Most people expect it differently:** the pool does **not** grow to `maxPoolSize` first. The queue comes **before** the extra threads.

### Example: `corePoolSize = 2`, `queueCapacity = 3`, `maxPoolSize = 4`

8 requests arrive quickly, and each task sleeps for 50 seconds (`Thread.sleep(50000)`). The pool is the one from [use case 2](#use-case-2-your-own-threadpooltaskexecutor-bean).

![Core, queue, max, reject](svgs/04-core-queue-max-reject.svg)

| Request | Threads in the pool | Queue (`capacity = 3`) | What happens | Console |
|---|---|---|---|---|
| **1** | 1 (`MyThread-1` created) | empty | Core thread 1 is created and runs request 1 | `inside asyncMethodTest: MyThread-1` |
| **2** | 2 (`MyThread-1`, `MyThread-2`) | empty | Core thread 2 is created and runs request 2 | `inside asyncMethodTest: MyThread-2` |
| **3** | 2 (both sleeping) | Req 3 | Core is full, so the task waits | *(no log yet, waiting)* |
| **4** | 2 (both sleeping) | Req 3, Req 4 | Core is full, so the task waits | *(no log yet, waiting)* |
| **5** | 2 (both sleeping) | Req 3, Req 4, Req 5 | **The queue is now 100% full** | *(no log yet, waiting)* |
| **6** | 3 (`MyThread-3` created) | Req 3, Req 4, Req 5 | Queue full, but 2 < 4: **`MyThread-3` is created and runs request 6 immediately** | `inside asyncMethodTest: MyThread-3` |
| **7** | 4 (`MyThread-4` created) | Req 3, Req 4, Req 5 | Queue full, but 3 < 4: **`MyThread-4` is created and runs request 7 immediately** | `inside asyncMethodTest: MyThread-4` |
| **8** | 4 (all sleeping) | Req 3, Req 4, Req 5 (full) | **Maximum reached AND queue full.** No place left | `java.util.concurrent.RejectedExecutionException` |

(With `ThreadPoolTaskExecutor` you see the subclass `org.springframework.core.task.TaskRejectedException`.)

### Why do `MyThread-3` and `MyThread-4` run requests 6 and 7, and not 3, 4, 5?

1. When a task arrives and the queue is full, Java calls `addWorker(task, false)` to create a new thread.
2. The task that **caused** the new thread (request 6) becomes its **first task** (`firstTask`).
3. So `MyThread-3` starts with request 6 immediately, and `MyThread-4` with request 7.
4. These two threads are therefore **not free**. They are busy with the 50-second sleep of requests 6 and 7.
5. Only when one of the 4 threads has finished does it call `workQueue.take()`, and gets one of the waiting requests 3, 4 and 5.
6. All 4 threads are busy and all 3 places are taken, so **request 8 has nowhere to go and is rejected**.

### What happens to a rejected task?

![Rejection policies](svgs/05-rejection-policies.svg)

- `AbortPolicy` (default): throws a `RejectedExecutionException`.
- `CallerRunsPolicy` (recommended): the task runs on the **caller's thread** (e.g. the Tomcat thread). A busy caller sends fewer new tasks, so the traffic slows down by itself. This is called **backpressure**.
- `DiscardPolicy`: throws the new task away, without any error.
- `DiscardOldestPolicy`: throws away the oldest waiting task, and tries to submit the new one again.

> With `CallerRunsPolicy`, some HTTP requests become slow when the pool is full, because Tomcat threads do the work themselves. That is intended: slow is better than lost.

---

## 5. The default pool, and why it is a problem

### Which pool is used if you only add `@EnableAsync`?

This is a very common interview question.

- **Plain Spring Framework (without Boot):** `SimpleAsyncTaskExecutor`. It does NOT reuse threads: every call creates a new thread.
- **Spring Boot (2.1+ / 3.x):** the auto-configuration (`TaskExecutionAutoConfiguration`) creates a **`ThreadPoolTaskExecutor`** bean with the name `applicationTaskExecutor`. (Up to version 3.4 it also had the second name `taskExecutor`.)

### The default values in Spring Boot

| Property | Default | Meaning |
|---|---|---|
| Class | `ThreadPoolTaskExecutor` (Spring's wrapper around Java's `ThreadPoolExecutor`) | a real pool with reusable threads |
| `corePoolSize` | **`8`** | the normal number of threads |
| `queueCapacity` | **`2,147,483,647`** (`Integer.MAX_VALUE`) | practically endless (`LinkedBlockingQueue`) |
| `maxPoolSize` | **`2,147,483,647`** (`Integer.MAX_VALUE`) | would be used only if the queue was full |
| `keepAliveSeconds` | **`60`** | an idle thread is stopped after this time |
| Thread names | **`task-`** | `task-1`, `task-2`, ..., `task-8` |

> **Two corrections to a common belief (and to the old version of this note):**
> - The 8 is a **fixed number**. It has nothing to do with the number of CPU cores.
> - Spring Boot also stops idle **core** threads after 60 seconds (`allow-core-thread-timeout=true`). They are created again when needed.

### The queue trap

![The default pool never grows](svgs/03-default-pool-never-grows.svg)

Extra threads are created **only when the queue is full**. The default queue has room for 2.14 billion tasks, so it **never** fills up. The pool stays at 8 threads forever, and everything else waits.

### 4 reasons not to use the default in production

**1. Too few threads are used.** The strict order is: 8 core threads, then the queue, then extra threads, then rejection. The queue never fills up, so `maxPoolSize` is never used. You have a fixed pool of 8 threads, even if the server has plenty of free CPU and memory.

**2. Long waiting times.** The endless queue accepts everything. With high traffic, or if the mail server or database gets slow, thousands of tasks are waiting. A task from 10:00 may start only at 10:15.

**3. Memory problems.** Each waiting task is a Java object (`Runnable` / `Callable`) with its method arguments, on the heap. Millions of them cause long garbage collection pauses, and finally:

```text
java.lang.OutOfMemoryError: Java heap space
```

**4. Too many threads, in the very unlikely case that the queue does fill up.** The pool would then create threads up to `Integer.MAX_VALUE`. The operating system allows only a limited number (typically a few thousand). The CPU is busy only with switching between threads, and the application crashes:

```text
java.lang.OutOfMemoryError: unable to create new native thread
```

> ✅ **For production:** use a pool with a **limited queue** (e.g. 50 to 200 tasks), reasonable values for `corePoolSize` (e.g. 2 to 10) and `maxPoolSize` (e.g. 10 to 50), and a policy such as `ThreadPoolExecutor.CallerRunsPolicy()`. This gives you predictable memory, extra threads at peak times, and backpressure.

### The easiest improvement: only properties

You don't need a Java class to change the default pool:

```properties
spring.task.execution.pool.core-size=5
spring.task.execution.pool.max-size=20
spring.task.execution.pool.queue-capacity=100
spring.task.execution.thread-name-prefix=AsyncWorker-

# at shutdown: wait until running tasks are finished
spring.task.execution.shutdown.await-termination=true
spring.task.execution.shutdown.await-termination-period=30s
```

> **Virtual threads (Java 21+, Spring Boot 3.2+):** with `spring.threads.virtual.enabled=true`, Boot uses a `SimpleAsyncTaskExecutor` with virtual threads. A new virtual thread per task is cheap, so here it isn't a problem. The pool settings above have no effect then.

---

## 6. Which executor is used? The 4 use cases

![Four executor use cases](svgs/06-four-executor-use-cases.svg)

| Use case | Executor used by a plain `@Async` | Thread names | Good? |
|---|---|---|---|
| 1. No executor bean | Boot's default pool | `task-1` ... `task-8` | only for learning |
| 2. `ThreadPoolTaskExecutor` bean | your pool | `MyThread-1`, `MyThread-2` | ✅ |
| 3. Java `ThreadPoolExecutor` bean | `SimpleAsyncTaskExecutor`, your pool is ignored | `SimpleAsyncTaskExecutor-1, 2, ..., 9...` | ❌ dangerous |
| 4. `AsyncConfigurer` | exactly the one you return | `AsyncWorker-1` ... | ✅ clearest solution |

### Use case 1: No configuration

You only write `@EnableAsync`, and don't declare any executor bean:

```java
@Configuration
public class AppConfig {
    // No executor beans declared
}

@SpringBootApplication
@EnableAsync
public class SpringbootApplication { ... }
```

Spring Boot creates the default pool from [section 5](#5-the-default-pool-and-why-it-is-a-problem): core 8, max 2,147,483,647, queue 2,147,483,647, keep-alive 60 seconds. In the log you see `task-1` to `task-8`, and never `task-9` at the same time.

### Use case 2: Your own `ThreadPoolTaskExecutor` bean

`org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor` is Spring's own class:

```java
package com.example.async.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.concurrent.Executor;

@Configuration
public class AppConfig {

    @Bean(name = "myThreadPoolExecutor")
    public Executor taskPoolExecutor() {
        ThreadPoolTaskExecutor poolTaskExecutor = new ThreadPoolTaskExecutor();
        poolTaskExecutor.setCorePoolSize(2);
        poolTaskExecutor.setMaxPoolSize(4);
        poolTaskExecutor.setQueueCapacity(3);
        poolTaskExecutor.setThreadNamePrefix("MyThread-");
        poolTaskExecutor.initialize();
        return poolTaskExecutor;
    }
}
```

Both `@Async` and `@Async("myThreadPoolExecutor")` work:

```java
@Component
public class UserService {
    // Spring Boot automatically picks "myThreadPoolExecutor" as default!
    @Async
    public void asyncMethodTest() {
        System.out.println("inside asyncMethodTest: " + Thread.currentThread().getName());
    }
}
```

The step-by-step test with 8 requests is in [section 4](#example-corepoolsize--2-queuecapacity--3-maxpoolsize--4).

### Use case 3: A plain Java `ThreadPoolExecutor` bean (the trap)

Here we use the thread pool of Java itself, `java.util.concurrent.ThreadPoolExecutor`:

```java
package com.example.async.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.Executor;
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

@Configuration
public class AppConfig {

    @Bean(name = "myThreadPoolExecutor")
    public Executor taskPoolExecutor() {
        int minPoolSize = 2;
        int maxPoolSize = 4;
        int queueSize = 3;

        return new ThreadPoolExecutor(
            minPoolSize,
            maxPoolSize,
            1,
            TimeUnit.HOURS,
            new ArrayBlockingQueue<>(queueSize),
            new CustomThreadFactory()
        );
    }
}

// Custom thread factory to name threads sequentially (e.g. "MyThread-1", "MyThread-2")
class CustomThreadFactory implements ThreadFactory {
    private final AtomicInteger threadNumber = new AtomicInteger(1);

    @Override
    public Thread newThread(Runnable r) {
        Thread thread = new Thread(r);
        thread.setName("MyThread-" + threadNumber.getAndIncrement());
        return thread;
    }
}
```

And in the service:

```java
@Component
public class UserService {
    @Async // Note: NO qualifier specified!
    public void asyncMethodTest() {
        System.out.println("inside asyncMethodTest: " + Thread.currentThread().getName());
    }
}
```

#### Output

```text
inside asyncMethodTest: SimpleAsyncTaskExecutor-1
inside asyncMethodTest: SimpleAsyncTaskExecutor-2
inside asyncMethodTest: SimpleAsyncTaskExecutor-3
...
inside asyncMethodTest: SimpleAsyncTaskExecutor-9
```

The names show it: **our pool is not used.** Why?

#### Why Spring ignores our pool

![Why the Java pool is ignored](svgs/07-why-the-java-pool-is-ignored.svg)

The answer is the search inside Spring (`AsyncExecutionInterceptor.java`, simplified):

```java
// Spring Framework Internal Lookup Logic:
protected Executor getDefaultExecutor(@Nullable BeanFactory beanFactory) {
    if (beanFactory != null) {
        try {
            // STEP 1: Search the ApplicationContext by TYPE: TaskExecutor
            return beanFactory.getBean(TaskExecutor.class);
        }
        catch (NoSuchBeanDefinitionException ex) {
            try {
                // STEP 2: Fallback search by exact BEAN NAME: "taskExecutor"
                return beanFactory.getBean("taskExecutor", Executor.class);
            }
            catch (NoSuchBeanDefinitionException ex2) {
                // No bean found by type TaskExecutor OR name "taskExecutor"
            }
        }
    }
    // STEP 3: Fallback to creating a new SimpleAsyncTaskExecutor!
    return new SimpleAsyncTaskExecutor();
}
```

1. **The type doesn't match (step 1 fails).** Spring searches for a bean of type `org.springframework.core.task.TaskExecutor`, which is a Spring interface.
   - In use case 2, `ThreadPoolTaskExecutor` implements `TaskExecutor`, so it was found.
   - Java's `ThreadPoolExecutor` implements only Java's `Executor` and `ExecutorService`. So Spring gets a `NoSuchBeanDefinitionException`.
2. **The name doesn't match (step 2 fails).** Next, Spring searches for a bean with exactly the name **`"taskExecutor"`**. Our bean has a different name:

```java
@Bean(name = "myThreadPoolExecutor") // ❌ Name does not match "taskExecutor"!
public Executor taskPoolExecutor() { ... }
```

3. **The result (step 3).** Spring finds no default executor. It leaves our `myThreadPoolExecutor` unused, and uses a `new SimpleAsyncTaskExecutor()` for every `@Async` without a name.

> **And why isn't at least Boot's default pool used?** Boot creates its pool only if there is **no** bean of type `Executor`. Our Java pool is an `Executor`, so Boot steps back. We lose both pools.

> ⚠️ **Why is `SimpleAsyncTaskExecutor` dangerous?** It is not a pool. Every call creates a new operating system thread and throws it away afterwards. With a lot of traffic:
> 1. **No more threads:** the application crashes with `java.lang.OutOfMemoryError: unable to create new native thread`.
> 2. **Wasted CPU:** creating and destroying threads all the time costs CPU.
> 3. **It gets slower and slower**, and the thread numbers keep climbing (`SimpleAsyncTaskExecutor-1000...`).

#### 4 ways to make Spring use your pool

| Solution | Code | Why it works |
|---|---|---|
| **1. Name it in `@Async`** | `@Async("myThreadPoolExecutor")` | No search: Spring takes the bean with this name. |
| **2. Name the bean `"taskExecutor"`** | `@Bean(name = "taskExecutor")` | Step 2 of the search finds it. |
| **3. Wrap it in a `TaskExecutorAdapter`** | `new TaskExecutorAdapter(poolExecutor)` | The adapter makes a Spring `TaskExecutor` out of the Java pool, so step 1 finds it. |
| **4. Implement `AsyncConfigurer` (recommended)** | override `getAsyncExecutor()` | You say directly which executor is the default (use case 4). |

### Use case 4: `AsyncConfigurer` (the standard for production)

With `AsyncConfigurer` there is no search and no doubt: every plain `@Async` in the application uses the executor that you return. You can also register an exception handler here.

```java
package com.example.async.config;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.aop.interceptor.AsyncUncaughtExceptionHandler;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.AsyncConfigurer;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.lang.reflect.Method;
import java.util.concurrent.Executor;
import java.util.concurrent.ThreadPoolExecutor;

@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    private static final Logger log = LoggerFactory.getLogger(AsyncConfig.class);

    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setKeepAliveSeconds(60);
        executor.setThreadNamePrefix("AsyncWorker-");

        // CallerRunsPolicy provides backpressure when queue and max pool are saturated
        executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        executor.initialize();
        return executor;
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return new CustomAsyncExceptionHandler();
    }

    // Custom exception handler for void async methods
    public static class CustomAsyncExceptionHandler implements AsyncUncaughtExceptionHandler {
        @Override
        public void handleUncaughtException(Throwable throwable, Method method, Object... params) {
            log.error("Exception occurred in async method: {}", method.getName(), throwable);
        }
    }
}
```

Now every plain `@Async` uses the `AsyncWorker-*` threads, with backpressure and with one central place for exceptions.

> **Improvement:** in this example the executor isn't a Spring bean, so Spring doesn't shut it down at the end. Add `@Bean` to `getAsyncExecutor()` and these two lines, so that running tasks can finish:
>
> ```java
> executor.setWaitForTasksToCompleteOnShutdown(true);
> executor.setAwaitTerminationSeconds(30);
> ```

#### Why put `@EnableAsync` on `AsyncConfig` and not on the main class?

1. **Everything in one place:** switching async on, the pool size and the exception handler are in one file, and the main class stays clean.
2. **Easier tests:** a test that needs only the async part can use `@Import(AsyncConfig.class)`. `@EnableAsync` comes with it, and you don't have to start the whole application.
3. **You can switch it off:** for example with `@ConditionalOnProperty(name = "app.async.enabled", havingValue = "true", matchIfMissing = true)`, without touching the main class.

`@EnableAsync` on the `@SpringBootApplication` class works as well. A separate class is just the cleaner way.

---

## 7. Several pools for different work

Different kinds of work should not block each other:

![Separate pools](svgs/14-separate-pools.svg)

- **IO-bound** (emails, API calls): the thread mostly **waits**. Many threads are fine.
- **CPU-bound** (reports, image processing): the thread **computes**. More threads than CPU cores bring no advantage.

```java
@Configuration
public class MultiExecutorConfig {

    // IO-bound tasks (emails, notifications): high pool size, larger queue
    @Bean(name = "notificationExecutor")
    public Executor notificationExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(50);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("NotificationWorker-");
        executor.initialize();
        return executor;
    }

    // CPU-bound tasks (report compilation, image processing): low pool size matching CPU cores
    @Bean(name = "reportExecutor")
    public Executor reportExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(2);
        executor.setMaxPoolSize(4);
        executor.setQueueCapacity(10);
        executor.setThreadNamePrefix("ReportWorker-");
        executor.initialize();
        return executor;
    }
}
```

Choose the pool by its name:

```java
@Async("notificationExecutor")
public void sendBulkEmails(List<String> emails) { ... }

@Async("reportExecutor")
public CompletableFuture<Report> generatePdfReport(Long reportId) { ... }
```

> ⚠️ **With several executors, always write the name.** If you have two executor beans and write only `@Async`, Spring can't decide. If none of them is called `taskExecutor` or has `@Primary`, Spring uses the dangerous `SimpleAsyncTaskExecutor` again, with only an INFO message in the log. Or define a default with `AsyncConfigurer`.

---

## 8. Return types

![Return types](svgs/11-return-types.svg)

| Return type | Behaviour | Does the caller block? | Use it for |
|---|---|---|---|
| `void` | Fire and forget. The caller gets nothing back. | no | notifications, emails, audit logs, metrics |
| `Future<T>` | Old Java class. The value comes with `.get()`. | yes, when calling `.get()` | old code where the caller needs the result later |
| `CompletableFuture<T>` | Modern (Java 8+). Callbacks, chains and combinations. | no, with callbacks | parallel API calls, collecting data from several services |

> Other return types are not allowed. With `String`, for example, Spring 6 throws an `IllegalArgumentException` ("Invalid return type for async method"). Older versions simply returned `null`.

### Option 1: `void`

```java
@Async
public void sendPushNotification(String userId, String message) {
    // Fire and forget: caller doesn't wait and doesn't receive a result
    notificationGateway.send(userId, message);
}
```

### Option 2: `Future<T>` (old)

```java
@Async
public Future<String> processLegacyReport(Long reportId) {
    try {
        Thread.sleep(2000);
        return new AsyncResult<>("Report Data for " + reportId); // Spring helper wrapper
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        return new AsyncResult<>(null);
    }
}

// Caller invocation (blocking):
Future<String> future = reportService.processLegacyReport(101L);
// Doing other work...
String result = future.get(); // Blocks until thread completes!
```

> `AsyncResult` is deprecated since Spring 6. In new code use `CompletableFuture.completedFuture(...)`.

### Option 3: `CompletableFuture<T>` (recommended)

```java
@Async
public CompletableFuture<String> fetchUserDataAsync(String userId) {
    try {
        Thread.sleep(1500);
        String data = externalClient.getUserDetails(userId);
        return CompletableFuture.completedFuture(data);
    } catch (Exception ex) {
        return CompletableFuture.failedFuture(ex);
    }
}
```

Use the result without blocking:

```java
@GetMapping("/user/{id}")
public void handleUser(@PathVariable String id) {
    userService.fetchUserDataAsync(id)
        .thenAccept(data -> log.info("Received user data: {}", data))
        .exceptionally(ex -> {
            log.error("Failed to fetch user data: {}", ex.getMessage());
            return null;
        });
}
```

> ⚠️ **This controller only writes to the log.** It returns `void`, so the client gets an empty response before the data has arrived. If the client needs the data, return the future. Spring MVC then sends the response when the value is there, and the Tomcat thread is free in the meantime:
>
> ```java
> @GetMapping("/user/{id}")
> public CompletableFuture<String> getUser(@PathVariable String id) {
>     return userService.fetchUserDataAsync(id);
> }
> ```

### Several calls in parallel

![Parallel calls with allOf](svgs/12-parallel-calls-with-allof.svg)

`CompletableFuture.allOf()` waits for several independent tasks:

```java
@Service
public class OrderNotificationService {

    @Autowired private EmailService emailService;
    @Autowired private SmsService smsService;
    @Autowired private PushNotificationService pushService;

    public void notifyCustomer(Order order) {
        CompletableFuture<Void> emailFuture = emailService.sendOrderEmailAsync(order);
        CompletableFuture<Void> smsFuture = smsService.sendOrderSmsAsync(order);
        CompletableFuture<Void> pushFuture = pushService.sendOrderPushAsync(order);

        // Wait for all 3 async operations to finish in parallel
        CompletableFuture.allOf(emailFuture, smsFuture, pushFuture).join();
        log.info("All notifications dispatched successfully!");
    }
}
```

- In parallel, only the **slowest** call counts, not the sum of all calls.
- `join()` blocks the calling thread until all of them are done. If one failed, it throws a `CompletionException`.

---

## 9. Exceptions

![Exceptions in async methods](svgs/13-exceptions-in-async-methods.svg)

A `try/catch` around the call doesn't help: the exception happens later, on a different thread.

| Return type | Where does the exception go? | What should you do? |
|---|---|---|
| `void` | to the `AsyncUncaughtExceptionHandler` | write your own handler (see [use case 4](#use-case-4-asyncconfigurer-the-standard-for-production)) |
| `CompletableFuture` / `Future` | it is stored inside the future | `exceptionally()`, `handle()`, or `get()` / `join()` |

> **Correction:** it is often said that exceptions in `void` methods are "swallowed silently". Spring's default handler does write an ERROR to the log, but nothing else: the caller never hears about it, and nobody gets an alarm. The really silent case is a **future that nobody looks at**.

More about this topic: [017 Async and Transactional](../017%20Async%20and%20Transactional/0000notes.md).

---

## 10. Tomcat threads and async threads

A web application with `@Async` has two separate pools:

![Tomcat threads and async threads](svgs/08-tomcat-threads-and-async-threads.svg)

| | Controller threads (`http-nio-8080-exec-*`) | Async threads (`task-*` / `MyThread-*`) |
|---|---|---|
| **Managed by** | the embedded server (Tomcat / Jetty) | Spring `TaskExecutor` / `ThreadPoolExecutor` |
| **Job** | connections, HTTP requests, filters, `DispatcherServlet`, controllers | slow business logic in the background |
| **Default size** | `min-spare = 10`, `max = 200` | `core = 8`, `max = 2.14B` (never reached) |
| **Configured in** | `application.properties` (`server.tomcat.*`) | `@Configuration` (`ThreadPoolTaskExecutor`) or `spring.task.execution.*` |

### Example: see both pools at work

**Controller (`UserController.java`)**

```java
package com.example.async.controller;

import com.example.async.service.OrderProcessingService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class UserController {

    @Autowired
    private OrderProcessingService orderProcessingService;

    @GetMapping("/checkout")
    public String checkoutOrder() {
        // 1. Thread managed by Tomcat Servlet container
        System.out.println("inside Controller (Tomcat Thread): " + Thread.currentThread().getName());

        // 2. Offload background processing to Spring Async thread pool
        orderProcessingService.processOrderAsync();

        // 3. Controller thread immediately returns response to client
        return "Order submitted successfully!";
    }
}
```

**Service (`OrderProcessingService.java`)**

```java
package com.example.async.service;

import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

@Service
public class OrderProcessingService {

    @Async
    public void processOrderAsync() {
        // Thread managed by Spring TaskExecutor thread pool
        System.out.println("inside Service (Spring Async Thread): " + Thread.currentThread().getName());
        try {
            Thread.sleep(4000); // Simulate slow processing (e.g. inventory update / payment verification)
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

**Output with several requests**

```text
2026-09-05T22:36:10.100  INFO --- [nio-8080-exec-1] c.e.a.c.UserController          : inside Controller (Tomcat Thread): http-nio-8080-exec-1
2026-09-05T22:36:10.102  INFO --- [         task-1] c.e.a.s.OrderProcessingService   : inside Service (Spring Async Thread): task-1
2026-09-05T22:36:10.840  INFO --- [nio-8080-exec-2] c.e.a.c.UserController          : inside Controller (Tomcat Thread): http-nio-8080-exec-2
2026-09-05T22:36:10.841  INFO --- [         task-2] c.e.a.s.OrderProcessingService   : inside Service (Spring Async Thread): task-2
2026-09-05T22:36:11.412  INFO --- [nio-8080-exec-3] c.e.a.c.UserController          : inside Controller (Tomcat Thread): http-nio-8080-exec-3
2026-09-05T22:36:11.413  INFO --- [         task-3] c.e.a.s.OrderProcessingService   : inside Service (Spring Async Thread): task-3
2026-09-05T22:36:12.015  INFO --- [nio-8080-exec-1] c.e.a.c.UserController          : inside Controller (Tomcat Thread): http-nio-8080-exec-1
2026-09-05T22:36:12.016  INFO --- [         task-4] c.e.a.s.OrderProcessingService   : inside Service (Spring Async Thread): task-4
```

### What you can see in the log

**1. Tomcat threads (`http-nio-8080-exec-X`)**

- They are created and managed by Tomcat's own pool (`org.apache.tomcat.util.threads.ThreadPoolExecutor`).
- When a request arrives at port `8080`, Tomcat accepts the connection and gives it to a free thread such as `http-nio-8080-exec-1`. This thread runs the filters, the `DispatcherServlet` and the controller method `checkoutOrder()`.
- The proxy intercepts the `@Async` call and submits it to Spring's pool. The controller returns `"Order submitted successfully!"` after only **2 milliseconds**.
- **The thread is reused:** in line 7 of the log, `http-nio-8080-exec-1` is already serving a new request, while `task-1` is still working on the first order.

**2. Async threads (`task-X` / `MyThread-X`)**

- They are created and managed by Spring's `TaskExecutor`, completely outside of the web server.
- A free thread takes the task and runs `processOrderAsync()`.
- The method may take 4 seconds or several minutes: it doesn't occupy a Tomcat thread.

**3. Why this protects your application**

- **Without `@Async`:** each request blocks a Tomcat thread for 4 seconds. With 200 users at the same time, all 200 threads (`server.tomcat.threads.max=200`) are blocked. All other users get HTTP 504 (timeout) or `Connection Refused`.
- **With `@Async`:** the 200 threads are free again after a few milliseconds, and can serve many more requests.

> **But it isn't free of cost.** Both pools share the same CPU, the same memory and the same database connections. `@Async` doesn't make the work smaller. If more work arrives than the background pool can handle, the queue grows.

### Configure the Tomcat threads

In `application.properties`:

```properties
# Maximum number of worker threads to handle HTTP connections (default: 200)
server.tomcat.threads.max=200

# Minimum spare worker threads kept idle for burst requests (default: 10)
server.tomcat.threads.min-spare=10

# Maximum connection backlog queue length
server.tomcat.accept-count=100

# Maximum concurrent TCP connections Tomcat accepts
server.tomcat.max-connections=8192
```

More about thread numbers: [018 Threads and thread pools](../018%20springboot%20threads%20and%20threadpool/0000notes.md).

---

## 11. The self-invocation trap

The most common mistake: calling an `@Async` method **from the same class**.

![Self-invocation trap](svgs/09-self-invocation-trap.svg)

```java
@Service
public class OrderService {

    public void processOrder() {
        // Calling async method directly from inside the same class
        sendConfirmationEmail(); // ⚠️ Runs SYNCHRONOUSLY!
    }

    @Async
    public void sendConfirmationEmail() {
        System.out.println("Thread: " + Thread.currentThread().getName());
    }
}
```

### Why does it fail?

`@Async` works only through the proxy. When another bean calls `orderService.processOrder()`, it calls the proxy. But inside `processOrder()`, the call `sendConfirmationEmail()` means `this.sendConfirmationEmail()`, and `this` is the **real object, not the proxy**. Nobody intercepts the call, so the method runs synchronously on the caller's thread.

> **Golden rule:** annotations that work through a proxy (`@Async`, `@Transactional`, `@Cacheable`) take effect only if the method is called **from outside, through the proxy**.

### The 3 solutions

![Self-invocation solutions](svgs/10-self-invocation-solutions.svg)

**Solution 1: a separate bean (recommended)**

Move the async method into its own class:

```java
@Service
public class OrderService {
    @Autowired private EmailService emailService;

    public void processOrder() {
        emailService.sendConfirmationEmail(); // Flows through proxy!
    }
}
```

**Solution 2: inject yourself with `@Lazy`**

```java
@Service
public class OrderService {
    @Autowired @Lazy private OrderService self;

    public void processOrder() {
        self.sendConfirmationEmail(); // Explicitly calls proxy!
    }

    @Async
    public void sendConfirmationEmail() { ... }
}
```

**Solution 3: get the bean from the ApplicationContext**

```java
@Service
public class OrderService implements ApplicationContextAware {
    private ApplicationContext context;

    public void processOrder() {
        context.getBean(OrderService.class).sendConfirmationEmail();
    }

    @Override
    public void setApplicationContext(ApplicationContext context) {
        this.context = context;
    }
}
```

---

## 12. More rules and traps

**1. Make the method `public`.** A `private` method can't be intercepted by the proxy, so `@Async` has no effect.

> **Correction:** it is often said that the method *must* be `public`. With a CGLIB proxy, `protected` and package-private methods can also work, but it depends on the kind of proxy. `public` always works, so use it.

**2. No `final`.** Neither the class nor the method may be `final`. CGLIB creates a subclass, and a final class or method can't be overridden. (In Kotlin, classes are final by default. The Spring plugin for Kotlin opens them.)

**3. Data of the current thread doesn't travel along.**

![ThreadLocal does not travel](svgs/15-threadlocal-does-not-travel.svg)

- **Transaction:** `@Transactional` stores its data in a `ThreadLocal`. The `@Async` method runs on another thread, so **it is not part of the caller's transaction**. It has its own transaction, or none. Details: [017 Async and Transactional](../017%20Async%20and%20Transactional/0000notes.md).
- **Logged-in user, log data (MDC), request data:** missing as well. The best way is to pass what you need as a method parameter. If it is needed everywhere, copy it with a `TaskDecorator`:

```java
executor.setTaskDecorator(task -> {
    Map<String, String> logData = MDC.getCopyOfContextMap();   // caller's thread
    return () -> {                                             // worker thread
        if (logData != null) MDC.setContextMap(logData);
        try {
            task.run();
        } finally {
            MDC.clear();   // the thread is reused, so clean up!
        }
    };
});
```

**4. Handle the exceptions of `void` methods.** By default they only appear in the log. Register an `AsyncUncaughtExceptionHandler` through `AsyncConfigurer`.

**5. Tasks are lost if the application stops.** The queue exists only in memory. If the work must not be lost (payments, orders), use a message broker such as Kafka or RabbitMQ, or save the task in the database.

**6. `@Async` on a class** applies to all methods that are called from outside.

---

## 13. `@Async` compared with other options

| | Spring `@Async` | `CompletableFuture.supplyAsync()` | Spring `@Scheduled` |
|---|---|---|---|
| **How is it started?** | by a method call, with an annotation | directly in the code | by time: cron expression, fixed delay or rate |
| **Threads** | Spring's `TaskExecutor` | the common `ForkJoinPool`, or your own executor | one scheduler thread by default |
| **Return types** | `void`, `Future`, `CompletableFuture` | `CompletableFuture<T>` | `void` only |
| **Part of** | Spring (proxy) | Java itself, no proxy needed | Spring |
| **Best for** | methods of a service | small tasks that you combine in the code | jobs that run regularly |

---

## 14. Key points

- `@Async` + `@EnableAsync`: the method runs on another thread, and the caller doesn't wait.
- It works only through the proxy: call it from another class, `public`, not `final`.
- A pool grows in this order: core threads, queue, extra threads, rejection.
- The default pool of Spring Boot has 8 threads and an endless queue, so it never grows. Limit the queue in production.
- A Java `ThreadPoolExecutor` bean is **not** used automatically. A Spring `ThreadPoolTaskExecutor` bean is.
- With several executors, always write the name: `@Async("reportExecutor")`.
- `CallerRunsPolicy` loses no task and slows down the caller.
- `void` for fire and forget, `CompletableFuture` if you need the result or the error.
- Transactions, the logged-in user and log data don't travel to the new thread.
- **Look at the thread names in the log.** They show immediately which pool is used.

## 15. Interview questions

1. **What does `@Async` do?**
   It runs the method on a thread of a `TaskExecutor`. The caller continues immediately.
2. **What do you need to make it work?**
   `@EnableAsync`, a Spring bean, and a call from outside through the proxy.
3. **How does it work internally?**
   A proxy intercepts the call. The `AsyncExecutionInterceptor` packs it into a task and submits it to the executor.
4. **Which thread pool is used by default?**
   In Spring Boot, a `ThreadPoolTaskExecutor` with 8 core threads and an endless queue. In plain Spring, a `SimpleAsyncTaskExecutor`.
5. **Why is Boot's default pool not good for production?**
   The queue never fills up, so there are never more than 8 threads. Tasks wait for a long time and use up memory.
6. **In which order does a thread pool grow?**
   Core threads, then the queue, then threads up to the maximum, then rejection.
7. **core = 2, queue = 3, max = 4, and 8 long tasks arrive. What happens?**
   Tasks 1 and 2 run, 3 to 5 wait, 6 and 7 get extra threads, 8 is rejected.
8. **You defined a `ThreadPoolExecutor` bean, but the log shows `SimpleAsyncTaskExecutor-1`. Why?**
   Spring searches for the type `TaskExecutor` or the name `taskExecutor`. A Java pool with another name matches neither.
9. **Why does `@Async` not work when called from the same class?**
   The call goes to `this`, not to the proxy.
10. **What does `CallerRunsPolicy` do?**
    The caller's thread runs the rejected task itself. Nothing is lost, and the caller slows down.
11. **Which return types are possible?**
    `void`, `Future` and `CompletableFuture`.
12. **What happens with exceptions?**
    `void`: they go to the `AsyncUncaughtExceptionHandler`. Future: they are stored in the future.
13. **Is the caller's transaction used in the `@Async` method?**
    No. Transactions belong to a thread.
14. **What is the difference between a Tomcat thread and an async thread?**
    Tomcat threads handle HTTP requests (max 200 by default). Async threads belong to Spring's pool and do the background work.
15. **How would you separate emails and reports?**
    With two executors: many threads for emails (IO), few for reports (CPU), and the name in `@Async("...")`.
16. **When is `@Async` not enough?**
    When tasks must survive a restart. Then use a message broker or store them in the database.
