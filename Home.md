# AtomLib 文档

AtomLib 为 Minecraft 模组宿主提供 Skija 绘制、Yoga 布局和可选控件。宿主仍负责自己的页面、业务状态和生命周期。

[公开下载](https://github.com/NoWordz/AtomLib-Mod/releases) · [问题反馈](https://github.com/NoWordz/AtomLib-Mod/issues) · [English](https://github.com/NoWordz/AtomLib-Mod/wiki/English)

## 你想做什么？

| 我想…… | 阅读 |
| --- | --- |
| 安装依赖、接入一个界面 | [快速开始](https://github.com/NoWordz/AtomLib-Mod/wiki/quickstart) · [开发环境](https://github.com/NoWordz/AtomLib-Mod/wiki/getting-started) |
| 理解库与宿主如何分工 | [架构与生命周期](https://github.com/NoWordz/AtomLib-Mod/wiki/architecture) |
| 使用按钮、滑条、弹窗与输入 | [控件与宿主接线](https://github.com/NoWordz/AtomLib-Mod/wiki/controls) |
| 处理字体、换行、图片与资源释放 | [文本与运行时](https://github.com/NoWordz/AtomLib-Mod/wiki/runtime) |
| 使用主题与默认皮肤 | [AtomDefault 与外观](https://github.com/NoWordz/AtomLib-Mod/wiki/design-package) |
| 隔离多个窗口、文本输入、虚拟网格与表格 | [会话与通用前端能力](https://github.com/NoWordz/AtomLib-Mod/wiki/sessions) |
| 接入背景模糊或原版物品图标 | [背景模糊](https://github.com/NoWordz/AtomLib-Mod/wiki/backdrop) · [物品图标](https://github.com/NoWordz/AtomLib-Mod/wiki/item-icons) |
| 构建、检查产物或排查问题 | [开发与排查](https://github.com/NoWordz/AtomLib-Mod/wiki/development) |

## 三条先知道

安装时选择与 Minecraft 版本和加载器匹配的 JAR。加载器要求、安装步骤和桌面原生库见 [兼容性表](https://github.com/NoWordz/AtomLib-Mod/blob/main/README.md#%E5%85%BC%E5%AE%B9%E6%80%A7)。发布包保留各自的依赖声明。

宿主负责转发输入并管理资源生命周期。
