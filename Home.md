## # Welcome to the HPCM-Training wiki!

List cluster nodes
`cm node show`

Show root file system of build
`cm node show -O |cut -b 1-60`

Node specific attributes
`cmu_show_attributes`

List power status of nodes
`cm power status -t system`

Show images available for nodes
`cimage --show-images`
`cimage --set --tmpfs [image name] [kernel release] "[nodes]"`



