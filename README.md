# Tabby RS 插件索引

Tabby RS 设置页 Plugins 分区 Available 列表读取的签名插件索引：本仓库登记各插件发布的包，合并后生成索引并发布到 GitHub Pages

## 内容

```
tabby-rs-plugins/
├─ registry/<id>.toml                # 每个插件一个：源码仓库，各版本包的地址、sha256 与大小
├─ official.toml                     # 索引中标为官方的插件 id
├─ blocked.toml                      # 不进入索引的插件或版本
├─ .github/
│  ├─ pull_request_template.md       # 登记、更新插件的 PR 要填写的内容
│  └─ workflows/
│     ├─ check.yml                   # PR 校验：tabby-plugin registry check，报告写入运行摘要
│     └─ publish.yml                 # 推送 main 或手动触发：生成并签名索引，发布到 GitHub Pages
└─ site/                             # 本地生成的索引（不入库）
```

- 官方插件与第三方插件都在这里登记，包都放在各自仓库的 Release 中，本仓库不构建插件
- 索引格式与客户端行为见 tabby-rs README「插件索引」

## 登记或更新插件

适用于插件作者。前置：插件源码在公开仓库中，已安装 `tabby-plugin`（与 PR 校验用的版本相同）：

```bash
cargo install tabby-plugin-cli --version 1.0.0 --locked
```

1. 提高 `plugin.toml` 的 `version`，打包并检查（打包见 SDK 文档 Packaging）：

```bash
# 打包为 dist/<id>-<version>.tar.gz，打印 SHA-256
tabby-plugin pack

# 检查包
tabby-plugin check dist/my-tool-1.0.0.tar.gz

# 包的大小（字节）
stat -c %s dist/my-tool-1.0.0.tar.gz
```

2. 在插件仓库创建 Release，附上这个包
3. Fork 本仓库，新增或修改 `registry/<id>.toml`，每个新版本追加一个 `[[versions]]`：

```toml
id = "my-tool"
repository = "https://github.com/<owner>/<repo>"

[[versions]]
version = "1.0.0"
url = "https://github.com/<owner>/<repo>/releases/download/v1.0.0/my-tool-1.0.0.tar.gz"
sha256 = "<包的 SHA-256，小写十六进制>"
size = 12345
```

4. 在本仓库的检出中检查，再提 PR，按模板填写：

```bash
tabby-plugin registry check .
```

- `id` 与包内 `plugin.toml` 的 `id` 相同；`repository` 为插件源码与 Release 所在的仓库，首次登记后不能改
- 已登记的版本不修改：包有问题时发布新版本
- 插件声明了 `process`、`ssh-exec`、`files`，或 `network_hosts` 含通配（`*`、`*.<域名>`）时，在 PR 中写明理由
- PR 的 Check 以基线分支为对照运行 `tabby-plugin registry check`，报告在该运行的摘要中；不使用 secret，fork 的 PR 也会运行

## 审核与维护

适用于维护者

- 审核：看 PR 的 Check 报告与 PR 中写的理由，确认包内声明的能力与插件的用途相符，再合并；合并后 Publish 重新生成索引
- 标为官方：把插件 id 加入 `official.toml` 的 `ids`
- 拉黑：在 `blocked.toml` 追加条目（同时删去 `blocked = []` 一行）；省略 `versions` 时为该插件的全部版本：

```toml
[[blocked]]
id = "my-tool"
versions = ["1.0.0"]
reason = "<原因>"
```

- 撤回版本：在 `registry/<id>.toml` 该版本的 `[[versions]]` 中写 `yanked = true`
- 官方插件由维护者在 tabby-rs 中运行 `cargo xtask plugin-release` 写出 `registry/<id>.toml` 并上传包，再同样提 PR，见 tabby-rs README「官方插件发布」

## 本地生成索引

```bash
# 下载登记的包，写出 site/index.json 与 site/packages/<id>/<id>-<version>.tar.gz；不签名时 Tabby RS 不使用这个索引
tabby-plugin registry index . --out site

# 用索引私钥签名，另写出 site/index.json.minisig
tabby-plugin registry index . --out site --key <索引私钥文件>
```

## 发布

1. Settings → Pages 的 Source 选 GitHub Actions
2. 设置仓库 secret `TABBY_PLUGIN_INDEX_KEY`：索引私钥文件的全部内容（公钥已内置在 Tabby RS，key id A75A98047A51A570）
3. 合并到 main，或在 Actions 页手动运行 Publish，索引地址为 `https://tabby-rs.github.io/tabby-rs-plugins/index.json`，即 tabby-rs `crates/tabby-app/src/plugin_manager.rs` 的 `DEFAULT_INDEX_URL`
