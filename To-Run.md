# To Run:
## First time:
First, follow all the instructions in the ["After A Fresh Arch Linux Install"](https://github.com/abrantsma/Pneumo/wiki/After-A-Fresh-Arch-Linux-Install) wiki page.

## Original v4.m Script:
    $ octave
    octave 1:> run /home/rpi00/eidors/eidors-v3.8/eidors/startup.m
    octave 2:> run /home/rpi00/Pneumo/eitModelingDifferenceScript_v4.m

And that's it!

## Single Machine Multi-Threaded (Multi-Core) v5.m Script:
    $ octave
    octave 1:> run /home/rpi00/eidors/eidors-v3.8/eidors/startup.m
    octave 2:> run /home/rpi00/Pneumo/eitModelingDifferenceScript_v5t.m

## Cluster Computing (And Multi-Threaded) v5tr.m Script:

On all computers in the cluster:

    $ octave --eval "pserver(struct('use_tls',false))"

On the client computer:

    $ octave
    octave 1:> run /home/rpi00/eidors/eidors-v3.8/eidors/startup.m
    octave 2:> run /home/rpi00/Pneumo/eitModelingDifferenceScript_v5tr.m