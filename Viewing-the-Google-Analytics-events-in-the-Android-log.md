There are several preparatory steps, such as installing `adb` on your computer to enable you to interact with a local Android device, which will enable you to see evidence of the various events being written and sent by Google Analytics as part of the ReviewReviews app.

You may find equally viable alternatives e.g. to view the logs using an Android app. However, enabling debug log messages seems to need us to issue an `adb` command.

https://developers.google.com/android/reference/com/google/android/gms/analytics/Logger

For Debian there's now a package for `adb` https://packages.debian.org/sid/android-tools-adb 
`sudo apt-get install android-tools-adb` should get you what you need provided you have `sudo` rights and know your linux user's password, etc.

For Windows here's a more convoluted process, described here: http://lifehacker.com/the-easiest-way-to-install-androids-adb-and-fastboot-to-1586992378

I'll try to dig out the process for OSX.
