---
name: wechat-article-exporter
description: Use when you need to extract readable content from a direct WeChat public-account article URL, or when you want to use the public wechat-article-exporter deployment as a backend for account lookup and article-list retrieval.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [wechat, mp-weixin, article-export, research, content-extraction]
    related_skills: [arxiv]
---

# WeChat Article Exporter

## Overview

This skill packages a reusable workflow for extracting content from *微信公众号文章* using the public `wechat-article-exporter` deployment.

It is designed to be **portable**:
- no hardcoded local paths
- no assumption that a private cookie or auth-key already exists
- clear distinction between anonymous features and authenticated features

Primary references:
- Project: `https://github.com/wechat-article/wechat-article-exporter`
- Public service: `https://down.mptext.top`
- Docs: `https://docs.mptext.top`

## When to Use

Use this skill when:
- the user gives a direct `mp.weixin.qq.com` article URL
- you want to turn a WeChat article into markdown/text for summarization
- you want to archive article content in a model-friendly format
- you want to explain what the public exporter can and cannot do

Do **not** use this skill when:
- the user needs guaranteed anonymous access to account search or article lists
- the user expects a stable login automation flow without verified credentials
- the task requires private WeChat content

## Capability Boundary

### Works without login
- download a single direct WeChat article URL
- try these formats:
  - `json`
  - `markdown`
  - `text`
  - `html`

### Requires valid auth state
- account search by keyword
- resolve account by article URL
- fetch article list by `fakeid`

Without valid auth, protected endpoints can return errors such as:
- `{"code":-1,"msg":"AuthKey not found"}`
- `{"base_resp":{"ret":-1,"err_msg":"认证信息无效"}}`

## Primary Endpoints

Base URL:

```text
https://down.mptext.top
```

### Download a direct article URL

```text
GET /api/public/v1/download?url=<encoded_article_url>&format=json|markdown|text|html
```

### Validate auth key

```text
GET /api/public/v1/authkey
Header: X-Auth-Key: <auth-key>
```

### Search account by keyword

```text
GET /api/public/v1/account?keyword=<keyword>&begin=0&size=5
Header: X-Auth-Key: <auth-key>
```

### Resolve account from article URL

```text
GET /api/public/v1/accountbyurl?url=<encoded_article_url>
Header: X-Auth-Key: <auth-key>
```

### Fetch article list by fakeid

```text
GET /api/public/v1/article?fakeid=<fakeid>&begin=0&size=5&keyword=
Header/Cookie: authenticated session or auth-key state
```

## Recommended Workflow

### A. User provides a direct article URL

1. Try `format=json`
2. If empty / unusable, retry with `format=markdown`
3. If that fails, retry with `format=text`
4. If needed, keep `html` as a fidelity fallback
5. Clearly label blocked / partial extraction outcomes

### B. User wants account/article-list features

1. Check whether a valid `auth-key` exists
2. Validate it first
3. Only then call account/article endpoints
4. If auth is missing, explicitly explain that the public API is gated

## Example Requests

### Markdown extraction

```bash
curl -L 'https://down.mptext.top/api/public/v1/download?url=<ENCODED_URL>&format=markdown'
```

### JSON extraction

```bash
curl -L 'https://down.mptext.top/api/public/v1/download?url=<ENCODED_URL>&format=json'
```

## Failure Modes

Be explicit about these outcomes:

- `204 No Content`
- empty body
- WeChat anti-bot / environment-verification HTML
- malformed or incomplete parsed result
- auth errors for protected endpoints

A `204` or empty body is **not success**.

## Best-Practice Phrasing

Say:
- “I can try extracting this direct WeChat article URL through the public exporter.”
- “Single-article extraction may work anonymously, but account/article-list APIs require auth.”
- “The endpoint responded, but the upstream article content was empty or blocked.”

Do not say:
- “I can definitely fetch any公众号列表 anonymously.”
- “No-content responses mean success.”
- “The public site guarantees stable account resolution.”

## Common Pitfalls

1. Treating `204 No Content` as a successful parse.
2. Promising anonymous account-list retrieval.
3. Assuming docs-site behavior without live verification.
4. Forgetting to try fallback formats after JSON fails.
5. Hardcoding local filesystem paths into a supposedly portable skill.

## Verification Checklist

- [ ] Exact endpoint used is recorded
- [ ] HTTP status checked
- [ ] Body classified as structured content vs blocked/empty
- [ ] Protected endpoints only used after auth validation
- [ ] Output is stored in a portable, tool-agnostic format when needed
