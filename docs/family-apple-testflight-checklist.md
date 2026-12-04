# 使用家人个人开发者账户发布 TestFlight

所有 `<...>` 都填写家人账户实际生成的值。不要使用仓库中的旧 Team ID、Bundle ID、Profile ID 或 TestFlight Group ID。

## 需要准备的账号和设备

- 家人：已付费且状态正常的 Apple Developer Program 个人账户
- 你：自己的 Apple ID，已开启双重认证
- 你的 Mac：已安装 Xcode
- 家人不需要安装 Xcode，只需要使用浏览器

## 1. 你在自己的 Mac 生成 CSR

1. 打开“钥匙串访问”。
2. 选择“钥匙串访问 → 证书助理 → 从证书颁发机构请求证书”。
3. 用户电子邮件地址填写你的邮箱。
4. 常用名称填写 `mimitag Distribution`。
5. CA 电子邮件地址留空。
6. 选择“存储到磁盘”。
7. 保存为 `mimitag.certSigningRequest`。
8. 把这个文件交给家人。

## 2. 家人确认开发者账户

1. 家人登录 https://developer.apple.com/account/ 。
2. 确认会员状态为 Active。
3. 接受所有待处理协议。
4. 打开 Membership Details。
5. 复制 Team ID，记为 `<FAMILY_TEAM_ID>`。

## 3. 家人邀请你进入 App Store Connect

1. 家人登录 https://appstoreconnect.apple.com/ 。
2. 打开 Users and Access。
3. 打开 People。
4. 点击左上角 `+`。
5. 填写你的姓名和 Apple ID 邮箱。
6. Role 选择 Admin。
7. 保留生成 API Key 的权限。
8. 点击 Invite。
9. 你通过邮件接受邀请。
10. 你使用自己的 Apple ID 登录 App Store Connect，确认可以看到 Apps 页面。

## 4. 家人注册全新的 Bundle ID

1. 家人打开 https://developer.apple.com/account/resources/identifiers/list 。
2. 点击 `+`。
3. 选择 App IDs。
4. 选择 App。
5. Description 填写 `mimitag`。
6. 选择 Explicit Bundle ID。
7. 填写一个由你们自己决定、尚未被注册的 Bundle ID，记为 `<NEW_BUNDLE_ID>`。
8. 不要使用仓库中已有的旧 Bundle ID。
9. 点击 Continue。
10. 点击 Register。

Bundle ID 格式为反向域名，例如 `com.你们自己的唯一名称.mimitag`。示例只表示格式，不要原样照抄。

## 5. 家人创建 Apple Distribution 证书

1. 家人打开 https://developer.apple.com/account/resources/certificates/list 。
2. 不要撤销已有证书。
3. 点击 `+`。
4. 选择 Apple Distribution。
5. 点击 Continue。
6. 上传你生成的 `mimitag.certSigningRequest`。
7. 点击 Continue。
8. 下载生成的 `distribution.cer`。
9. 家人把 `distribution.cer` 交给你。

## 6. 你安装证书并导出 P12

1. 在你的 Mac 双击 `distribution.cer`。
2. 打开“钥匙串访问”。
3. 进入“登录 → 我的证书”。
4. 找到 `Apple Distribution: 家人姓名 (<FAMILY_TEAM_ID>)`。
5. 展开证书，确认下面存在“私钥”。
6. 如果没有私钥，停止操作，重新检查 CSR 是否由这台 Mac 生成。
7. 右键证书，选择“导出”。
8. 保存为 `mimitag-distribution.p12`。
9. 设置一个强密码并保存。

## 7. 家人创建 Provisioning Profile

1. 家人打开 https://developer.apple.com/account/resources/profiles/list 。
2. 点击 `+`。
3. 在 Distribution 下选择 App Store Connect。
4. App ID 选择 `<NEW_BUNDLE_ID>`。
5. Certificate 选择刚创建的 Apple Distribution 证书。
6. Profile Name 填写 `mimitag App Store`。
7. 点击 Generate。
8. 点击 Download。
9. 得到 `mimitag_App_Store.mobileprovision`。
10. 家人把该文件交给你。
11. 记录 Profile 详情页 URL 中的 ID，记为 `<PROFILE_ID>`。

## 8. 创建 App Store Connect App

1. 你或家人登录 App Store Connect。
2. 打开 Apps。
3. 点击 `+`。
4. 选择 New App。
5. Platforms 选择 iOS。
6. Name 填写 `mimitag`。
7. Primary Language 选择 Simplified Chinese。
8. Bundle ID 选择 `<NEW_BUNDLE_ID>`。
9. SKU 填写 `mimitag-ios-001`。
10. User Access 选择 Full Access。
11. 点击 Create。

## 9. 创建 Team API Key

1. 家人进入 App Store Connect → Users and Access → Integrations → App Store Connect API。
2. 如果看到 Request Access，由家人完成申请。
3. 打开 Team Keys。
4. 点击 `+`。
5. Name 填写 `mimitag TestFlight Publisher`。
6. Access 选择 Admin。
7. 点击 Generate。
8. 记录 Key ID，记为 `<API_KEY_ID>`。
9. 记录 Issuer ID，记为 `<API_ISSUER_ID>`。
10. 下载 `AuthKey_<API_KEY_ID>.p8`。
11. P8 文件只能下载一次，必须保存好。

