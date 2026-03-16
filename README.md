# SuperClaw Releases

SuperClaw 桌面应用的构建与发布仓库。

## 🔧 必需的 GitHub Secrets

在 **Settings → Secrets and variables → Actions** 中配置：

| Secret | 说明 | 必需 |
|--------|------|:----:|
| `SUPERCLAW_PAT` | GitHub Personal Access Token，需 `repo` 权限，用于克隆私有 `darkmice/superclaw` 和 `darkmice/talon-bin` 仓库 | ✅ |
| `TAURI_SIGNING_PRIVATE_KEY` | Tauri 更新签名私钥（可选，不配置则跳过签名） | ⬜ |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | 签名私钥密码 | ⬜ |

### 创建 PAT Token

1. 访问 https://github.com/settings/tokens
2. **Generate new token (classic)**
3. 勾选 `repo` (Full control of private repositories)
4. 复制 token，设置为仓库 Secret `SUPERCLAW_PAT`

## 🚀 使用方式

### 手动触发构建

1. 进入 **Actions** → **Build SuperClaw Desktop**
2. 点击 **Run workflow**
3. 可选参数：
   - `branch`: 指定 superclaw 源码分支（默认 `main`）
   - `version`: 版本标签（仅用于标记）

### Tag 自动发布

```bash
git tag v0.1.3
git push origin v0.1.3
```

推送 `v*` 标签会自动触发构建所有平台并创建 GitHub Release（草稿）。

## 📦 构建产物

| 平台 | 架构 | 产物 |
|------|------|------|
| macOS | Apple Silicon (ARM64) | `.dmg`, `.app.tar.gz` |
| macOS | Intel (x64) | `.dmg`, `.app.tar.gz` |
| Windows | x64 | `.msi`, `.exe` (NSIS) |
| Linux | x64 | `.deb`, `.AppImage`, `.rpm` |

构建产物保留 30 天，可在 Actions 的 Artifacts 中下载。

## 🏗 构建流程

```
1. Clone 私有 superclaw 仓库 (via PAT)
2. 安装 Node.js 22 + pnpm 9
3. 安装 Rust stable + target
4. 配置 git auth (Cargo 访问私有 talon-bin)
5. pnpm install (前端依赖)
6. cargo tauri build (编译 + 打包)
7. 上传构建产物
8. (tag 触发时) 创建 GitHub Release
```
