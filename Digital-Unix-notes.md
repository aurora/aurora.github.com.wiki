This are some DEC Alpha / Digital Unix related notes collected from various sources.

## How to reset the root password?

* Press ^C or ^P during boot or press HALT button after boot to enter srm.
* At the srm prompt (>>>) enter `boot -fl s` to boot into single-user mode.
* After booting single-user mode only /root is mounted. Execute `mount -a` to mount the other filesystems.
* Execute `passwd` to set a new root password.
