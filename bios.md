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


![image](https://user-images.githubusercontent.com/7046884/104846116-f08daf00-5913-11eb-8348-a6ba1afcc137.png)
![image](https://user-images.githubusercontent.com/7046884/104846130-fe433480-5913-11eb-8e5e-89b82b234cfd.png)
![image](https://user-images.githubusercontent.com/7046884/104846136-04391580-5914-11eb-96e4-b99d3953cb97.png)
