Log when the problem occurred:
stdio/stderr: `failed to initialize virtual machine No such device (os error 19)`

Please try enabling or disabling the `Prepare Lend mTHP` option

8 Gen 3. A kernel-level Gunyah memory allocation issue prevents normal startup (Gunyah code was refactored in 8E and later versions). There's a small chance it will boot successfully.

If you can compile the kernel, you can try fixing it using the following patches:

https://github.com/Andy312432/android_kernel_samsung_sm8650_gunyah/commit/3d8767092fa186b77dfcbc5fd14b53ae17b04bb2

https://github.com/Andy312432/android_kernel_samsung_sm8650_gunyah/commit/b2ffff284b1f8b6cd79c280fb746b27fb6f0cbae