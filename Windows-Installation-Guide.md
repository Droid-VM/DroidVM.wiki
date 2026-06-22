TODO

Recommended PE: https://bydjpe.winos.me/

Use Dism++ to import drivers for boot.wim (PE) or the system (full installation)

Signature verification needs to be disabled:

First, extract the BCD from \EFI\Microsoft\Boot and execute the following commands in CMD (do not use PowerShell):

```batch
bcdedit /store BCD /set {default} testsigning on
bcdedit /store BCD /set {default} nointegritychecks on
```

Then put it back