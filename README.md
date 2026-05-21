# Hermes WeChat Skill Hub

一个可直接发布到 GitHub 的 Hermes skill 仓库，包含：

- 可迁移的 `wechat-article-exporter` skill
- 一个静态发布站
- 适合 GitHub Pages 的目录结构

## 快速安装

### 安装单个 skill

```bash
hermes skills install https://raw.githubusercontent.com/YOUR_GITHUB_USERNAME/hermes-wechat-skill-hub/main/skills/research/wechat-article-exporter/SKILL.md
```

### 发布静态网页

把 `website/` 发布到 GitHub Pages、Vercel 或 Netlify。

## 仓库结构

```text
hermes-wechat-skill-hub/
  README.md
  .gitignore
  skills/
    research/
      wechat-article-exporter/
        SKILL.md
  website/
    index.html
    styles.css
    skills.json
```

## skill 说明

### wechat-article-exporter

用途：
- 提取单篇微信公众号文章
- 输出 `json / markdown / text / html`
- 说明哪些接口匿名可用，哪些需要 auth-key

能力边界：
- 匿名：单篇文章导出
- 鉴权：公众号搜索、账号解析、文章列表

## 发布步骤

### 1. 创建 GitHub 仓库
仓库名建议：

```text
hermes-wechat-skill-hub
```

### 2. 推送本地仓库

```bash
cd /opt/data/hermes-wechat-skill-hub
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/hermes-wechat-skill-hub.git
git push -u origin main
```

### 3. 开启 GitHub Pages

推荐：
- Source: Deploy from a branch
- Branch: `main`
- Folder: `/website`

如果 GitHub Pages 不能直接选 `/website`，可改用：
- GitHub Actions 发布
- 或 Vercel / Netlify

## 下一步可扩展

你后续可以继续往这个仓库里加：

- `wechat-article-archiver`
- `wechat-research-digest`
- `wechat-account-monitor`
- `wechat-to-markdown-pipeline`

## 当前状态

本地原型已完成并已 git 初始化。

路径：

```text
/opt/data/hermes-wechat-skill-hub
```