## 10. 创建 TestFlight 内部测试组

1. 打开 App Store Connect → Apps → mimitag → TestFlight。
2. 点击 Internal Testing 旁边的 `+`。
3. Group Name 填写 `mimitag Internal`。
4. 开启 Enable Automatic Distribution。
5. 点击 Create。
6. 打开新建的测试组。
7. 复制浏览器地址中 `groups/` 后面的 UUID，记为 `<TESTFLIGHT_GROUP_ID>`。
8. 点击 Invite Testers。
9. 选择你的 App Store Connect 用户。
10. 点击 Add。

## 11. 把发布文件放到你的 Mac

在终端运行：

```bash
mkdir -p ~/.config/ios-testflight/mimi/assets
chmod 700 ~/.config/ios-testflight/mimi
chmod 700 ~/.config/ios-testflight/mimi/assets
```

把以下文件放入该目录：

```text
~/.config/ios-testflight/mimi/assets/AuthKey_<API_KEY_ID>.p8
~/.config/ios-testflight/mimi/assets/mimitag-distribution.p12
~/.config/ios-testflight/mimi/assets/mimitag_App_Store.mobileprovision
```

设置权限：

```bash
chmod 600 ~/.config/ios-testflight/mimi/assets/*
```

创建 P12 密码文件：

```bash
nano ~/.config/ios-testflight/mimi/p12-password.txt
```

文件中只填写 P12 密码。

创建临时钥匙串密码：

```bash
openssl rand -base64 32 > ~/.config/ios-testflight/mimi/temp-keychain-password.txt
chmod 600 ~/.config/ios-testflight/mimi/*.txt
```

## 12. 修改项目发布配置

打开 `config/release/ios-testflight.local.env`，替换为实际值：

```bash
IOS_RELEASE_PROJECT_ID=mimi
IOS_RELEASE_ENTRYPOINT=scripts/ios_testflight_ci.sh
IOS_RELEASE_REQUIRED_BRANCH=main

IOS_BUNDLE_ID=<NEW_BUNDLE_ID>
DEVELOPMENT_TEAM=<FAMILY_TEAM_ID>
IOS_PROVISIONING_PROFILE_ID=<PROFILE_ID>
IOS_EXPECTED_PROVISIONING_PROFILE_NAME='mimitag App Store'

TESTFLIGHT_BETA_GROUP_ID=<TESTFLIGHT_GROUP_ID>
TESTFLIGHT_BETA_GROUP_NAME='mimitag Internal'
TESTFLIGHT_MIN_TESTERS=1
TESTFLIGHT_STATUS_TIMEOUT_SECONDS=1800
TESTFLIGHT_STATUS_INTERVAL_SECONDS=15
```

删除或替换文件中所有旧 Team ID、Bundle ID、Profile ID、Profile Name 和 TestFlight Group ID。

## 13. 创建本机 Secrets

在终端运行：

```bash
cd /Users/sunyiting/code/mimitag
cp config/release/ios-testflight.secrets.example ~/.config/ios-testflight/mimi/secrets.env
chmod 600 ~/.config/ios-testflight/mimi/secrets.env
nano ~/.config/ios-testflight/mimi/secrets.env
```

填写：

```bash
APP_STORE_CONNECT_API_KEY_ID=<API_KEY_ID>
APP_STORE_CONNECT_API_ISSUER_ID=<API_ISSUER_ID>
APP_STORE_CONNECT_API_KEY_PATH=/Users/sunyiting/.config/ios-testflight/mimi/assets/AuthKey_<API_KEY_ID>.p8

IOS_DISTRIBUTION_CERTIFICATE_PATH=/Users/sunyiting/.config/ios-testflight/mimi/assets/mimitag-distribution.p12
IOS_DISTRIBUTION_CERTIFICATE_PASSWORD_FILE=/Users/sunyiting/.config/ios-testflight/mimi/p12-password.txt
IOS_KEYCHAIN_PASSWORD_FILE=/Users/sunyiting/.config/ios-testflight/mimi/temp-keychain-password.txt

IOS_PROVISIONING_PROFILE_PATH=/Users/sunyiting/.config/ios-testflight/mimi/assets/mimitag_App_Store.mobileprovision
```

不要填写或保存家人的 Apple ID 密码。

## 14. 提交新的发布配置

```bash
cd /Users/sunyiting/code/mimitag
git add config/release/ios-testflight.local.env
git commit -m "chore: configure Apple developer account"
git push origin main
```

## 15. 安装发布命令并检查

```bash
./scripts/install_git_testflight_push.sh
git testflight-push --check
```

## 16. 只验证，不上传

```bash
./scripts/ios_testflight_local.sh \
  --dry-run \
  --ref HEAD \
  --what-to-test '首次签名验证'
```

## 17. 正式上传 TestFlight

```bash
git testflight-push \
  --what-to-test '首次内部测试版本'
```

## 18. 以后每次发布

```bash
git add <本次修改的文件>
git commit -m "本次更新说明"
git testflight-push --what-to-test '本次需要测试的内容'
```

手机或 iPad 使用 TestFlight 更新，不需要插线。
