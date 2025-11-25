# 部署指南

本指南将帮助您将足球经理2024对手分析工具部署到网络上，让任何人都可以访问使用。

## 准备工作

确保您已经注册了GitHub账户。如果没有，请先访问 [GitHub](https://github.com/) 进行注册。

## 部署到GitHub Pages

### 方法一：通过GitHub网站上传文件

1. 登录您的GitHub账户
2. 点击右上角的 "+" 号，选择 "New repository"
3. 为仓库命名，例如 `fm2024-analyzer`
4. 选择设为 Public（公共）
5. 不要初始化 README、.gitignore 或 license
6. 点击 "Create repository"
7. 在新创建的仓库页面，点击 "uploading a file" 链接
8. 将您的 `index.html` 和 `README.md` 文件拖拽到上传区域
9. 在提交信息中输入 "Initial commit"
10. 点击 "Commit changes"

### 配置GitHub Pages

1. 在您的仓库页面，点击 "Settings" 选项卡
2. 向下滚动到 "Pages" 部分
3. 在 "Source" 下拉菜单中选择 "main" 分支
4. 点击 "Save"
5. 等待片刻，页面会显示您的网站URL，类似于：`https://<your-username>.github.io/fm2024-analyzer/`

## 部署到其他平台

### Netlify（推荐）

1. 访问 [Netlify](https://www.netlify.com/)
2. 使用您的GitHub账户登录
3. 点击 "New site from Git"
4. 选择您的仓库
5. 保持默认设置，点击 "Deploy site"
6. 等待部署完成，获取网站链接

### Vercel

1. 访问 [Vercel](https://vercel.com/)
2. 使用您的GitHub账户登录
3. 点击 "New Project"
4. 导入您的仓库
5. 保持默认设置，点击 "Deploy"
6. 等待部署完成，获取网站链接

## 本地使用

如果您只想在本地使用，只需：

1. 下载或克隆项目文件
2. 在浏览器中直接打开 `index.html` 文件
3. 即可开始使用所有功能

## 注意事项

- 本项目是纯前端应用，不涉及后端服务
- 所有数据都存储在浏览器本地，不会上传到任何服务器
- 可以完全离线使用
- 部署时只需将所有文件放到支持静态网站托管的服务上即可

## 技术支持

如果在部署过程中遇到任何问题，请查看GitHub Issues或创建新的Issue寻求帮助。