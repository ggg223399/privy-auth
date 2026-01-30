# Apple Sign-in with Privy 配置指南

> 最后更新：2025-01-30

## 目录

1. [概述](#1-概述)
2. [前置条件](#2-前置条件)
3. [Apple Developer Program 申请](#3-apple-developer-program-申请)
   - [3.2 个人账号 vs 公司账号](#32-个人账号-vs-公司账号)
   - [3.3 什么是 DUNS 编码](#33-什么是-duns-编码)
4. [Sign in with Apple 凭证创建](#4-sign-in-with-apple-凭证创建)
5. [Privy Dashboard 配置](#5-privy-dashboard-配置)
6. [注意事项](#6-注意事项)
7. [参考链接](#7-参考链接)

---

## 1. 概述

要在 Privy 中启用 Apple 登录，需要：
1. 加入 Apple Developer Program（$99/年）
2. 在 Apple Developer Portal 创建相关凭证
3. 在 Privy Dashboard 配置这些凭证

## 2. 前置条件

| 条件 | 说明 |
|------|------|
| Apple ID | 用**邮箱**注册（非手机号），已开启双重认证 |
| iPhone | 需要下载 Apple Developer App 完成身份验证 |
| 费用 | $99/年（约 ¥688） |

## 3. Apple Developer Program 申请

### 3.1 申请步骤

1. **下载 Apple Developer App**
   - 在 iPhone App Store 搜索 "Apple Developer"
   - 用 Apple ID 登录

2. **开始注册**
   - 打开 App → Account → Enroll
   - 选择账号类型：个人 或 组织

3. **身份验证**
   - 填写真实姓名、身份证号
   - 完成人脸识别验证
   - 用英文填写地址信息

4. **支付年费**
   - 支持支付宝 / 微信 / 信用卡
   - 金额：¥688/年

### 3.2 个人账号 vs 公司账号

| 对比项 | 个人账号 | 公司账号 |
|--------|----------|----------|
| 年费 | $99 | $99 |
| 审核时间 | 1-3 天 | 2-4 周（含 DUNS 申请） |
| 需要 DUNS | ❌ 不需要 | ✅ 需要 |
| App Store 显示 | 个人名字 | 公司名称 |
| 多人协作 | ❌ | ✅ 可添加团队成员 |
| 账号转让 | 不能 | 可以 |

**如何选择**：
- **只做 Web 登录（如 Privy）**：个人账号足够，用户看不到开发者名称
- **要上架 iOS App + 介意显示个人名**：选公司账号
- **海外公司**：建议公司账号，DUNS 申请较简单

### 3.3 什么是 DUNS 编码

**DUNS**（Data Universal Numbering System）是由邓白氏公司（Dun & Bradstreet）分配的 **9 位数字**企业标识符。

简单理解：**企业的"全球身份证号"**

Apple、Google 等平台用它来验证公司真实存在。

#### 3.3.1 申请方式

| 方式 | 费用 | 时间 | 说明 |
|------|------|------|------|
| Apple 官方渠道 | 免费 | 1-2 周 | **推荐**，Apple 认可度最高 |
| 邓白氏官网 | 免费 | 最长 30 天 | 备选 |
| 加急服务 | 付费 | 1-2 天 | 急用时选择 |

#### 3.3.2 申请步骤

1. **先查询是否已有 DUNS**
   - 入口：https://developer.apple.com/enroll/duns-lookup/
   - 海外公司（尤其美国、新加坡、香港）可能已被自动分配

2. **如果没有，在线申请**
   - 通过上述 Apple 入口提交申请
   - 填写公司英文名称、注册地址、联系人信息
   - 等待 1-2 周收到邮件

#### 3.3.3 申请所需信息

| 信息 | 说明 |
|------|------|
| 公司英文全称 | 必须与注册文件完全一致 |
| 注册地址 | 英文地址 |
| 公司电话 | 能接通（可能会打来验证） |
| 法人/授权人 | 姓名、邮箱、电话 |
| 注册文件 | 如 Certificate of Incorporation（可能需要） |

#### 3.3.4 注意事项

- DUNS 编码**终身有效**，公司信息变更后编码不变
- 避免使用"华夏邓白氏"渠道，Apple 可能不认可
- 申请期间注意查收邮件和电话

### 3.5 其他注意事项

- 全程用同一台设备操作，换设备需人工解锁（耗时 3 天+）
- 1 个 Apple ID 只能选择 1 种实体类型
- 手机号注册的 Apple ID 可能导致审核失败

---

## 4. Sign in with Apple 凭证创建

登录 [Apple Developer Portal](https://developer.apple.com/account/) 后，需要创建以下凭证：

### 4.1 凭证清单

| 凭证 | 用途 | 在 Privy 中的字段名 |
|------|------|---------------------|
| Team ID | Apple 开发者账户标识 | Team ID |
| Service ID | OAuth Client ID | Service ID |
| Key ID | 签名密钥标识 | Key ID |
| Private Key (.p8) | 签名私钥 | Private Key |

### 4.2 创建 App ID

**路径**：Certificates, Identifiers & Profiles → Identifiers → "+"

1. 选择 **App IDs** → Continue
2. 选择类型：App
3. 填写 Description（如 `My App`）
4. 填写 Bundle ID（如 `com.mycompany.myapp`）
5. 在 Capabilities 中勾选 **Sign in with Apple**
6. 点击 Continue → Register

### 4.3 创建 Service ID

**路径**：Identifiers → "+" → Services IDs

1. 填写 Description（如 `My App Web Login`）
2. 填写 Identifier（如 `com.mycompany.myapp.web`）
   - 这个就是 **Client ID / Service ID**
3. 点击 Continue → Register

### 4.4 配置 Web Authentication

**路径**：Identifiers → 点击刚创建的 Service ID

1. 勾选 **Sign in with Apple**
2. 点击 **Configure**
3. 选择 Primary App ID（上一步创建的 App ID）
4. 添加 Domains and Subdomains：
   - 你的网站域名（如 `myapp.com`）
5. 添加 Return URLs：
   ```
   https://auth.privy.io/api/v1/oauth/callback
   ```
6. 点击 Done → Continue → Save

### 4.5 创建 Private Key

**路径**：Keys → "+"

1. 填写 Key Name（如 `Sign in with Apple Key`）
2. 勾选 **Sign in with Apple**
3. 点击 **Configure** → 选择关联的 Primary App ID
4. 点击 Continue → Register
5. **立即下载 .p8 文件**（只能下载一次！）
6. 记录页面上显示的 **Key ID**（10 位字符）

### 4.6 获取 Team ID

**路径**：Account → Membership Details

- Team ID 显示在页面上（10 位字符，如 `ABC123XYZ0`）

---

## 5. Privy Dashboard 配置

### 5.1 进入配置页面

1. 登录 [Privy Dashboard](https://dashboard.privy.io/)
2. 选择你的 App
3. 进入 Login Methods → Apple

### 5.2 填写凭证

| Privy 字段 | 值来源 |
|------------|--------|
| Team ID | Membership Details 页面 |
| Service ID | 创建的 Services ID 的 Identifier |
| Key ID | 创建 Key 时显示的 10 位 ID |
| Private Key | .p8 文件的完整内容（含 `-----BEGIN/END PRIVATE KEY-----`） |

### 5.3 Private Key 格式示例

```
-----BEGIN PRIVATE KEY-----
MIGTAgEAMBMGByqGSM49AgEGCCqGSM49AwEHBHkwdwIBAQQg...
...完整内容...
-----END PRIVATE KEY-----
```

---

## 6. 注意事项

### 6.1 iOS App 特殊处理

如果你的产品包含 iOS App：
- 使用 **Bundle ID**（App ID）作为 Client ID，而非 Service ID
- 但仍需创建关联的 Service ID 用于 Web 端

### 6.2 密钥安全

- .p8 文件**只能下载一次**，务必安全备份
- 如果密钥泄露：
  1. 创建新 Key 并关联同一 App ID
  2. 更新 Privy 配置
  3. 吊销旧 Key

### 6.3 用户迁移限制

> 如果应用已有使用 Privy 默认凭证登录的用户，暂不支持迁移这些用户到自定义凭证。

建议：先在测试环境验证配置，再应用到生产环境。

### 6.4 配置生效时间

在 Privy Dashboard 保存配置后，**立即对所有用户生效**。

---

## 7. 参考链接

| 资源 | 链接 |
|------|------|
| Apple Developer Program 注册 | https://developer.apple.com/programs/enroll/ |
| DUNS 编码查询/申请 | https://developer.apple.com/enroll/duns-lookup/ |
| Configure Sign in with Apple for the web | https://developer.apple.com/help/account/capabilities/configure-sign-in-with-apple-for-the-web |
| Create a Sign in with Apple private key | https://developer.apple.com/help/account/capabilities/create-a-sign-in-with-apple-private-key/ |
| Privy OAuth 配置文档 | https://docs.privy.io/basics/get-started/dashboard/configure-login-methods |

---

## 更新记录

| 日期 | 内容 |
|------|------|
| 2025-01-30 | 初始版本 |
| 2025-01-30 | 补充 DUNS 编码说明、个人 vs 公司账号对比 |
