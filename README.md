# Privy Auth 集成

## 项目概述

Privy 登录集成相关的技术调研和配置文档。

## 文档索引

### 技术调研 (tech/)

| 文档 | 说明 | 状态 |
|------|------|------|
| [Apple Sign-in 配置](tech/apple-sign-in-setup.md) | Apple Developer Program 申请 + Sign in with Apple 配置流程 | ✅ 完成 |
| [Google OAuth 配置](tech/google-oauth-setup.md) | Google Cloud Console OAuth 2.0 配置流程 | ✅ 完成 |

### 待补充

- [ ] Twitter/X OAuth 配置
- [ ] Discord OAuth 配置

## 配置难度对比

| 登录方式 | 费用 | 配置复杂度 | 审核时间 |
|----------|------|------------|----------|
| Google | 免费 | ⭐ 简单 | 即时 |
| Apple | $99/年 | ⭐⭐⭐ 较复杂 | 1-3 天 |
| Twitter | 免费 | ⭐⭐ 中等 | 待确认 |
| Discord | 免费 | ⭐ 简单 | 待确认 |

## Privy 回调地址

所有 OAuth 提供商统一使用：
```
https://auth.privy.io/api/v1/oauth/callback
```

## 相关链接

- [Privy 官方文档](https://docs.privy.io/)
- [Privy OAuth 配置说明](https://docs.privy.io/basics/get-started/dashboard/configure-login-methods)
