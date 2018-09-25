These commands will create a swap storage of 34 GB (replace 34 with 2 to create 2 GB) on the machine. The existing storage will be used for this purpose. It is used by the system when it is out of RAM.

sudo /bin/dd if=/dev/zero of=/mnt/swap bs=1G count=34

sudo /sbin/mkswap /mnt/swap

sudo chmod 600 /mnt/swap

sudo /sbin/swapon /mnt/swap