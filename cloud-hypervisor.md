Assume we started cloud-hypervisor with `--disk path=jammy.raw`

* `DeviceManager::make_virtio_block_device(self, disk_cfg)`
  * `disk_cfg` = `{path: jammy.raw, id: None, vhost_user: false, iommu: false, direct: false, ...}`
  * id is auto-assigned with `_disk0`
  * snapshot (result of `snapshot_from_id`) is None
  * image_type = `block_util::ImageType::Raw`


The above is called from:
* DeviceManager::make_virtio_block_device
* DeviceManager::make_virtio_block_devices
* DeviceManager::make_virtio_devices
* DeviceManager::create_devices
* Vm::new_from_memory_manager (vm.rs:585), which calls `device_manager.create_devices`. Just before that, `device_manager` is created.

And that is called from
* `Vmm::vm_boot` at `vmm/src/lib.rs:636`, which creates a new Vm.
* After Vm is created, `vm.boot` is called.


After `DeviceManager::create_devices` finish, `DeviceManager::add_pci_devices` is called. Which calls `add_virtio_pci_device`, which assigns `pci_segment_id` (=0) and `pci_device_bdf` (=8). BDF means bus device function, and is formatted as BB:DD.F. So 8 means 00:01.0, and second virtio device will be at 00:02.0 which means pci_device_bdf=16.

When booting:

```
[    0.328035] virtio-pci 0000:00:01.0: enabling device (0000 -> 0002)
[    0.330063] virtio-pci 0000:00:02.0: enabling device (0000 -> 0002)
[    0.331437] virtio-pci 0000:00:03.0: enabling device (0000 -> 0002)
[    0.332808] virtio-pci 0000:00:04.0: enabling device (0000 -> 0002)

...

Loading, please wait...
Starting version 249.11-0ubuntu3.9
[    0.552305] cryptd: max_cpu_qlen set to 1000   
[    0.576705] virtio_blk virtio0: [vda] 4612096 512-byte logical blocks (2.36 GB/2.20 GiB)
[    0.578704] AVX2 version of gcm_enc/dec engaged.
[    0.579302] AES CTR mode by8 optimization enabled
[    0.579314]  vda: vda1 vda14 vda15
[    0.591707] virtio_blk virtio1: [vdb] 16384 512-byte logical blocks (8.39 MB/8.00 MiB)
[    0.593416]  vdb:


```