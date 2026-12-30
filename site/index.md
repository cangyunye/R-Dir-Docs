---
layout: home

hero:
  name: R-Dir
  text: 跨平台双栏文件管理器
  tagline: 基于 Tauri 2 + Rust + React 的资源管理器式文件管理工具——多标签 · 分屏 · Git 集成 · 表格 / JSON / XML 预览 · 批量改名 · 树形视图 · 双引擎搜索 · 压缩包查看 · SFTP
  actions:
    - theme: brand
      text: 使用指南
      link: /guide
    - theme: alt
      text: 功能演示
      link: /shots
    - theme: alt
      text: 快捷键速查
      link: /keys
    - theme: alt
      text: 下载安装包
      link: https://github.com/cangyunye/R-Dir/releases

features:
  - icon: 🗂️
    title: 多标签页与分屏
    details: 彩色标签、拖拽排序、双击重命名、快速切换筛选（Ctrl+Shift+L）、拖拽到标签追加标记；VSCode 式左右 / 上下 / 四宫格分屏与窗格边缘吸附停靠（v0.73，拖窗格头到目标内容区四边即可新分屏，带半窗预览），本地跨窗格拖拽默认剪切移动（Option/Alt 复制），本地 ↔ SFTP 自动上传/下载。
  - icon: ⌨️
    title: QuickJump 快速定位
    details: 列表聚焦时键入即弹出 fzf 式模糊匹配浮层，实时高亮、驱动列表滚动定位，回车直达。
  - icon: 🔍
    title: 双引擎搜索
    details: 文件名检索（fd 引擎，尊重 .gitignore）+ 内容搜索（行号 + 关键词高亮）；类型过滤（文件夹 / 文件 / 图片 / 视频 / 程序）三引擎贯通；结果可拖到窗格复制或垃圾箱删除。
  - icon: 🌿
    title: Git 集成
    details: 仓库窗格就地切换成 Git 视图（v0.66）：侧栏看分支 / 远程 / 标签，更改页勾选暂存、内嵌 diff、写完就提交，历史页沿时间线翻提交，Fetch / Pull / Push 带待推送清单确认；文件右键「Git 提交…」直达；顶栏 Git 按钮（带未提交脏点）与 Ctrl+Shift+G 直达（v0.71），状态栏分支芯片、与任意提交比较、恢复 HEAD；不再显示列表状态列，进出仓库布局一致。
  - icon: 🔁
    title: 比对与同步
    details: 一~三层目录差异比对、同步浏览联动导航、行级文本 diff（多编码）、Git Diff 直接渲染。
  - icon: 📊
    title: 表格与结构化预览
    details: xlsx / xls / CSV / TSV 直接出表格（多工作表、懒加载、搜索 / 密度 / 选区、列宽拖动、全表搜索、六格式复制、浅深双配色或跟随调色盘）；XML / JSON / YAML / TOML 只读结构树（2,000 节点内默认全展开、搜索祖先链、树形 / 原文切换、路径复制、全屏）；PDF / 图片 / 文本 / 压缩包内嵌预览。
  - icon: 🌐
    title: 远程与分享
    details: SFTP 密码 / 密钥双认证 + 连接池，建连可取消；HTTP autoindex 目录；SMB / NFS 直连；目录一键分享（token、二维码、断点续传）。
  - icon: 🧰
    title: 任务面板与压缩包
    details: 左下角多任务进度卡片（逐任务取消 / 字节速度）；zip / tar 应用内浏览、解压、包内删除与添加；操作气泡卡片化。
  - icon: ↩️
    title: 撤销与剪贴板互操作
    details: 复制 / 移动 / 重命名 / 删除全部可撤销重做；与系统剪贴板双向互通（剪切置灰 Windows 语义）；同名冲突逐条裁决；文件占用检测（查看占用进程 + 结束进程）。
  - icon: ✏️
    title: 批量改名与三种视图
    details: 规则引擎批量改名（查找替换 / 前后缀 / 编号，预览分页表 + 平台校验）；详情列表 / 大图标 / 树形列表三视图，大图标自带真实缩略图与图片查看器（v0.67），访达式懒加载树 + 嵌套预览。
  - icon: 🧩
    title: 插件化与自定义
    details: sftp / http / share / smb / nfs / git / archive / index-search 等插件可启停与更新；系统原生文件图标可切回内置；快捷键全量自定义 + F1 一览；设置以标签页全屏打开，关于页内置最近 5 版更新日志（v0.72）；会话恢复 + 标签收藏夹。
---

## 先睹为快

![Git 视图（v0.66）——仓库窗格就地切换：侧栏分支 / 远程 / 标签，更改页勾选暂存、内嵌 diff、直接提交](/shots/113-git-view-changes.png)

**Git 视图**：在仓库目录里右键文件 →「Git 提交…」，窗格就地变成 Git 视图——左侧看分支、远程与标签，更改页勾选即暂存、右栏直接看 diff、写完说明就提交；历史页沿着时间线翻提交，选中即看变更文件与 diff。头部的 Fetch / Pull / Push 带待推送清单确认，状态栏分支芯片一眼看到改动与领先 / 落后。

![Excel 表格预览——创角配置表.xlsx 多工作表、表头与数据网格](/shots/97-xlsx-preview.png)

**Excel 表格预览**：xlsx / xlsm / xlsb / xls / ods 无需外部 Office，预览栏 / 浏览模式直接出表格——多工作表页签、首行作表头、懒加载虚拟滚动、搜索与行列选区，还能按 CSV / TSV / JSON / YAML / Markdown / HTML 一键复制。

![批量改名——规则面板 + 预览分页表 + 冲突统计](/shots/82-batch-rename.png)

**批量改名**：查找替换 / 前后缀 / 连续编号，或按通配符 / 正则 / 包含文本匹配当前目录；右侧实时统计参与 / 待改名 / 冲突，预览表逐行显示新名与状态，执行前就能确认结果。
