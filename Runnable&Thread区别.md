## 多线程Runnable与Thread区别如下：
* Thread只能单继承；而Runnable可以同时实现多个接口，避免单继承的局限；
* Runnable适合多个相同的程序代码的线程去处理同一个资源，更容易实现资源共享，能多个线程同时处理一个资源；
* Thread底层也是实现了Runnable接口；