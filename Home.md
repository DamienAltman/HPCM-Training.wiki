## # Welcome to the HPCM-Training wiki!

List cluster nodes
`cm node show`

Show root file system of build
`cm node show -O |cut -b 1-60`

Node specific attributes
`cmu_show_attributes`

List power status of nodes
`cm power status -t system`

Set non-ice compute tmpfs root mode
`cm node set --rootfs tmpfs -n "n*"`

Set ice compute tmpfs mode
`cimage --show-images`
`cimage --set --tmpfs [image name] [kernel release] "[nodes]"`

CM node set root FS with NFS compute (non ice)
`cm node set --rootfs nfs -n n0`

# PDSH
`pdsh -g su-leader uptime`

`pdsh -g compute,su-leader dmidecode -s system-product-name |dshbak -c`

`pdcp -w node[1-24] filename /dir`



