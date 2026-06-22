Due to the nature of Protected VMs, SWIOTLB is required, but some kernels lack this feature.

Replacing or recompiling the kernel will resolve the issue (the kernel built into DroidVM can also be used).

The problematic kernel config item: `CONFIG_DMA_RESTRICT_POOL`

Distros that tested and confirmed to work correctly: Ubuntu (to be added)

Distros that experienced this issue: Alpine, Debian (to be added)