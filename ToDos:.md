# TODO:
* Format the Wiki
* Actually learn about octave forge parallel package.

    We already know how to do pserver
    We already know how to do pconnect
    Create an example that does local parallel processing.
    Create an example that does remote parallel processing.
    Create an example that does both local and remote parallel processing.

* Add more things to the linear instructions.
* Add more packages to the List of packages.
* Create a script on master that shows the speed of all four cores.

    The command for each is:
    $ sudo cat /sys/devices/system/cpu/cpu0/cpufreq/cpuinfo_cur_freq
    $ sudo cat /sys/devices/system/cpu/cpu1/cpufreq/cpuinfo_cur_freq
    $ sudo cat /sys/devices/system/cpu/cpu2/cpufreq/cpuinfo_cur_freq
    $ sudo cat /sys/devices/system/cpu/cpu3/cpufreq/cpuinfo_cur_freq
