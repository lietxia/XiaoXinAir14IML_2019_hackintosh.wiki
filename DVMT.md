# 为什么需要修改DVMT？
修改DVMT可以让HDMI更好的工作。

## 工具
1. Universal BIOS Backup ToolKit 2.0.exe https://www.softpedia.com/get/System/Back-Up-and-Recovery/Universal-BIOS-Backup-ToolKit.shtml

2. UEFITool https://github.com/LongSoft/UEFITool/releases

3. Universal-IFR-Extractor https://github.com/LongSoft/Universal-IFR-Extractor/releases

4. InsydeH2OUVE  http://en.inspur.com/eportal/fileDir/en_active_download/biosbmc/Inspur%20TS860M5/TS860M5_BIOS_4.0.04_20190424.zip


## 1.提取BIOS

1. DVMT Pre-Allocated变量偏移值查找
利用UEFITool和IRFExtractor工具提取BIOS Setup菜单变量文档（XiaoxinPro bios IFR.txt），查找DVMT Pre-Allocated变量的信息，具体方法可参考https://www.bilibili.com/read/CV4646116 或 https://www.misonsky.cn/115.html 

2. 提取有用的信息：
![Picture1](https://user-images.githubusercontent.com/7046884/78995118-43139100-7b74-11ea-8697-c74793670291.png)
```
DVMT Pre-Allocated, VarStoreInfo: 0x107, VarStore: 0x2
DefaultId: 0x0, Value: 0x1
```
其中，`VarStore:0x2` 指明了该变量所在的空间（表格），`VarStoreInfo:0x107` 指明了该变量在表格中的偏移地址(offset)，`DefaultId:0x0, Value:0x1` 指明了该变量的初始值，通过下表可知，`0x1`代表`32M`，我们需要的`64M`对应的值为`0x2`；

3. 通过查找高级菜单（Advanced）所在的表单，找出该变量所在变量空间（0x2）的名称  
![Picture2](https://user-images.githubusercontent.com/7046884/78996100-77884c80-7b76-11ea-8354-18c64305262b.png)

4. 从图可知，`0x2`对应的变量空间名称为`SaSetup`，大小为：`0x22B` 
![Picture3](https://user-images.githubusercontent.com/7046884/78996110-7c4d0080-7b76-11ea-8aef-c86ba15e0fb4.png)

5. 总结：修改DVMT Pre-Allocated的值需要在BIOS变量中找到名为`SaSetup`的空间，并把偏移量为`0x107`的数值由`0x1`改成`0x2`。

## 2-1. GUI方法
1. 打开InsydeH2OUVE文件夹，先以管理员身份运行`WDFInst.exe`安装工具驱动  
![Picture4](https://user-images.githubusercontent.com/7046884/78996116-7e16c400-7b76-11ea-9f42-ce1012cf9f0d.png)

2. 以管理员身份运行`H2OUVE-W-GUIx64.exe`程序  
![Picture5](https://user-images.githubusercontent.com/7046884/78996120-7fe08780-7b76-11ea-8935-30b5bc2fff9a.png)

3. 选择`File` -> `Load runtime`读取当前BIOS状态  
![Picture6](https://user-images.githubusercontent.com/7046884/78996646-9d622100-7b77-11ea-8c0c-c36a2a71f1df.png)

4. 选择左侧`Variable`菜单，获取当前BIOS变量
![Picture7](https://user-images.githubusercontent.com/7046884/78996655-9fc47b00-7b77-11ea-9bf1-92a2bc7bd838.png)

5. 找到名称为SaSetup的空间（双击后可看到该空间内的所有变量，可根据最后一个变量所在的偏移地址得出空间大小，与步骤0中的空间大小比对，从而确定找到的空间是正确的），并找到偏移量为0x107的数值（可与步骤0中的初始值比对，进一步确认是否需要修改的变量）。
![Picture8](https://user-images.githubusercontent.com/7046884/78996661-a2bf6b80-7b77-11ea-83c0-09bfc36c17e8.png)

6. 修改该数值为`02`，并保存数据（保存前确认该空间被选中——前方的√打上）
![Picture9](https://user-images.githubusercontent.com/7046884/78996668-a521c580-7b77-11ea-9083-1e0ba0e2b22b.png)

7. 看到提示保存变量成功的提示后，说明已修改成功，此时可重启电脑让其生效。
![Picture10](https://user-images.githubusercontent.com/7046884/78996671-a6eb8900-7b77-11ea-8178-1efc289ca91e.png)

## 2-2. 命令行方法
1. 以管理员身份运行CMD或PowerShell，进入InsydeH2OUVE所在目录，运行WDFInst.exe安装工具驱动
![Picture11](https://user-images.githubusercontent.com/7046884/78996910-29744880-7b78-11ea-8183-3a0f7b5957be.png)

2. 提取命名为SaSetup的变量列表到一个txt文件，输入  
```
.\H2OUVE-W-CONSOLEx64.exe -gv sasetup.txt -n SaSetup
```
![Picture12](https://user-images.githubusercontent.com/7046884/78997218-b0292580-7b78-11ea-991b-1ee382d842ba.png)

3. 打开提取到的sasetup.txt文件（可通过空间名称，空间大小确认所修改变量空间正确），找到偏移量为0x107的变量  
![Picture13](https://user-images.githubusercontent.com/7046884/78997076-7fe18700-7b78-11ea-8cde-3286ccd0af3b.png)

4. 把偏移量为0x107的变量01改成02，文件另存为`sasetup-64.txt`（原文件可作为备份文件）  

![Picture14](https://user-images.githubusercontent.com/7046884/78997097-853ed180-7b78-11ea-80ad-cdcccc8f2ffd.png)

5. 回到CMD或PowerShell界面，输入
```.\H2OUVE-W-CONSOLEx64.exe -sv sasetup-64.txt -n SaSetup```
把sasetup-64.txt写入BIOS

![Picture15](https://user-images.githubusercontent.com/7046884/78997146-938ced80-7b78-11ea-8ce1-75102ea1aeff.png)

6. 看到`Variable Index[001]: Set successfully!`后，说明已修改成功，此时可重启电脑让其生效。
