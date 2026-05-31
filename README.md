# Easy Translate

一个随手做的 Zotero PDF 翻译插件 demo，用于阅读外文文献。

Easy Translate 可以在 Zotero 的 PDF 阅读器中翻译文本，并尽量保留原始 PDF 的版式、图片、页眉和栏目结构。它更适合日常阅读辅助，不建议把导出的译文直接用于正式出版。

## 功能

- 在 Zotero PDF 阅读器中提供翻译入口
- 在原 PDF 版式上覆盖显示译文
- 导出尽量保留原始布局的译文 PDF
- 支持逐句翻译和逐段翻译
- 可忽略参考文献等不需要翻译的区域
- 尽量保留图片、Logo、页眉和双栏排版

## 安装

### 前置条件

- Zotero 8 或 Zotero 9
- 已安装并配置 [Translate for Zotero](https://github.com/windingwind/zotero-pdf-translate)

### 安装插件

1. 在仓库的 [Releases](https://github.com/shice951229-oss/easy-translate/releases) 页面下载最新的 `.xpi` 文件。
2. 打开 Zotero。
3. 进入 `工具` -> `插件`。
4. 点击右上角齿轮图标，选择 `Install Plugin From File...`。
5. 选择下载的 `.xpi` 文件并重新启动 Zotero。

## 使用

1. 在 Zotero 中打开包含文本层的 PDF 文献。
2. 点击 PDF 阅读器工具栏中的翻译按钮。
3. 根据需要选择翻译方式和输出方式。
4. 等待翻译完成后，在阅读器中查看译文或导出译文 PDF。

## 当前状态

当前版本：`V1.0`

这是一个个人 demo，主要用于探索 Zotero 内的 PDF 原版式翻译体验。目前已经对普通文本型 PDF、双栏论文、摘要框、页眉和期刊 Logo 等常见版式做过适配。

## 已知限制

- 扫描版 PDF 需要先进行 OCR。
- 复杂表格、公式和特殊字体可能出现排版偏差。
- 极复杂版式仍可能需要针对性适配。
- 翻译质量取决于 Translate for Zotero 中配置的翻译服务。

## 项目结构

```text
.
├── bootstrap.js
├── manifest.json
├── prefs.js
├── content/
│   ├── codex-fulltext-translate.js
│   ├── icon-48.png
│   └── icon-96.png
└── vendor/
    ├── NOTICE.md
    ├── pdf-lib-LICENSE.md
    ├── pdf-lib.min.js
    └── fontkit.umd.min.js
```

## 第三方组件

插件内置以下浏览器端库，用于在 Zotero 中生成译文 PDF：

- [`pdf-lib`](https://github.com/Hopding/pdf-lib) `1.17.1`
- [`@pdf-lib/fontkit`](https://github.com/Hopding/pdf-lib/tree/master/libs/fontkit) `1.1.1`

相关说明和许可文件位于 [`vendor`](./vendor) 目录。

## 作者

Shice

