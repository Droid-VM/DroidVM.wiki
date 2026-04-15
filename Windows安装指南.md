TODO 待补充

建议使用的PE: https://bydjpe.winos.me/

使用Dism++为boot.wim（PE）或者系统（完整安装）导入驱动

需要关闭签名验证：

先将BCD从\EFI\Microsoft\Boot提取出来执行以下在CMD执行命令(请勿使用PowerShell)

```batch
bcdedit /store BCD /set {default} testsigning on
bcdedit /store BCD /set {default} nointegritychecks on
```

然后放回
