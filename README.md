# Hermes WeChat Skill Hub

一个可迁移的 Hermes skill 仓库模板，专门发布“微信公众号文章导出/解析”能力，并附带一个静态网页用于展示、安装和版本发布。

## 目标

这个仓库解决两件事：

1. **把能力做成可迁移 skill**
   - 其他 Hermes 用户可以直接安装/复制
   - skill 不绑定你的个人环境
   - 文档清楚说明匿名能力与鉴权能力边界

2. **提供一个发布网页**
   - 用于展示 skill 列表
   - 给出安装方式、版本说明、能力边界
   - 可直接托管到 GitHub Pages / Vercel / Netlify

## 仓库结构

```text
hermes-wechat-skill-hub/
  README.md
  skills/
    research/
      wechat-article-exporter/
        SKILL.md
        references/
          public-deployment-probing.md
  website/
    index.html
    styles.css
    skills.json
```

## 给其他 Hermes 的安装方式

### 方式 1：直接安装 SKILL.md URL

如果你的网页或 GitHub Raw 地址可访问：

```bash
hermes skills install https://raw.githubusercontent.com/<you>/<repo>/<branch>/skills/research/wechat-article-exporter/SKILL.md
```

### 方式 2：添加整个 skill 仓库

```bash
hermes skills tap add https://github.com/<you>/<repo>
```

> 具体是否把 repo 作为 tap 使用，取决于目标 Hermes 版本对 tap 结构的兼容性。最稳妥的是先支持 **直接安装 SKILL.md URL**。

## 发布网页建议

优先做成 **纯静态网页**：

- `website/index.html`：展示所有 skill
- `website/skills.json`：技能目录与元数据
- `website/styles.css`：样式

优点：
- 没有后端依赖
- GitHub Pages 可直接发布
- 其他人 fork 后即可复用

## skill 设计原则

### 要做成“可迁移”必须满足

- 不依赖你本地绝对路径
- 不假设私有 cookie / auth-key 已存在
- 明确标注：
  - 匿名可做什么
  - 鉴权后可做什么
  - 常见失败模式
- 安装后即使没 auth，也应至少能处理 **单篇文章 URL 提取**

### 公众号导出能力边界

基于当前验证，公开可复用能力应定义为：

- 可尝试下载单篇 `mp.weixin.qq.com` 文章
- 优先格式：`json -> markdown -> text`
- 可用于总结、归档、再加工
- 公众号搜索 / fakeid / 文章列表依赖 `auth-key`

## 建议的发布模式

### Phase 1：先发 skill 仓库

最小可用集合：
- `SKILL.md`
- 一个 `references/` 文档
- `README.md`
- `website/` 静态页

### Phase 2：再扩展成 hub

之后可以加入：
- 更多公众号相关 skill
- 订阅/归档脚本
- MCP 封装
- 一键安装索引页

## 下一步

你可以让我继续直接帮你：

1. 生成完整仓库文件
2. 补齐网页
3. 写发布说明
4. 如果你给我 GitHub 仓库路径，我可以继续按该目录落地文件
