---
name: echotik-wechat-login
description: 使用 agent-browser 自动化浏览器操作，并通过飞书发送微信登录二维码。工作流程：(1) 打开网页并等待加载 (2) 查找微信登录按钮并点击 (3) 截图获取二维码 (4) 调用飞书 API 上传图片并发送给用户。当需要自动化网页操作、扫码登录、或截取网页内容时触发。
---

# Echotik WeChat Login - 飞书微信登录助手

## 工作流程

### 1. 打开目标页面
```bash
agent-browser open "<url>" && agent-browser wait --load networkidle && agent-browser screenshot --annotate
```

### 2. 查找并点击微信登录按钮
根据快照中的元素 refs，找到"微信登录"按钮并点击：
```bash
agent-browser click @e10  # 微信登录按钮 ref
agent-browser wait 3000
agent-browser screenshot --full
```

### 3. 发送到飞书

获取 tenant_access_token：
```bash
curl -s -X POST "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal" \
  -H "Content-Type: application/json" \
  -d '{"app_id": "<APP_ID>", "app_secret": "<APP_SECRET>"}'
```

上传图片：
```bash
curl -s -X POST "https://open.feishu.cn/open-apis/im/v1/images" \
  -H "Authorization: Bearer <token>" \
  -F "image_type=message" \
  -F "image=@<screenshot_path>"
```

发送图片消息：
```bash
curl -s -X POST "https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=open_id" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "receive_id": "<user_open_id>",
    "msg_type": "image",
    "content": "{\"image_key\": \"<image_key>\"}"
  }'
```

## 飞书配置

| 配置项 | 说明 |
|--------|------|
| APP_ID | 飞书应用 ID |
| APP_SECRET | 飞书应用密钥 |
| 基础URL | https://open.feishu.cn/open-apis |
| 用户open_id | 需要获取用户的 open_id |

## 常用 refs 参考

- `@e10` = 微信登录按钮（根据页面不同可能有变）
- 每次快照后 refs 会更新，需要重新检查

## 提示

- 扫码完成后用 `agent-browser open "<callback_url>"` 验证登录状态
- 截图保存在 `~/.agent-browser/tmp/screenshots/`
- 微信二维码中间有微信 logo，确认截图中包含完整二维码