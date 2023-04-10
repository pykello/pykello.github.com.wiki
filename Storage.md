## Creating a virtual loop device

```
sudo dd if=/dev/zero of=virtblock.img bs=100M count=1
sudo losetup -fP virtblock.img
sudo losetup -a

-- creating fs & mounting
sudo mkfs.ext4 /dev/loop3
sudo mkdir /loopfs
sudo mount -o loop /dev/loop3 /loopfs

-- removing
sudo umount /loopfs
sudo rmdir /loopfs
sudo losetup -d /dev/loop3
sudo rm virtblock.img
```

## Setting up drbd

* [Link](https://www.tecmint.com/setup-drbd-storage-replication-on-centos-7/)
* [Link ubuntu](https://unixcop.com/drbd-on-ubuntu/)

```
sudo apt install drbd-utils
```

Backup the original config file:

```
sudo mv /etc/drbd.d/global_common.conf /etc/drbd.d/global_common.conf.orig
```

add the following to global_common.conf:

```
global {
 usage-count  yes;
}
common {
 net {
  protocol C;
 }
}
```

Edit `/etc/drbd.d/test.res` and add resource:

```
resource test {
        on vm13zsdd {
 		device /dev/drbd0;
       		disk /dev/loop3;
        		meta-disk internal;	
                	address fdc2:e928:ef3b:e88f:::7789;
        }
        on vm4ma2g0  {
		device /dev/drbd0;
        	disk /dev/loop3;
        		meta-disk internal;
                	address fd8f:2929:8b90:9df8:::7789;
        }
}
}
```
