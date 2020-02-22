# 声卡说明
我们的声卡是`Conexant CX8070`这个声卡已经有人做了适配的，我们只要把声卡ID改成15即可。

# 步骤

1. 删掉 EFI分区下 `EFI\CLOVER\kexts\other` 下万能声卡驱动 `VoodooHDA.kext` 等等
2. 下载最新的 [AppleALC.kext](https://github.com/acidanthera/AppleALC/releases)放到`EFI\CLOVER\kexts\other`
3. 纯文本编辑器（记事本等）打开 `EFI\CLOVER\config.plist`
4. 查找`<key>Arguments</key>` 在 `<string>`后面加`alcid=15`
5. 查找`<key>PciRoot(0x0)/Pci(0x1f,0x3)</key> `在`<key>layout-id</key>`后面一行改成`<integer>15</integer>`
> 下面2步不知道重不重要
6. 查找`FixHDA`, `AddHDMI` 和 `UseIntelHDMI` 如果下面一行是`true`就改成`flase`
7. 查找`<key>Audio</key>` 在`<key>Inject</key>`下面一行改成`<string>No</string>`