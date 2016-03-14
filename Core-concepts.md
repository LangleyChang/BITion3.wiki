## Flow Chart
![flow chart](http://i.imgur.com/3Eomklo.png)

This is the main flow of the BITion3, assuming the `Service` is always awake since boot completed.

However, the `Service` is fragile, because some ROMs of Android can directly kill the process in its background manager when you close the app. Thus, an independent process for the background service is needed to avoid this.

Yet not enough...the background service may be killed by system or user. So I choose to setup a `AlarmManager` to wake up the service at regular time, like WeChat does. In this way, the necessary data should be reserved at the moment of destroy for restoring at the next launch.

