Assume we started cloud-hypervisor with `--disk path=jammy.raw`

* `DeviceManager::make_virtio_block_device(self, disk_cfg)`
  * `disk_cfg` = `{path: jammy.raw, id: None, vhost_user: false, iommu: false, direct: false, ...}`
  * 