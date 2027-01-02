# ReadSybDevice

[English](README.md) · **简体中文** · [产品官网](https://www.fixdatabase.com/product/12) · [获取软件](mailto:fixdatabase@163.com?subject=ReadSybDevice)

**Sybase ASE 数据恢复**

Sybase ASE 数据库无法联机时，ReadSybDevice 可离线分析设备文件，提取可读记录以及视图、存储过程和触发器等对象定义。

**产品资料列出的适用版本**　Sybase ASE 10.0.x、11.0.x、11.5.x、11.9.x、12.0.x、12.5.x、15.0.x、15.5.x、15.7.x、16.0.x、16.1.x

## 按现有材料选择恢复路径

保留原件，在副本上操作。先列出需要恢复的表和时间范围，再检查可用材料。

| 现场情况 | 检查步骤 |
| --- | --- |
| 数据设备 | 在设备副本上识别目标数据库与表，核对字段定义和可读记录。 |
| 仅存日志设备 | 查找与关键表有关的事务，评估现存日志能覆盖的变更范围。 |
| 分区无法挂载 | 扫描磁盘镜像，提取 ASE 碎片并判断能否重建设备文件。 |

## 提取前先核对设备范围

一个 ASE 业务库的数据和日志可能分布在多个设备上。先列出所有相关设备，避免仅凭一个 `.dat` 文件名判断材料是否齐全。如果只有部分对象无法访问，可以检查 `sysobjects` 等系统表和对应索引。备份无法正常装载时，还可检查其中的可读数据页。

另一次 ASE 15.7 SP103 项目中，Linux ext4 分区无法挂载。工程师在磁盘镜像中识别并重组设备文件碎片，恢复了客户指定的病案库。原案中的 500 GB 是项目数据库规模，验收范围限定在指定病案库。

## 软件界面

![表行数及空间统计用于确定检查顺序，记录完整性还需结合业务报表核验。](public-ReadSybDevice-01-TableStats-Yuhan.jpg)

表行数及空间统计用于确定检查顺序，记录完整性还需结合业务报表核验。

![同一项目的视图定义。先核对字段和引用的基础表，再测试查询。](public-ReadSybDevice-02-View-Yuhan.jpg)

同一项目的视图定义。先核对字段和引用的基础表，再测试查询。

## 项目实例

### [两组 ASE 设备文件，为什么涉及三个业务库？](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-eking-goldtop.zh-CN.md)

两张文件清单共列出 17 个条目，三个业务库无法联机。结合 GOLDTOP ERP 出货通知单与品号列表，核对恢复后的业务记录。

### [ASE 报错 1142 和 1108，怎样对照排查？](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-raid-1142-1108.zh-CN.md)

RAID 故障后，36 GB 的医保接口库无法联机。对照 OAM 页检查和分配区释放报错，核对对象与索引编号。

### [ASE 报错 3401，检查点提示说明了什么？](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-3401-checkpoint-makop.zh-CN.md)

三个业务库无法联机。案例解读检查点报错，并说明如何通过账套管理列表核对账套与数据库的对应关系。

### [ASE 设备文件大小相同，能当成副本吗？](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-windows-his-raid.zh-CN.md)

医院 HIS 的 60 GB 业务库因 RAID 故障无法联机。对照设备文件清单、应用主界面和门诊查询结果，区分各自能验证的内容。

### [ASE 启动日志里的 master 恢复失败怎么看？](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-aix-master-200gb.zh-CN.md)

AIX 服务器异常掉电后，Sybase ASE 12.5.2 实例无法启动。结合检查点报错和退出信息，定位 master 库恢复失败的阶段。

### [ASE 日志里有 online，业务库就能用了吗？](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-aix-jxc-269gb.zh-CN.md)

AIX 磁盘阵列故障后，269 GB 的 JXC 库无法联机。对照启动日志，分别判断引擎状态、数据库恢复动作和业务访问结果。

### [某运营商校讯通 1.2TB Sybase ASE 数据库损坏恢复案例](https://github.com/fixdatabase/database-recovery-cases/blob/main/sybase-ase-xiaoxuntong.zh-CN.md)

生产库和压缩备份同时受损，整库还原在 98% 时中断。工程师先用 32 GiB 设备文件样本核对教师表的字段和索引，再从受损备份中按页提取学生、家长和教师记录。

### Sybase ASE 12.5.0.3 报错 692

Windows 上一套 21.1 GB 的 ASE 12.5.0.3 数据库因设备文件部分受损无法联机，服务器记录错误 692。工程师分析两份数据设备和两份日志设备，提取业务记录及对象定义。客户反馈恢复后软件运行正常。

[查看详细记录](https://www.fixdatabase.com/news/112)

## 没有备份时还能评估吗？

先逐个检查现存设备上的可读页。缺页和后续覆盖都可能造成记录缺失，其他项目需单独评估。

## 软件获取与技术支持

本仓库提供产品文档。获取软件或咨询恢复方案，请发邮件至 [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=ReadSybDevice)，说明数据库版本、故障时间、操作系统、数据与日志设备清单和 ASE 错误号。报错信息请先脱敏，勿在公开讨论中上传数据库文件、账号凭据或客户数据。

---

[技术指南](https://github.com/fixdatabase/database-recovery-guide/blob/main/README.zh-CN.md) · [客户案例](https://github.com/fixdatabase/database-recovery-cases/blob/main/README.zh-CN.md)
