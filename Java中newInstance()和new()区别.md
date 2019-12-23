  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;在Java开发特别是数据库开发中，经常会用到Class.forName()这个方法。通过查询Java Documentation我们会发现使用Class.forName()静态方法的目的是为了动态加载类。在加载完成后，一般还要调用Class下的newInstance()静态方法来实例化对象以便操作。因此，单单使用Class.forName()是动态加载类是没有用的，其最终目的是为了实例化对象。

这里有必要提一下就是Class下的newInstance()和new有什么区别？
##### 1、首先，newInstance()是一个方法，而new是一个关键字，
##### 2、其次，Class下的newInstance()的使用有局限，因为它生成对象只能调用无参的构造函数，而使用new关键字生成对象没有这个限制。

总结如下：

* Class.forName("")返回的是类
* Class.forName("").newInstance()返回的是object
