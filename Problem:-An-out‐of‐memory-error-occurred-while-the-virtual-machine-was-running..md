Logs when the problem occurred:
stdio/stderr: `page fault at 0xXXXX, attempt: -12` and `vcpu hit unknown error: Out of memory (os error 12)`

Due to an unknown reason within Gunyah, Gunyah cannot allocate memory properly when large pages are exhausted or when there are too many small pages.

This issue can be resolved by using the [pre-allocation module](https://github.com/Droid-VM/gh-hugepage-reserve) to reserve sufficient memory.

Please use this module with caution, as it may cause kernel crashes and bricking on a few machines.

Because this module reserves memory (2 GiB by default), please disable and disable the module when not in use.