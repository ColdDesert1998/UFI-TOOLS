# GitHub Actions：签名 Release APK

本项目的 `android-build.yml` 在 `http-server-version` 分支推送、`v*` Tag 推送或手动触发时，均构建 **签名后的 Release APK**。

- 分支推送 / 手动触发：构建后上传到 Actions 的 Artifacts（保留 30 天）。
- 推送 `v*` Tag：除上传 Artifact 外，还会自动创建 GitHub Release 并附加 APK。
- 工作流会验证 APK 签名；没有签名密钥或签名验证失败时，工作流会失败，不会发布未签名 APK。

## 配置仓库 Secrets

在仓库 `Settings → Secrets and variables → Actions → New repository secret` 中创建以下四项：

| Secret | 内容 |
|---|---|
| `KEYSTORE_BASE64` | `ufi-release.jks` 文件的 Base64 单行内容 |
| `KEYSTORE_PASSWORD` | Keystore 密码 |
| `KEY_ALIAS` | 创建密钥时使用的别名 |
| `KEY_PASSWORD` | Key 密码 |

生成密钥示例（本地 JDK）：

```bash
keytool -genkeypair -v -keystore ufi-release.jks -alias ufi-release -keyalg RSA -keysize 2048 -validity 10000
```

Linux Base64：

```bash
base64 -w 0 ufi-release.jks > keystore.txt
```

Windows PowerShell Base64：

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("ufi-release.jks")) | Set-Content keystore.txt -NoNewline
```

不要把 `.jks`、`keystore.txt` 或密码提交到 Git。项目 `.gitignore` 已忽略常见签名文件。请在离线位置备份原始 Keystore 和密码；丢失后无法用同一签名身份发布可覆盖安装的更新。

## 触发正式 Release

先将工作流和 Gradle 修改提交到 `http-server-version` 分支，再推送 Tag：

```bash
git tag v4.1.7
git push origin v4.1.7
```

Tag 必须指向已经包含签名配置的提交。Fork 仓库还需要在 `Settings → Actions → General → Workflow permissions` 中允许工作流读写仓库内容（`Read and write permissions`），以便创建 GitHub Release。

## 本地构建说明

本地没有设置上述环境变量时，Gradle 仍允许构建未签名的 Release APK，便于开发调试；但 GitHub Actions 会强制检查 Secrets，并且在签名验证成功后才会上传或发布，因此 CI 不会把未签名 APK 当作正式版本发布。
