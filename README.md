# 海克斯康三坐标学习笔记

PC-DMIS 2020 R1 学习资料库：速查、测头、坐标系、编程、脚本、报错与资料链接。非海克斯康官方，仅供个人学习。

## 目录
- `cheatsheets/` 速查（A0B0 测头旋转等）
- `probe/` 测头与校准
- `alignment/` 坐标系
- `programming/` 编程
- `scripts/` BASIC / Automation 脚本
- `troubleshooting/` 报错排查
- `resources/` 资料链接与学习路线

## 学习路线（12周）
1-2周 界面与测头 A/B 角度；3-4周 测头校准；5-6周 3-2-1 坐标系；7-8周 自动特征；9周 GD&T；10周 安全平面与避让；11周 报告；12周 BASIC 脚本。

## GitHub 核实仓库（2026-12-26 实查）
- IYATT-yx/pcdmis-export-data — PC-DMIS 数据导出工具
- josephvanpelt/PythonRunPcDmis — Python 调用 PC-DMIS 示例
- Kp61dude/cmm_libs — PC-DMIS 自建库
- aaranl/Hexagon_Search_Path_Script — PC-DMIS 搜索路径脚本
- OpenCMM/opencmm — 开源 CMM 系统
- wangzhao1122/PC-DMIS-Basic-Script-Editor — Basic 脚本编辑器说明

## 官方文档
PC-DMIS 2020.1 帮助中心：docs.hexagonmi.com/pcdmis/2020.1（入门教程、测头定义、角度校准、报告模板、BASIC 手册）

## 避坑
网上脚本先检查版本兼容不要直接运行；首次程序低速监督运行；检查测头旋转干涉与安全平面；确认单位 mm/inch。

## 自己改内容（不用找 Muse）
1. 手机打开本仓库，点开要改的文件（如 cheatsheets/my-notes.md）
2. 点铅笔图标编辑，改完点 Commit changes 保存
3. 网站几分钟后自动更新
