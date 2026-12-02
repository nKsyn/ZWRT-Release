# ZWRT-Release

ZWRT 固件的**手动编译**工作区。这里不存源码，只放 GitHub Actions workflow：运行时从
**你填的仓库**检出**指定分支**，编译出一个机型的固件，产物以**原始文件**（不打包）发布到
Release。

## 为什么单独一个仓库

- GitHub 只对**默认分支**上的 workflow 显示 `Run workflow` 按钮。源码仓库的默认分支是
  `master`，而开发分支（如 `hx5-9salite`）经常变动，把 CI 放在这里就不用为了跑编译去动源码仓库。
- 编译入口和源码解耦：换仓库、换分支都不用改任何代码，运行时填一下就行。

## 使用方法

1. 打开本仓库 `Actions` → `Build Firmware` → `Run workflow`；
2. 填 `repo`（源码仓库）和 `branch`（分支），再选机型（`device`）；
3. 需要时填附加软件包 / 附加 feed；
4. 跑完（约 1.5–3 小时）到本仓库的 **`Releases`** 里找 tag
   `build-<仓库>-<机型>-<分支>-<sha8>`，里面是逐個上传的原始镜像文件：
   `*squashfs-sysupgrade.bin`、`*initramfs-factory.bin`（勾选 initramfs 时）、
   `*initramfs.itb`、`sha256sums` 与 `SHA256SUMS.ci`。**没有 zip，点开就能直接下载 `.bin`。**

不想要 Release、只要 Artifact 压缩包的话，取消勾选 `publish_release`——那时上传的
Artifact 也会用 `compression-level: 0`（只存储、不压缩），解压几乎零耗时。

Release 建在**本仓库**（不是源码仓库）：runner 的 `GITHUB_TOKEN` 只对承载 workflow 的
仓库有写权限，往源码仓库发布需要额外的 PAT。同一 commit 重跑会覆盖同名资产；万一发布
这一步失败，固件仍会以 Artifact 形式保留，不用重新编一小时。

## 输入参数

| 参数 | 必填 | 说明 |
| :--- | :--- | :--- |
| `repo` | 否 | 源码仓库，默认 `nKsyn/ZWRT`。支持 `owner/name`、`https://github.com/owner/name`、`https://github.com/owner/name.git`、`git@github.com:owner/name.git` 四种写法，前后空格和结尾 `/` 会自动去掉 |
| `branch` | 是 | 该仓库的分支 / 标签 / commit，默认 `master`，例如 `hx5-9salite`、`v1.4.0`、`2abd06b`。填错会在第一步直接列出可用分支 |
| `device` | 是 | 目标机型：`cmdc_hx5-9salite`、`zte_zxslc-sr1010`、`zte_zxslc-sr1010-max`、`star_sg350h`、`zte_f7005mv3`、`zte_g7615` |
| `packages` | 否 | 附加软件包，空格或逗号分隔，`-` 前缀表示关闭，如 `luci-app-ttyd htop -luci-app-upnp` |
| `extra_feeds` | 否 | 追加 feed，每行一条 `src-git`，如 `src-git small https://github.com/kenzok8/small-package` |
| `with_initramfs` | 否 | 同时产出 ramdisk / `initramfs-factory.bin` |
| `extra_config` | 否 | 追加任意 `.config` 行，高级用法 |
| `publish_release` | 否 | 默认勾选：产物作为原始文件发布到 Release。取消勾选则改为上传 Artifact（压缩级别 0） |
| `build_cache` | 否 | 整树编译缓存：`off`（默认）不碰；`restore` 先展开上次快照再增量编译；`save` 编完存一份；`restore+save` 两者都做。详见下一节 |

## 整树编译缓存（`build_cache`）

一次完整编译约 70–90 分钟，其中大半花在交叉工具链、host 工具和几百个软件包上。
`build_cache` 把编完的 `build_dir` + `staging_dir` + `dl` 打成 zstd 快照，存到**本仓库
Release**（tag 前缀 `buildcache-<机型>-<分支>`，不是固件），下次开编前先展开、再 `make`
增量编译，只重编有改动的部分。

- **首次**：用 `restore+save` 跑一遍。`restore` 找不到快照会打一条 warning 然后按全量编，
  编完自动存下第一份快照。
- **之后**：继续用 `restore+save`（或只想用缓存就 `restore`），单次可望压到 15–25 分钟。
- 快照按「机型 + 分支」各存一份，换机型/换分支各建各的；同一 tag 只保留最新一份
  （保存时先删同名 tag 再建）。
- 快照是打包压缩后的分卷（每卷 1.9 GB，Release 单文件上限 2 GB），下载解压本身就是
  几分钟；如果磁盘吃紧（展开后根分区不足 15 GB 会打 warning），改用 `off` 全量编译。
- 快照里**不含** `.config`：每次仍按 `device` / `packages` / `extra_config` 重新生成，
  所以换参数不会带上旧配置，只是复用已编好的对象。
- 它和下面的 ccache 是两套东西：ccache 命中只省「编译单个文件」，整树快照还省掉
  configure、工具链构建和源码解压。

## 三个提前拦截

- **仓库填错**：地址解析不出来、仓库不存在（或私有仓库没给 token）时，第一步就报错，
  不会拖到检出阶段才失败；
- **分支/标签填错**：报错并列出该仓库当前所有分支；
- **软件包填错**：不存在（拼错 / 需要 `extra_feeds`）或存在但未启用（依赖不满足）都会在
  编译开始前失败并列出包名。`make defconfig` 不会剔除写错的包名，所以这里额外查了
  `tmp/.packageinfo`，避免产出一个悄悄缺包的固件。

## 维护

- 换源码仓库不用改 workflow，填 `repo` 即可；`nKsyn/ZWRT` 只是默认值（`env.DEFAULT_REPO`）；
- 编译私有仓库：在本仓库 `Settings → Secrets → Actions` 加 `SRC_TOKEN`（对该源码仓库有读
  权限的 PAT），workflow 会自动用它做 API 检查和检出；
- 本仓库是 public，Actions 不计入私有仓库的免费额度；
- ccache 缓存在 Actions cache，key 按「机型 + 分支」区分，同一分支二次编译会快很多；
- Release 里的固件长期保留（不像 Artifact 30 天过期）；Artifact 兜底保留 30 天。
