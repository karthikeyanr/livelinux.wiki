Welcome to the livelinux wiki!

https://ubuntuforums.org/showthread.php?t=2276498

`sudo apt-get install gdisk`

`sudo sgdisk --zap-all /dev/sdb `

`sudo sgdisk --new=1:0:0 --typecode=1:ef00 /dev/sdb`

`sudo mkfs.vfat -F32 -n GRUB2EFI /dev/sdb1 `

`sudo mount -t vfat /dev/sdb1 /mnt -o uid=1000,gid=1000,umask=022`

 `cd ~/Downloads/`

`unzip usb-pack_efi.zip`

`rsync -auv usb-pack_efi/ /mnt `


`sudo grub-install --removable --force --boot-directory=/mnt/boot --efi-directory=/mnt/EFI/BOOT /dev/sdb`

