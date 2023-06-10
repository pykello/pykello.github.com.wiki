* [Setting up PCI devices for VFIO pass-through](https://www.ibm.com/docs/en/linux-on-systems?topic=setup-pci)
* [Understanding VFIO and UIO Driver Framework ](https://youtu.be/uOQ5POP8hCs)



* [Memory in DPDK](https://www.dpdk.org/blog/2019/09/14/memory-in-dpdk-part-2-deep-dive-into-iova/)
  * PA mode
    * Virtual memory layout matches physical memory layout
    * Good: does not require IOMMU
    * Bad: Requires root
  * VA mode
    * Physical memory layout is not followed
    * Uses IOMMU to remap physical memory
    * Does not require privileges
  * Drivers
    * UIO only supports PA mode
    * VFIO can use IOMMU