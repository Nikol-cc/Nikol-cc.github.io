---
description: ARM Linux、驱动、DMA 和 RTOS 开发中的问题复盘
---

# 踩坑记录

这里记录嵌入式开发中容易重复发生的问题。每篇尽量保留现象、定位方法、修复动作和预防措施，方便在下一次板级调试时快速复用。

- [OK3568 定制 RT 内核：swcsm 驱动交叉编译与加载验证](./swcsm-cross-compile)
- [OK3568：把 swcsm 驱动打进 Docker 离线镜像](./swcsm-docker-image)
- [根文件系统同步：避免运行时目录和嵌套 rootfs](./rootfs)
- [OpenSSH / OpenSSL 升级：先验证依赖再替换服务](./openssh)
- [SSH 白名单防火墙：规则重建与失联保护](./firewall)
- [DMA 乒乓缓冲：长度计算、所有权和片外 RAM](./dma)
- [μC/OS 任务栈：用高水位判断真实余量](./ucos)
- [系统误操作恢复：串口、备份和分阶段恢复](./recovery)
