# 个人主页

这是一个基于 GitHub Pages 的个人主页项目。

## 文件说明

- `index.html` - 主要的 HTML 文件，包含页面结构
- `style.css` - 样式文件，定义页面的美观设计

## 快速开始

1. **修改个人信息**
   - 打开 `index.html`，修改以下内容：
     - 修改 `<title>` 中的页面标题
     - 修改导航栏中的 logo 文字
     - 修改自我介绍部分的文本
     - 修改邮箱、GitHub、LinkedIn 和 Twitter 链接

2. **添加头像**
   - 将你的头像图片放在仓库中（例如命名为 `avatar.jpg`）
   - 修改 `index.html` 中的这一行：
     ```html
     <img src="https://via.placeholder.com/200" alt="头像" class="avatar">
     ```
     改为：
     ```html
     <img src="avatar.jpg" alt="头像" class="avatar">
     ```

3. **自定义项目**
   - 编辑 `.project-card` 部分，添加你自己的项目描述和链接

## GitHub Pages 部署

### 部署步骤

1. **确保仓库名称正确**
   - 仓库名称应该是 `{username}.github.io`
   - 当前仓库名称：`OUYANGZIMO/SuoZhuang.github.io`
   - 请确保仓库名称符合格式要求

2. **配置 GitHub Pages**
   - 进入仓库的 **Settings**（设置）
   - 找到左侧菜单中的 **Pages**（页面）
   - 在 "Source"（源）部分，选择 **Deploy from a branch**（从分支部署）
   - 选择分支为 **main**（或 master），目录为 **/ (root)**
   - 点击 **Save**（保存）

3. **等待部署完成**
   - GitHub 会自动构建并部署你的网站
   - 部署通常需要 1-2 分钟
   - 完成后，你的网站将在以下地址访问：
     - `https://OUYANGZIMO.github.io/` （如果仓库名是 `OUYANGZIMO.github.io`）
     - 或 `https://OUYANGZIMO.github.io/SuoZhuang.github.io/` （如果仓库名是其他名称）

### 验证部署

1. 在仓库的 **Actions** 标签中查看部署状态
2. 当看到绿色的 ✓ 时，表示部署成功
3. 访问上面提到的 URL，应该能看到你的主页

## 自定义样式

编辑 `style.css` 文件可以自定义：
- 颜色方案（修改 `#667eea` 和 `#764ba2` 等颜色值）
- 字体大小和间距
- 响应式布局

## 常见问题

**Q: 页面显示不出来？**
A: 检查仓库名称是否正确，以及 GitHub Pages 是否已启用。

**Q: 如何更新内容？**
A: 直接编辑文件并提交到 main 分支，GitHub Pages 会自动更新。

**Q: 如何添加自定义域名？**
A: 在仓库 Settings → Pages 中，添加你的自定义域名。
