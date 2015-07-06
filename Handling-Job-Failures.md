Version **1.3.2** of the JobQueue adds ability to change a Job's priority or add delay when a job fails.

To take advantage of it, you need to override [Job#shouldReRunOnThrowable(Throwable throwable, int runCount,int maxRunCount)][1] and return a [RetryConstraint][2]. In this RetryConstraint object, you can set a new delay before retrying the Job or change the Job's priority.

### Exponential Backoff
A very common way of handling failures is using an exponential backoff strategy. To make it easy, Job Queue provides a convenience method to implement it. Here is a sample `shouldReRunOnThrowable` method that uses exponential backoff to handle failures.

    @Override
    protected RetryConstraint shouldReRunOnThrowable(Throwable throwable, int runCount, int maxRunCount) {
      return RetryConstraint.createExponentialBackoff(runCount, 1000 /*base delay*/);
    }

[1]: http://yigit.github.io/android-priority-jobqueue/javadoc/com/path/android/jobqueue/Job.html#shouldReRunOnThrowable(java.lang.Throwable,%20int,%20int)
[2]: http://yigit.github.io/android-priority-jobqueue/javadoc/com/path/android/jobqueue/RetryConstraint.html