## configuration 配置
![image](https://user-images.githubusercontent.com/7046884/104845892-b8d23780-5912-11eb-80f3-16aef68267a7.png)

#### system time 系统时间
时:分:秒
#### system date 系统日期
月/日/年
#### wireless LAN 无线局域网wi-fi
* Enabled 打开（推荐）
* Disabled 关闭
#### intel virtual technology 虚拟化技术VT
打开后可以运行虚拟机，docker之类
* Enabled 打开（推荐）
* Disabled 关闭
#### intel threading technology 超线程技术HT
在每个处理器的线程级别提供并行操作,以便多线程软件能够更高效地运行
* Enabled 打开（推荐）
* Disabled 关闭
#### BIOS Back Flash /BIOS回刷
* Enabled 打开（推荐）：可以刷入比当前版本更低的BIOS
* Disabled 关闭：无法刷入比当前版本更低的BIOS
#### Hotkey mode 热键模式
* Disabled：F1～F12是功能键（F1帮助，F2重命名/FN+F2减小音量，FN+F3增大音量）
* Enabled：F1～F12是热键（F2减小音量，F3增大音量/FN+F1帮助，FN+F2重命名）
#### Always On USB 总是启用USB的供电
* Disabled：关机+充电状态=USB依然供电
* Enabled：关机+充电状态=USB不供电
#### Charge in battery mode 电池模式下提供USB充电
关机使用电池时，接入右前方的USB口依然能充电。
* Enabled 打开 
* Disabled 关闭（推荐）
#### System performance mode 系统性能模式
* quiet 安静
* balance 平衡
* performance 性能
#### oneKey battery 按键显示电量
关机时，按任意键，显示电池电量百分比
* Enabled 打开 
* Disabled 关闭（强烈推荐）进入隐藏BIOS必须关掉这个东西
#### Storage 硬盘
见下面的图
![image](https://user-images.githubusercontent.com/7046884/104846048-8117bf80-5913-11eb-80ba-f7a02fbe4e75.png)
#### controller Mode 控制器模式
* AHCI mode（必须！！）OpenCore和Clover，PE只能在此模式下正常运行
* RST mode /intel RST模式（它默认值，记得改成AHCI）

## security 安全
![image](https://user-images.githubusercontent.com/7046884/104846110-e1a6fc80-5913-11eb-8aaf-fa873c1ecd87.png)
#### set Administrator Password 设置管理员密码
#### set Hard Disk Password 设置硬盘密码
#### intel Platform trust technology 平台可信技术
英特尔平台可信技术，主要用于密钥管理（密钥的加密及存储）和安全认证服务，将安全信息存储于计算机硬件中。可以管理各种密钥，保证电脑安全
* Enabled 打开 
* Disabled 关闭（推荐）
#### Secure Boot 安全启动
打开安全启动，引导程序必须有证书。clover和openCore是没有证书的，必须关闭。
* Enabled 打开 
* Disabled 关闭（必须！！）
#### reset to setup mode 重置为设定模式
#### restore factory keys 恢复出厂设置（会重置密钥，别轻易选！！）

#### intel(R) SGX 
![image](https://user-images.githubusercontent.com/7046884/104846116-f08daf00-5913-11eb-8348-a6ba1afcc137.png)
intel(R) SGX control /intel SGX控制  
关掉会丢失指纹功能，打开好像会影响黑苹果
* Enabled 打开 
* Disabled 关闭（推荐）
* software controlled 软件控制

## boot 启动
![image](https://user-images.githubusercontent.com/7046884/104846130-fe433480-5913-11eb-8e5e-89b82b234cfd.png)
#### boot mode 启动模式
* UEFI（推荐）传统启动基本上没啥用了
* legacy support：支持传统启动
#### USB boot /USB 启动
* Enabled 打开（推荐）
* Disabled 关闭
#### PXE Boot to LAN /PXE网络启动
一种网络批量装系统的方式，一般人很难用到
* Enabled 打开
* Disabled 关闭（推荐）

下面是EFI的启动顺序，上下调节他们优先级

## Exit 退出
![image](https://user-images.githubusercontent.com/7046884/104846136-04391580-5914-11eb-96e4-b99d3953cb97.png)

#### exit saving changes 退出+保存修改
#### exit discarding changes 退出+不保存修改
#### discarding changes 不保存修改
#### saving changes 保存修改
#### load Default settings 加载默认设置
#### OS optimized Defaults
* Enabled 打开 会加载win8 64位的安装设置
* Disabled 关闭（推荐）会加载传统的设置