There is no one fits for all solution, especially for a Job Manager. This is why we tried to keep it as flexible as possible.

while constructing JobManager, you can provide a [Configuration][1] parameter.
* **Consumer Threads** You can configure [min number of consumer threads][3] or [max number of consumer threads][4] as well as the [keep alive timeout][5] when a thread has no more jobs to consume. JobManager decides when to create a new thread based on the [load factor][11].

* **Job Queues** Job Manager comes with a memory only queue and a persistent queue written on top of Sqlite. In case you want to provide your own persistence layer or in memory queue, you can do so by providing a custom [Queue Factory][6].

* **Job Persistence** By default, Job Manager uses java serialization to persist jobs to disk. If you want to use another option (e.g. Json), you can provide a [Job Serializer][7].

* **Network Utility** By default, Job Manager queries [Connectivity Manager][8] to check if network is available or not (for network bound jobs). It also listens for `android.net.conn.CONNECTIVITY_CHANGE` event to detect network changes instantly (e.g. if you have pending network bound jobs, they will start as soon as network is recovered). If you want to customize this logic, you can provide a custom [Network Util][9]. If you do so, make sure you also implement [Network Event Provider][10]. Otherwise, JobManager will have to poll your utility and waste CPU cycles.

* **Job Schedulers** JobManager can work with other JobSchedulers to wake up the application when necessary. For integration, [see the wiki][16].

* **Dependency Injection** If you are using dependency injector, you can provide it via [injector][12] method. JobManager will call it before calling onAdded . If your job is persistent, it will also be called when job is deserialized from disk.

* **Multiple Job Managers** In case you need multiple Job Managers, you should provide an [id][13]. This will help them identify persistence layer when application re-starts.

* **Logs** To be able to see what is going on with jobs, you can provide a [custom logger][14]. Make sure your [isDebugEnabled][15] returns false on production to avoid unnecessary string generation.

[1]: https://github.com/birbit/android-priority-jobqueue/tree/master/jobqueue/src/com/birbit/android/jobqueue/config/Configuration.java
[2]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html
[3]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#minConsumerCount(int)
[4]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#maxConsumerCount(int)
[5]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#consumerKeepAlive(int)
[6]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#queueFactory(com.birbit.android.jobqueue.QueueFactory)
[7]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#jobSerializer(com.birbit.android.jobqueue.persistentQueue.sqlite.SqliteJobQueue.JobSerializer)
[8]: http://developer.android.com/reference/android/net/ConnectivityManager.html
[9]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#networkUtil(com.birbit.android.jobqueue.network.NetworkUtil)
[10]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/network/NetworkEventProvider.html
[11]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#loadFactor(int)
[12]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#injector(com.birbit.android.jobqueue.di.DependencyInjector)
[13]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#id(java.lang.String)
[14]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/config/Configuration.Builder.html#customLogger(com.birbit.android.jobqueue.log.CustomLogger)
[15]: http://birbit.github.io/android-priority-jobqueue/javadoc/com/birbit/android/jobqueue/log/CustomLogger.html#isDebugEnabled()
[16]: https://github.com/yigit/android-priority-jobqueue/wiki/Integration-with-JobScheduler-and-GcmNetworkManager