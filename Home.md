Welcome to the debian-on-asus-c101p wiki


update april 2025
Found some interesting links.
Installing libreboot - https://libreboot.org/docs/install/chromebooks.html

Velvet OS. Readymade image with debian bookworm for Asus flipbook C101P
https://velvet-os.github.io/
https://github.com/hexdump0815/imagebuilder/releases/tag/231001-01

====


When trying to get debian working on the asus flip c101p I have tried out a lot of possibilities. The impressive cadmium project  used f2fs as filesystem, which made it impossible for me to resize the root filesystem. 

https://github.com/Maccraft123/Cadmium

I have found this excellent tutorial and managed to build a basic debian system that booted on a usb. It took a while, because it needed a debian stretch base to get it built. 

https://git.sceen.net/rbraun/debian_on_asus_c101pa.git

For anyone who would like to take a shortcut I made an image using rbrauns directions. Use this to quickstart your projects. It provides a basic stretch debian with wifi working. Steps to take:
- download debianbase.img (tbd)
- insert usb stick (NEXT STEPS WILL DESTROY EVERYTHING ON THE DISK)
- install recovery image creator in chromeos via chrome webstore
- click on setting top right and choose 'use local image'
- choose the image and finish the process
- reboot and choose ctrl - u
- login as root and start 'nmtui'
- choose your wifi and quit
- have fun with your debian on asus
- after setting up gnome, i noticed rotating login and desktop. This can be fixed by deleting the iio sensor proxy package
- apt purge iio-sensor-proxy

login: root

password: root



Sources:
https://github.com/archlinuxarm/wiki/pull/29
https://github.com/Maccraft123/Cadmium/issues/139
https://wiki.debian.org/InstallingDebianOn/Asus/C101PA
https://eramons.github.io/techblog/post/asuschromebook_debian/
https://archlinuxarm.org/platforms/armv8/rockchip/asus-chromebook-flip-c101pa