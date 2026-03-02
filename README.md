# 伯娱知音歌词处理器

一个高效、易用的歌词格式处理工具，专为音乐制作人和歌词编辑人员设计。

## 🎯 项目简介

伯娱知音歌词处理器是一款专业的歌词格式处理工具，可以帮助用户快速删除歌词中的标记（如[Intro]、[Verse]等），并在歌词开头添加作词、作曲信息。支持单首歌词处理和批量文件处理，大大提高工作效率。

## ✨ 功能特点

- **智能标记删除**：自动识别并删除[Intro]、[Verse]、[Chorus]、[Interlude]等歌词标记
- **自动格式添加**：在歌词开头自动添加"作词："和"作曲："信息
- **单首歌词处理**：支持直接复制粘贴歌词进行处理
- **批量文件处理**：支持上传多个TXT文件批量处理
- **拖放上传**：支持拖放文件到上传区域
- **一键复制**：处理完成后可一键复制结果
- **下载功能**：支持下载处理后的歌词文件
- **响应式设计**：适配各种屏幕尺寸，在电脑和手机上均可使用

## 🚀 快速开始

### 方法一：直接使用网页版

1. 访问部署好的网页版应用
2. 在左侧文本框中粘贴需要处理的歌词
3. 点击"处理歌词"按钮
4. 在右侧查看处理结果
5. 点击"复制结果"或"下载歌词"按钮保存结果

### 方法二：本地运行

1. 克隆项目到本地
   ```bash
   git clone https://github.com/jgcjgghff-spec/lyrics-boyu.git
   ```

2. 打开项目文件夹
   ```bash
   cd lyrics-boyu
   ```

3. 直接在浏览器中打开 `index.html` 文件

## 📁 项目结构

```
lyrics-processor/
├── index.html          # 主页面文件
├── README.md           # 项目说明文档
├── package.json        # 项目配置文件（Electron版本）
├── main.js             # Electron主进程文件
├── preload.js          # Electron预加载脚本
└── .github/            # GitHub Actions配置
    └── workflows/
        └── deploy.yml  # 自动部署配置
```

## 🛠️ 技术栈

- **前端框架**：HTML5 + CSS3 + JavaScript
- **UI框架**：Tailwind CSS v3
- **图标库**：Font Awesome 4.7.0
- **桌面应用**：Electron（可选）
- **部署**：GitHub Pages

## 📝 使用示例

### 输入歌词：
```
[Intro]
[Verse]
他明白你在深夜亮着灯
他明白你的眼神多诚恳
他明白你一次次的转身
都只为等他一个转身

[Chorus]
好不容易心动一回
他却让你输得那么深
你用尽力气去爱的人
偏偏对你不闻不问
```

### 处理后歌词：
```
作词：
作曲：
他明白你在深夜亮着灯
他明白你的眼神多诚恳
他明白你一次次的转身
都只为等他一个转身

好不容易心动一回
他却让你输得那么深
你用尽力气去爱的人
偏偏对你不闻不问
```

## 🔧 开发说明

### 开发环境设置

1. 确保已安装 Node.js
2. 安装依赖
   ```bash
   npm install
   ```
3. 运行开发服务器
   ```bash
   npm start
   ```

### 构建桌面应用

```bash
npm run build:win  # Windows版本
```

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本项目
2. 创建您的特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交您的更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 打开一个 Pull Request

## 📄 许可证

本项目采用 ISC 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 📞 联系方式

如有问题或建议，请通过以下方式联系：

- 项目链接：[https://github.com/jgcjgghff-spec/lyrics-boyu](https://github.com/jgcjgghff-spec/lyrics-boyu)
- 部署地址：[https://jgcjgghff-spec.github.io/lyrics-boyu/](https://jgcjgghff-spec.github.io/lyrics-boyu/)

---

**伯娱知音歌词处理器** - 让歌词处理更简单！🎵
