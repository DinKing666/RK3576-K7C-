RK3576-K7C 游戏定向系统优化项目

项目概述

基于Kickpi K7C（RK3576）开发板完成底层设备树裁剪、系统冗余APP精简、CPU/GPU调度策略调校，将硬件资源定向供给游戏渲染场景使用；调试过程实测同平台K7固件镜像文件结构更纯净，编译优化后的镜像在K7硬件设备上运行稳定性、性能释放表现最优。
运行环境：Windows10 | 配套工具：RKDevTool、MIK、dtc.exe、ADB、lpunpack、simg2img
优化方向：闲置硬件DTS禁用 + 系统上层服务/预装程序精简 + GPU常驻高性能模式锁定

仓库整体目录结构说明

├── original_system  #原厂纯净固件文件

├── opt_sys_unpack  #解包修改文件+打包生成的优化镜像

├── tools  #项目全程所使用的全套修改、烧录工具

├── test_program #性能测试软件、待测游戏安装包、跑分程序

├── RK3576-K7C 游戏定向系统优化项目完整记录.md #全套项目验收报告

└── README.md #仓库说明文档

文件夹详细释义
1. original_system
存放K7C原厂出厂固件、原始update.img、原始boot.img、原始super.img等基线镜像文件，作为本次优化的基准对照文件。

2. opt_sys_unpack
包含两部分资料：①固件解包后的原始文件目录（DTS修改文件、system/vendor分区修改文件）；②经过DTS重编译、系统精简后重新打包输出的new-boot.img、优化版super.img、解除AVB校验的vbmeta镜像，为最终可烧录使用的固件文件。

3. tools
汇总本次镜像解包、反编译编译设备树、镜像打包、固件烧录、adb调试所使用的全部Windows端工具程序，方便复现整套修改流程。

4. test_program
存放安兔兔、3DMark跑分工具、负载采集脚本、本次待测游戏APK，所有用于数据采集、压力测试的程序文件统一收纳于此。
