# WhenTogether 📅

> 一个轻量的小组时间安排工具：组长创建房间，组员实时填写空闲时段，自动找出大家都有空的时间。

## ✨ 特性

- 🚀 **零安装**：浏览器打开即用，无需注册账号
- ⚡ **实时同步**：所有人改动秒级可见
- 🎨 **直观热力图**：颜色越深 = 越多人有空，金色边框表示全员
- 🔗 **房间码邀请**：6 位字符，复制链接发给组员即可
- 📱 **移动端友好**：支持触屏拖拽
- 🌏 **中文友好**：完整中文界面 + 中文输入法支持
- ⏸️ **同步开关**：可暂停同步，避免被打断

## 🌐 在线使用

直接打开 → **https://whentogether.netlify.app**

## 📸 截图

> 把截图放进 `docs/screenshots/` 后取消下面注释

<!-- ![落地页](docs/screenshots/landing.png) -->
<!-- ![房间页](docs/screenshots/room.png) -->

## 🛠️ 自部署

如果你想用自己的 Firebase 后端（推荐重度使用者）：

### 1. 创建 Firebase 项目
1. 访问 [Firebase 控制台](https://console.firebase.google.com)
2. 新建项目（随便起名）
3. 左侧菜单 **Build → Realtime Database** → 创建数据库（位置选离用户近的，亚洲推荐 `asia-southeast1` 新加坡）→ 选"测试模式"启动

### 2. 配置数据库规则
1. Realtime Database 上方切到 **规则** 标签
2. 把本仓库 [`firebase-rules.json`](firebase-rules.json) 内容粘贴进去 → 发布

### 3. 获取配置
1. 项目设置（齿轮图标）→ 项目设置
2. 滚到 "您的应用" → 点 `</>` 添加 Web 应用 → 注册
3. 复制 `firebaseConfig` 对象

### 4. 修改代码
打开 `index.html`，搜 `EMBEDDED_FIREBASE_CONFIG`，把你的配置粘贴进去：

```js
const EMBEDDED_FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "...",
  databaseURL: "...",
  projectId: "...",
  // ...
};
```

### 5. 部署
任选一个静态托管平台，把 `index.html` 上传：
- **[Netlify Drop](https://app.netlify.com/drop)**：直接拖文件，免注册
- **Vercel**：[vercel.com](https://vercel.com)
- **GitHub Pages**：把仓库 Settings → Pages → 选 main 分支
- **Cloudflare Pages**：免费且全球快速

## ⚠️ 注意事项

- 默认部署使用项目维护者的 Firebase 后端，**所有用户共享数据库**
- 房间数据公开（任何知道房间码的人都能查看/修改），**请勿放置敏感信息**
- 房间码为 6 位随机字符，被猜中概率极低
- 项目维护者可能定期清理过期数据

## 🧰 技术栈

- 单文件 HTML，原生 JS，无构建步骤
- [Firebase Realtime Database](https://firebase.google.com/docs/database) 实时同步

## 📄 License

MIT © Terry ZHANG

如果这个工具帮到你，欢迎 ⭐ Star 支持！
