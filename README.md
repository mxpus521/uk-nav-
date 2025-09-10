# 🇺🇦 WebNav Hub - 乌克兰主题导航网站

一个采用乌克兰国旗配色的现代化网址导航网站，支持乌克兰人民，谴责俄罗斯侵略。

## 🎨 设计特色

### 乌克兰主题配色
- **主色调**: 乌克兰黄色 `#FFD700` (金黄色)
- **次要色**: 乌克兰蓝色 `#005BBB` (深蓝色)
- **纯色设计**: 简洁大方的纯色背景
- **高对比度**: 确保最佳的可读性

### 响应式设计
- 📱 完全适配移动设备
- 💻 桌面端优化体验
- 🎯 四个响应式断点 (1200px, 768px, 480px, 360px)

## 📂 项目结构

```
buddyIDEnav/
├── index.html    # 主HTML文件
├── style.css     # 样式文件
├── script.js     # JavaScript功能
└── README.md     # 项目说明
```

## 🚀 功能特性

### 🔗 网站分类
- **AI搜索** (44个网站) - ChatGPT、Claude、Gemini等AI工具
- **社交媒体** (18个网站) - 社交平台和开发工具
- **实用工具** (72个网站) - 开发工具、域名服务、在线工具
- **科技资讯** (9个网站) - 技术新闻和博客
- **云存储** (7个网站) - 各类云存储服务
- **电子邮箱** (8个网站) - 邮箱服务和临时邮箱

### 🎯 交互功能
- 平滑滚动导航
- 悬停动画效果
- 响应式卡片布局
- Hash路由支持
- 活动状态指示

## 🛠️ 技术栈

- **HTML5** - 语义化结构
- **CSS3** - 现代样式和动画
- **Vanilla JavaScript** - 原生JS实现
- **FontAwesome 6.7.2** - 图标库
- **CSS Grid** - 响应式布局
- **CSS Variables** - 主题管理

## 📱 响应式断点

| 屏幕尺寸 | 断点 | 网格列数 | 字体大小 |
|---------|------|---------|---------|
| 大屏幕 | > 1200px | 8rem最小宽度 | 16px |
| 中等屏幕 | ≤ 1200px | 8rem最小宽度 | 16px |
| 平板 | ≤ 768px | 7rem最小宽度 | 15px |
| 手机 | ≤ 480px | 6rem最小宽度 | 14px |
| 小屏手机 | ≤ 360px | 5.5rem最小宽度 | 13px |

## 🎨 主题配色方案

```css
:root {
  --primary-color: #FFD700;    /* 乌克兰黄 */
  --secondary-color: #005BBB;  /* 乌克兰蓝 */
  --bg-color: #005BBB;         /* 背景蓝色 */
  --card-bg-color: #FFD700;    /* 卡片黄色 */
  --text-color: #005BBB;       /* 文字蓝色 */
  --text-color-light: #ffffff; /* 白色文字 */
}
```

## 🚀 快速开始

### 本地运行
1. 克隆或下载项目文件
2. 直接在浏览器中打开 `index.html`
3. 或使用本地服务器运行

### 部署选项
- **GitHub Pages** - 免费静态网站托管
- **Vercel** - 现代化部署平台
- **Netlify** - 静态网站部署
- **Cloudflare Pages** - 全球CDN加速

## 🔧 自定义配置

### 添加新网站
在 `index.html` 中找到对应分类，添加新的卡片：

```html
<div class="link-card">
  <a href="https://example.com" target="_blank"></a>
  <i class="fa-solid fa-icon-name"></i>
  <h3>网站名称</h3>
</div>
```

### 修改主题颜色
在 `style.css` 中修改 CSS 变量：

```css
:root {
  --primary-color: #your-color;
  --secondary-color: #your-color;
}
```

## 🇺🇦 支持乌克兰

本项目采用乌克兰国旗配色，表达对乌克兰人民的支持和对俄罗斯侵略行为的谴责。

> 🇺🇦 我们坚决支持乌克兰人民，谴责俄罗斯的非法侵略和战争罪行  
> Stand with Ukraine | Слава Україні!

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request 来改进这个项目！

### 贡献指南
1. Fork 本项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📞 联系方式

如有问题或建议，请通过以下方式联系：

- 📧 Email: [your-email@example.com]
- 🐛 Issues: [GitHub Issues](https://github.com/your-username/buddyIDEnav/issues)

## 🙏 致谢

- [FontAwesome](https://fontawesome.com/) - 提供精美图标
- 乌克兰人民 - 为自由和民主而战的勇气
- 所有为和平努力的人们

---

**🇺🇦 Slava Ukraini! 🇺🇦**