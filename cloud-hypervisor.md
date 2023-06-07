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

