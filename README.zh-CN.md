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

## 软件界面

![表行数及空间统计用于确定检查顺序，记录完整性还需结合业务报表核验。](public-ReadSybDevice-01-TableStats-Yuhan.jpg)

表行数及空间统计用于确定检查顺序，记录完整性还需结合业务报表核验。

![同一项目的视图定义。先核对字段和引用的基础表，再测试查询。](public-ReadSybDevice-02-View-Yuhan.jpg)

同一项目的视图定义。先核对字段和引用的基础表，再测试查询。

## 项目实例

Windows 上一套 21.1 GB 的 ASE 12.5.0.3 数据库因设备文件部分受损无法联机，服务器记录错误 692。工程师分析两份数据设备和两份日志设备，提取业务记录及对象定义。客户反馈恢复后软件运行正常。

[查看详细记录](https://www.fixdatabase.com/news/112)

## 没有备份时还能评估吗？

先逐个检查现存设备上的可读页。缺页和后续覆盖都可能造成记录缺失，其他项目需单独评估。

## 软件获取与技术支持

本仓库提供产品文档。获取软件或咨询恢复方案，请发邮件至 [fixdatabase@163.com](mailto:fixdatabase@163.com?subject=ReadSybDevice)，说明数据库版本、故障时间、操作系统、数据与日志设备清单和 ASE 错误号。报错信息请先脱敏，勿在公开讨论中上传数据库文件、账号凭据或客户数据。

---

根据北京雨翰数据技术有限公司公众号 ReadSybDevice 产品介绍整理。 · [技术指南](https://github.com/fixdatabase/database-recovery-guide/blob/main/README.zh-CN.md) · [客户案例](https://github.com/fixdatabase/database-recovery-cases/blob/main/README.zh-CN.md)
