由于Protected VM的特性，需要使用SWIOTLB，但有的内核缺失该功能，更换内核或重新编译内核即可解决（也可使用DroidVM内置的内核）

导致问题的config项：`CONFIG_DMA_RESTRICT_POOL`

测试可以正常使用的系统：Ubuntu (待补充）

测试会出现该问题的系统：Alpine, Debian (待补充）

