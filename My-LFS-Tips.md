### I recommend people who are going to try LFS read these tips as it may help you especially if you are still not confident with the Linux backend.

* Once you exit you shell, terminal or worse, your VM reboots, you might be in for a rough time.
  * People should make a list of what commands to execute once for example the VM crashes or reboots.
    * Varying the different stages or parts of the guide.
    * I guess to do LFS you should have to understand how to get back into that shell state, these maybe:
      * Mounting drives
      * Environmental variables you might need to set
      * chroot variables (Still using packges in /tools[Chapter5] or the /usr [Chapter6,7]

* Compile with just 1 thread. Safer the better especially on your first try. You do not want to encounter some issues brought by wrong compilation halfway through chapter 6. Again, just use "make -j1", it works better as I have encountered problems with "make -j4" even when being aware of certain packages or doing the occasional "make -j1" in packages that required "-j1". In addition to this, my VM crashed one time at "-j4", I did not take notes on what things to mount




```
Error: Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block
Error: VFS: Cannot open root device "sdxX" or unknown-block
Error: Please append a correct "root=" boot option; here are the available partitions: <NOTHING!>
```

* For the kernel booting issue and how you might get it to work (after 3 rebuilds more than a week of troubleshooting)
  * initrd/initramfs did help me in booting my system in some setups, however in the ideal setup, you should be fine without this
  * If from VMWare, Disk driver is usually SCSI, remove the disk and re-add/attach the disk but with a "SATA" driver instead.
    * Took me more than a week and a few rebuilds to accidentally stumble on this
      * There are ways to make the SCSI work, I tried a bit but had not reached that state yet
      * For me to check that the file system was at least there and working, I temporarily used the kernel of the host machine (in this case, Ubuntu 5.3.0-x with its initrd.img)


* Remember to take snapshots of your VM for each chapter

* Again, in building LFS always be aware on how to enter the environment
  * User? (LFS/chroot with tools envs or chroot with actual permanent bash)
  * What to mount

* I found that having /boot within the same/main partition is simpler for beginners

* 1st attempt in building it should be the longest. Why? Because you need and **should** read everything it says such as the description of packages and what each command does. After all this is the point of LFS, for people to learn. 

### Morale tips
* Frustrating as it is, after "nth" rebuild, don't give up. If you feel that you have tried nearly a month or so, take a break and work on another small thing first. 

* For help, search engines are your friend. Also, refer to the LFS-mailing list as it gives you some ideas and hope. As long as there are new things you have not tried, there is hope. If you are running out of things to try, you need to either search harder or change you search keywords a bit then let everything be slowly digested by your brain by taking a break.

* In the end, I am much more knowledgable in Linux than I was 2 months before this post.