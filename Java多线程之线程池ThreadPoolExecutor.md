### 线程池说明：
* [https://blog.csdn.net/yinwenjie/article/details/50522458](https://blog.csdn.net/yinwenjie/article/details/50522458)

* [https://www.jianshu.com/p/125ccf0046f3](https://www.jianshu.com/p/125ccf0046f3)

### 线程池ThreadPoolExecutor的使用方法
参考：[https://www.jianshu.com/p/f030aa5d7a28](https://www.jianshu.com/p/f030aa5d7a28)

````
public class ThreadTest {

    public static void main(String[] args) throws InterruptedException, IOException {
        int corePoolSize = 2;  //核心线程池大小
        int maximumPoolSize = 4;  //最大线程池大小
        long keepAliveTime = 10;  //线程最大空闲时间
        TimeUnit unit = TimeUnit.SECONDS;  //时间单位
        BlockingQueue<Runnable> workQueue = new ArrayBlockingQueue<>(2);  //线程等待队列
        ThreadFactory threadFactory = new NameTreadFactory();   //线程创建工厂
        RejectedExecutionHandler handler = new MyIgnorePolicy();   //拒绝策略
        ThreadPoolExecutor executor = new ThreadPoolExecutor(corePoolSize, maximumPoolSize, keepAliveTime, unit,
                workQueue, threadFactory, handler);
        executor.prestartAllCoreThreads(); // 预启动所有核心线程
        
        for (int i = 1; i <= 10; i++) {
            MyTask task = new MyTask(String.valueOf(i));
            executor.execute(task);
        }

        System.in.read(); //阻塞主线程
    }

    static class NameTreadFactory implements ThreadFactory {

        private final AtomicInteger mThreadNum = new AtomicInteger(1);

        @Override
        public Thread newThread(Runnable r) {
            Thread t = new Thread(r, "my-thread-" + mThreadNum.getAndIncrement());
            System.out.println(t.getName() + " has been created");
            return t;
        }
    }

    public static class MyIgnorePolicy implements RejectedExecutionHandler {

        public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
            doLog(r, e);
        }

        private void doLog(Runnable r, ThreadPoolExecutor e) {
            // 可做日志记录等
            System.err.println( r.toString() + " rejected");
            //System.out.println("completedTaskCount: " + e.getCompletedTaskCount());
        }
    }

    static class MyTask implements Runnable {
        private String name;

        public MyTask(String name) {
            this.name = name;
        }

        @Override
        public void run() {
            try {
                System.out.println(this.toString() + " is running!");
                Thread.sleep(3000); //让任务执行慢点
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

        public String getName() {
            return name;
        }

        @Override
        public String toString() {
            return "MyTask [name=" + name + "]";
        }
    }
}
````

仅供参考……

