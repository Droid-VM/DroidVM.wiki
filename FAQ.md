1. Unable to input on Windows system

   Currently, a driver modification to support Protected VM is required. This driver is not yet publicly released.

   Driver source code: [Droid-VM/gunyah-guest-drivers-windows](https://github.com/Droid-VM/gunyah-guest-drivers-windows)

   Related documentation: [Windows Installation Guide](Windows Installation Guide)

2. Linux system freezes during startup, stdio log shows `host access to lent memory region at 0xXXX`

   Due to the characteristics of Protected VM, SWIOTLB is required. However, some kernels lack this feature. Replacing or recompiling the kernel will solve the problem (you can also use the kernel built into DroidVM).

   The config item causing the problem: `CONFIG_DMA_RESTRICT_POOL`

   [More information](Problem%3A-The-virtual-machine's-system-does-not-support-SWIOTLB-Restrict-DMA-Pool%2e)

3. During startup, the system disconnects and exits, resulting in the stdio logs showing `page fault at 0xXXXX, attempt: -12` and `vcpu hit unknown error: Out of memory (os error 12)`.

   The system's large page memory has been exhausted. Please use the [pre-allocated module](https://github.com/Droid-VM/gh-hugepage-reserve)

   Please use this module with caution, as it may cause kernel crashes and bricking on a small number of machines.

   Because this module reserves memory (default 2GiB), please disable and stop the module when not in use.

   [More Information](Problem%3A-An-out%E2%80%90of%E2%80%90memory-error-occurred-while-the-virtual-machine-was-running%2e)

4. Qualcomm Snapdragon 8 Gen 3 fails to boot

   The 8 Gen 3 fails to boot normally due to a part of the kernel's Gunyah memory allocation issue (8E and later versions refactored the Gunyah code). It may boot successfully with a small probability.

   If you can compile the kernel, you can try to fix it using the following patch.

   https://github.com/Andy312432/android_kernel_samsung_sm8650_gunyah/commit/3d8767092fa186b77dfcbc5fd14b53ae17b04bb2

   https://github.com/Andy312432/android_kernel_samsung_sm8650_gunyah/commit/b2ffff284b1f8b6cd79c280fb746b27fb6f0cbae

   [More Information](Problem%3A-Gunyah-Resource-Manager-refuses-to-start-the-virtual-machine%2e)

5. When starting Windows, the message "Press any key to boot from CD or DVD" appears.

   This prompts you to press any key to boot from CD or DVD. Please press any key on your keyboard.

6. TODO: For any new issues not listed, please create an issue.