# Operations after installation (unfinished)
## epel installation
For we want some rpm or some other format packages to be installed to achieve these functions that the computer didn't have before, we need to get a third party source. Installing epel sourve can help us to achieve our goal. Epel source is one of the official source, with the aim to widen the download menu of yum it always be downloaded at first.  
So did we.  
We typed these codes beneath in the terminal.  
`rpm -e epel-release`  
`wget -P /etc/yum.repos.d/ http://mirrors.aliyun.com/repo/epel-6.repo`
## Inputing
Ibus.
## WPS
There we met a obstacle. We can't even use any son software of WPS because of the loss of typeface.  
How to settle this problem down? Here's the answer.  
We find typeface files on the website(their format is .tty), `cp` them into menu which we use `mkdir /.fonts` to create.
## Mount other partitions
Find those partitions whose format is ntfs, which means its partition belongs to WIN. But we expect to access these partitions via Linux itself no through changing an operation, so we should mount these two partitions to a location in Linux.  
When we tried to mount them directly, we failed. The error massage said that  
> The NTFS partition is in an unsafe state. Please resume and shutdown  
Windows fully (no hibernation or fast restarting), or mount the volume  
read-only with the 'ro' mount option.  

So we `yum list | grep ntfs`, and found two packages we need to install if we want to make that error disappear. Adding one thing, we can mount them successfully without these two packages but we can't do any operations there except `cp`.  
After installation, we mounted again and succeeded.  
To confirm that every time we set up the machine these two partitions are already mounted, we put the information into file /etc/fstab.  
> # <file system> <mount point> <type> <options> <dump> <pass>  
>proc        /proc              proc            defaults              0       0  
>/dev/hda1   /                  ext3            errors=remount-ro     0       1  
>/swapfile   swap               swap            defaults              0       0  
>/dev/hdc    /media/cdrom0      udf,iso9660     user,noauto           0       0  

We immitated the format and put two lines in the file and succeeded.