# About
I'll be talking on the defaults on choosing partition sizes

## Choosing Boot

While the [Arch Wiki](https://wiki.archlinux.org/title/partitioning) recommends 1GB, in my experience you can do just fine with 512MB

## Choosing Swap

This table provided by the [Red Hat Customer Portal](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/managing_storage_devices/getting-started-with-swap_managing-storage-devices) is a great guideline for choosing how much swap you need

| Amount of RAM | Recommended swap | If allowing hibernation |
|:-------------:|:----------------:|:-----------------------:|
| ⩽ 2 GB        | Your RAM x 2     | Your RAM x 3            |
| 2 - 8GB       | Your RAM         | Your RAM x 2            |
| 8 - 64GB      | Min 4GB          | Your RAM x 1.5          |
| > 64 GB       | Min 4GB          | Not recommended         |

Having a swap partition is important! While it might hurt a bit to allocate so much on systems with less RAM, it is necessary! If you're looking for a compromise, I believe 4GB is the sweet spot.

## Choosing Root & Home
Generally, you should give the rest of your disk's space to root, this should be minimum 32GB. [Source](https://wiki.archlinux.org/title/partitioning)

I don't like to do that and separate my home folder from root. The reason why I do this is in the case I want to reinstall Arch. BUT, you don't need to separate them.

So the question of how much should you allocate really depends from user to user. If you're separating root and home keep on reading, otherwise, use what's left over of your disk. Are you going to install many packages (apps)? Will you be doing checkups and checking on which packages you no longer use? 

If the answer is yes and no, I recommend min 80GB for both root and home
