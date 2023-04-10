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

[Link](https://www.tecmint.com/setup-drbd-storage-replication-on-centos-7/)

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