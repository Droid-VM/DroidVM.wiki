出现问题时的日志：
stdio/stderr： `failed to initialize virtual machine No such device (os error 19)`

请尝试开启或关闭`预分配大页`选项

8 Gen 3由于内核部分gunyah内存分配问题导致无法正常启动（8E及以后重构了Gunyah的代码），小概率可以成功启动

如果可以编译内核则可以参考以下patch尝试修复

https://github.com/Andy312432/android_kernel_samsung_sm8650_gunyah/commit/3d8767092fa186b77dfcbc5fd14b53ae17b04bb2

https://github.com/Andy312432/android_kernel_samsung_sm8650_gunyah/commit/b2ffff284b1f8b6cd79c280fb746b27fb6f0cbae
