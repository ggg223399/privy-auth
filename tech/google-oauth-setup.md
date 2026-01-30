# Google OAuth with Privy 配置指南

> 最后更新：2025-01-30

## 目录

1. [概述](#1-概述)
2. [前置条件](#2-前置条件)
3. [Google Cloud Console 配置](#3-google-cloud-console-配置)
4. [Privy Dashboard 配置](#4-privy-dashboard-配置)
5. [注意事项](#5-注意事项)
6. [参考链接](#6-参考链接)

---

## 1. 概述

### 1.1 所需凭证

| 凭证 | 说明 |
|------|------|
| Client ID | OAuth 客户端标识符 |
| Client Secret | OAuth 客户端密钥 |

### 1.2 配置难度

相比 Apple 登录，Google OAuth 配置更简单：
- 无需付费开发者账号
- 配置步骤更少
- 即时生效

---

## 2. 前置条件

| 条件 | 说明 |
|------|------|
| Google 账号 | 用于访问 Google Cloud Console |
| 项目域名 | 需要验证的授权域名（生产环境） |

---

## 3. Google Cloud Console 配置

### 3.1 创建或选择项目

1. 访问 [Google Cloud Console](https://console.cloud.google.com/)
2. 点击顶部项目下拉菜单
3. 选择现有项目，或点击 **New Project** 创建新项目
4. 输入项目名称 → Create

### 3.2 配置 OAuth 同意屏幕

**路径**：Menu → APIs & Services → OAuth consent screen

1. **选择用户类型**
   - **Internal**：仅限组织内部用户（需 Google Workspace）
   - **External**：任何 Google 账号都可登录（选这个）
   
2. **点击 Create**

3. **填写应用信息**

   | 字段 | 说明 | 示例 |
   |------|------|------|
   | App name | 用户看到的应用名称 | My DApp |
   | User support email | 用户支持邮箱 | support@myapp.com |
   | App logo | 应用图标（可选） | - |
   | App domain | 应用主页（可选） | https://myapp.com |
   | Authorized domains | 授权域名 | myapp.com |
   | Developer contact | 开发者联系邮箱 | dev@myapp.com |

4. **点击 Save and Continue**

5. **Scopes 页面**
   - 默认即可，点击 Save and Continue

6. **Test users 页面**（External 类型）
   - 开发阶段可添加测试用户邮箱
   - 点击 Save and Continue

7. **Summary 页面**
   - 确认信息无误 → Back to Dashboard

### 3.3 创建 OAuth Client ID

**路径**：Menu → APIs & Services → Credentials

1. 点击 **Create Credentials** → **OAuth client ID**

2. **选择 Application type**
   - 选择 **Web application**（Privy 要求）

3. **填写配置**

   | 字段 | 值 |
   |------|-----|
   | Name | 自定义名称（如 `Privy Web Login`） |
   | Authorized JavaScript origins | 你的网站域名（如 `https://myapp.com`） |
   | Authorized redirect URIs | `https://auth.privy.io/api/v1/oauth/callback` |

   **本地开发时**，还需添加：
   ```
   Authorized JavaScript origins:
   - http://localhost
   - http://localhost:3000
   ```

4. **点击 Create**

5. **保存凭证**
   - 弹窗会显示 **Client ID** 和 **Client Secret**
   - **立即复制保存**（2025 年 6 月后，Secret 只能在创建时查看一次）
   - 或点击 **Download JSON** 下载凭证文件

### 3.4 凭证示例

```
Client ID:     123456789-abcdefghijk.apps.googleusercontent.com
Client Secret: GOCSPX-xxxxxxxxxxxxxxxxxx
```

---

## 4. Privy Dashboard 配置

### 4.1 进入配置页面

1. 登录 [Privy Dashboard](https://dashboard.privy.io/)
2. 选择你的 App
3. 进入 **Login Methods** → **Social** 标签
4. 找到 **Google** → Configure

### 4.2 填写凭证

| Privy 字段 | 值 |
|------------|-----|
| Client ID | Google Cloud Console 生成的 Client ID |
| Client Secret | Google Cloud Console 生成的 Client Secret |

### 4.3 保存

点击 Save，配置立即生效。

---

## 5. 注意事项

### 5.1 应用类型必须是 Web Application

Privy 文档明确要求：
> make sure to specify `Web App` for your app type

不要选择 Android、iOS 或 Desktop 类型。

### 5.2 In-App Browser 限制

Google 官方限制：
> Google OAuth login may not work in in-app browsers (IABs)

如用户从 Twitter、Instagram 等 App 内置浏览器访问，Google 登录可能失败。

**解决方案**：
- 提示用户用系统浏览器打开
- 提供其他登录方式作为备选

### 5.3 2025 年安全更新

**重要变更**（2025 年 6 月起）：
- Client Secret **只能在创建时查看一次**，之后会被哈希处理
- 闲置 6 个月的 OAuth Client 会被**自动删除**

**建议**：
- 创建后立即下载 JSON 凭证文件
- 使用 Secret Manager 安全存储
- 定期使用 Client，避免被清理

### 5.4 环境隔离

**安全最佳实践**：为不同环境创建独立的 OAuth Client

| 环境 | Client 名称示例 |
|------|----------------|
| Development | `Privy Dev Login` |
| Staging | `Privy Staging Login` |
| Production | `Privy Prod Login` |

### 5.5 密钥泄露处理

如果怀疑 Client Secret 泄露：
1. 进入 Credentials 页面
2. 找到对应的 OAuth Client
3. 点击 **Reset Secret**
4. 更新 Privy Dashboard 中的 Secret

---

## 6. 参考链接

| 资源 | 链接 |
|------|------|
| Google Cloud Console | https://console.cloud.google.com/ |
| Get Google API Client ID | https://developers.google.com/identity/oauth2/web/guides/get-google-api-clientid |
| Google OAuth 2.0 概述 | https://developers.google.com/identity/protocols/oauth2 |
| Privy OAuth 配置文档 | https://docs.privy.io/basics/get-started/dashboard/configure-login-methods |

---

## 更新记录

| 日期 | 内容 |
|------|------|
| 2025-01-30 | 初始版本 |
