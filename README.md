# ZWRT-Release

ZWRT 固件的**手动编译**工作区。这里不存源码，只放 GitHub Actions workflow：运行时从
[`nKsyn/ZWRT`](https://github.com/nKsyn/ZWRT) 检出**指定分支**，编译出一个机型的固件，
产物以 Artifact 形式提供下载。

## 为什么单独一个仓库

- GitHub 只对**默认分支**上的 workflow 显示 `Run workflow` 按钮。源码仓库的默认分支是
  `master`，而开发分支（如 `hx5-9salite`）经常变动，把 CI 放在这里就不用为了跑编译去动源码仓库。
- 编译入口和源码解耦：换分支不用改任何代码，运行时选一下就行。

## 使用方法

1. 打开本仓库 `Actions` → `Build Firmware` → `Run workflow`；
2. 选分支（`branch`），再选机型（`device`）；
3. 需要时填附加软件包 / 附加 feed；
4. 跑完（约 1.5–3 小时）在该次运行的 `Artifacts` 里下载
   `firmware-<机型>-<分支>-<commit>`，含 `squashfs-sysupgrade.bin`、
   `initramfs-factory.bin`（勾选 initramfs 时）、`initramfs.itb` 与 `SHA256SUMS.ci`。

## 输入参数

| 参数 | 必填 | 说明 |
| :--- | :--- | :--- |
| `branch` | 是 | ZWRT 仓库的分支 / 标签 / commit，默认 `master`，例如 `hx5-9salite`、`v1.4.0`、`2abd06b`。填错会在第一步直接列出可用分支 |
| `device` | 是 | 目标机型：`cmdc_hx5_9salite`、`zte_zxslc-sr1010`、`zte_zxslc-sr1010-max`、`star_sg350h`、`zte_f7005mv3`、`zte_g7615` |
| `packages` | 否 | 附加软件包，空格或逗号分隔，`-` 前缀表示关闭，如 `luci-app-ttyd htop -luci-app-upnp` |
| `extra_feeds` | 否 | 追加 feed，每行一条 `src-git`，如 `src-git small https://github.com/kenzok8/small-package` |
| `with_initramfs` | 否 | 同时产出 ramdisk / `initramfs-factory.bin` |
| `extra_config` | 否 | 追加任意 `.config` 行，高级用法 |

## 两个提前拦截

- 选区用的机型符号如果被 `make defconfig` 丢掉（`TARGET_DEVICES` 名字写错），任务立刻失败；
- 填的软件包如果**不存在**（拼错 / 需要 `extra_feeds`）或**存在但未启用**（依赖不满足），
  会在编译开始前失败并列出包名。`make defconfig` 不会剔除写错的包名，所以这里额外查了
  `tmp/.packageinfo`，避免产出一个悄悄缺包的固件。

## 维护

- 源码仓库写死在 workflow 里（`repository: nKsyn/ZWRT` 与 `env.SRC_REPO`），换仓库要改这两处；
- 如果源码仓库将来改成私有，`actions/checkout` 需要加 `token: ${{ secrets.SRC_TOKEN }}`；
- 本仓库是 public，Actions 不计入私有仓库的免费额度；
- ccache 缓存在 Actions cache，key 按「机型 + 分支」区分，同一分支二次编译会快很多；
- 产物保留 30 天，过期后需要重新跑一次。
