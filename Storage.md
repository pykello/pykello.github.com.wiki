# Storage

## NVMe
* [A quick tour of NVMe](https://metebalci.com/blog/a-quick-tour-of-nvm-express-nvme/)
* Getting number of queus: `sudo nvme get-feature /dev/nvme0n1 --feature-id=7 -H`
* [NVMe reference](https://nvmexpress.org/wp-content/uploads/NVM-Express-1_3b-2018.05.04-ratified.pdf)

## Other
* [pykello/Storage Tutorials](https://gist.github.com/pykello/c6eddd2d079af34b1f3b449a0cf2112d)

## Commands

### ls
* Get **allocated** space: `ls --size -1 ...`
* Get index number of each file: `ls --inode ...`
* Get filename, allocated blocks, and file size: `ls -ls metadata2.bin | awk '{ printf("%s\t%s\t%s\n", $10, $1, $6) }'`

## blockdev
* Get physical block size: `blockdev --getpbsz /dev/nvme0n`
* Get logical size: `blockdev --getbsz /dev/nvme0n1`

