# K70 macOS 27 —— GitHub Actions 构建仓库

这个目录就是要推到 GitHub 的**全部内容**（两个文件）。工作流在 `macos-26` runner 上完成"只有 macOS 能做"的工序：解 IPSW → 生成 Data seed → 编译 macOS 内核集合 + ADT → 组装 payload。剩下的 package / UEFI 固件 / userdata / boot.img 在本地 Linux 侧完成。

```
ci/
├── .github/workflows/macos-vermeer.yml   # 工作流本体
└── patches/vermeer-macos.patch           # 设备仓库的 macOS 配置补丁
```

---

## 一、建仓库（3 分钟）

1. GitHub 新建一个 **private 仓库**（public 也行，但构建日志会公开；private 的 macOS 额度是 200 分钟/月，public 免费无限）。
   仓库名随意，例如 `k70-macos-ci`。
2. 把本目录的两个文件按原路径推上去：

```bash
cd D:/macos27/ci
git init && git add -A && git commit -m "K70 macOS 27 CI"
git branch -M main
git remote add origin https://github.com/<你的账号>/k70-macos-ci.git
git push -u origin main
```

3. 仓库 → Settings → Actions → General → 确认 **Allow all actions** 已开。

---

## 二、跑工作流

Actions → `macOS 27 build (Redmi K70 vermeer)` → Run workflow，参数保持默认即可：

| 参数 | 默认 | 说明 |
|---|---|---|
| `core_ref` | `95ad7812…` | UniXNU 核心版本（社区出图版本，固定住才可复现） |
| `device_ref` | `main` | `qusno1/UniXNU-vermeer` 的分支 |
| `gib` | `200` | Data 卷大小，对应 board.toml 的 `data_gib` |
| `user_name` / `user_password` | `admin` / `unixnu` | 首次开机用的本地管理员（dev 设备，别用真实密码） |

单次运行 60–150 分钟，主要花在 `fetch`（拉 XNU 等源码）和内核编译。

**流程节点**（对应工作流的 step）：

1. `Free disk space`：删掉 26 以外的 Xcode 和模拟器运行时。**这一步是必须的**——这个 IPSW 的 `OS` 成员是 10 880 MiB，而且只按整块下载（`141-22233-021.dmg.aea`），runner 初始可用空间不够。
2. `Clone device repository and apply the macOS patch`：应用补丁（macOS defconfig + `board.toml` 覆盖表）。
3. `Import the macOS root policies`：从 `UniXNU/UniXNU-sheng` 稀疏拉出 `scripts/policies/macos-27.3-26C5035r`（3 个窗口，9 个文件，52 KB）。这些是 Apple 签名的根清单，跟机型无关，所以直接复用而不是打进补丁。
4. `Resolve configuration`：`defconfig` + `fetch` + `status` + `ipsw info`。`status` 里必须能看到 `profile os … macos-27.3-26C5035r`。
5. `Create the first-install Data seed`：先跑一次 `build kernel payload`，工具会**主动停下并打印**形如
   `sudo python3 <tree>/scripts/make-macos-data-seed.py <OS image> <seed> --gib 200` 的命令；工作流抓这一行，补上 `--skip-setup --user admin:unixnu` 后 `sudo` 执行。这一步需要 root，因为 seed 要保留 `/System/Library/Templates/Data` 的属主（root、`_windowserver`）。
6. `Build macOS kernel and payload`：带 `--data-ramdisk` 重跑，内核会把 seed 的 Data 卷 UUID 写进 `.config` 并绑定编译。
7. 上传两个 artifact：
   - **`vermeer-macos-out`**（要用）：`kernel/kernel.macho`、`kernel/kernel.macho.adt`、`runtime/data.dbr`、`payload/payload.img`、`payload/payload.json`
   - **`vermeer-macos-report`**（排错用）：seed 提示日志、内核编译日志、`kernel.macho.json`、`payload.json`、`out/.../logs/`

> `gpu_addon` 在补丁里已设为 `false`：K70 还没有 ZAP 固件、GMU votes、GPU SMMU 窗口这些 Adreno 输入，开着会把 OS/SystemOS/App 三个镜像（约 30 GiB）全部拉下来，纯属浪费。等 GPU 阶段再打开。

---

## 三、失败时先看什么

| 报错 | 原因 | 处理 |
|---|---|---|
| `No space left on device` | `OS` 成员 10.8 GiB 必须整块落盘，外加种子、XNU 源码树 | 先看 `Free disk space` 那步的 `df -h`；仍不够就换 `macos-26-xlarge`（付费计划），或把 `gib` 降到 60 只验证链路 |
| `the build did not print a seed command` | 前面某步就失败了（多半是 `fetch`、组件解析或 OS 下载中断） | 看 `vermeer-macos-report` 里 `seed-hint.log` 末尾 40 行 |
| `Root policy preflight failed` | 策略没导入或版本不对 | 确认 `Import the macOS root policies` 步骤拉到 9 个文件 |
| `Data seed UUID differs from the compiled configuration` | 用了旧 seed 配新内核 | 删掉 artifact 里的 `data.dbr` 重跑（工作流每次干净，一般不会遇到） |
| `kernelcache of this IPSW does not match the pin` | IPSW 被换过 | 别改 profile 的 `[ipsw] url`；`unixnu ipsw info --os macos-27` 核对 `27.3 (26C5035r)` |
| `git apply` 失败 | `qusno1/UniXNU-vermeer` 主干变了 | 把 `device_ref` 钉到 `2b350fb0ed773978e59f5fceb595ca0edf93648a` |
| `Unable to locate Xcode` / `xcrun: unable to find utility "clang"` | `Free disk space` 删掉了默认 Xcode | 在该步后加 `sudo xcode-select -s /Applications/Xcode_26.6.app`（按 `ls /Applications` 实际版本） |
| 链接报 `_source_corecrypto14_original` | `CONFIG_XNU_CRYPTO_BOOTSTRAP` 被改成 `prelinked` | 保持 `"source"`，别动 |

> 说明：`UNIXNU_UNIQUE_CHIP_ID` 在 workflow 里固定成 `3f2a91c4d5e60718`。它只用于生成 `IOPlatformUUID`（平台种子），是这块板子的开发身份，不是 Apple 的值，也不参与签名校验。想换就改 `env:` 那一行，但换完要重新生成 seed 与内核。

---

## 四、跑完之后我这边接着做

1. `build package` + `build firmware`（EDK2，Linux 路径；`uefi-vermeer` 已在本地备好）
2. `build userdata --os macos-27`（`udif.py` + `lzfse` 解 IPSW）
3. `build payload`（用 CI 产出的 `data.dbr`）+ `bootimg`，控制在 193 MiB
4. `fastboot boot` 首启，按 `vc-text=1` 看内核走到哪一步

---

## 五、运行记录（2026-12-13，第 1–9 次）

| # | 结果 | 卡点 | 处理 |
|---|---|---|---|
| 1 | 38 s 失败 | `--os macos-27: expected one of ipados-…` | core 钉在 `95ad781`，早于 macOS profile；改钉 `7b123793` |
| 2 | 2 m 50 s | `unixnu: ipsw not found on PATH` | OS 成员是 AEA 加密的 `141-22233-021.dmg.aea`，brew 加 `blacktop/tap/ipsw` |
| 3 | 3 m 27 s | `KeyError: 'trust_components'` | `[payload.runtime]` 补 `trust_components`，`[payload.adt]` 补 `packed_data_ramdisk`/`persistent_data` |
| 4 | 12 m | 内核 bootstrap 链接失败（预期）后 `archive-12` 参考构建 exit 2 | 是 LTO 参考构建，不是基线失败 |
| 5 | 同 4 | 同上 | 加收集 `fileset-reference` 日志 |
| 6 | 14 m | 参考构建通过，主链接只差 `_native_exit_trace` | 设备 XNU 补丁补 `arm64_platform_sleep_hook` 定义（ArmCpu 里是 weak_import 但 arm64e 取址不能留空） |
| 7 | 17 m | payload：`/opt/homebrew/opt/llvm/bin/ld.lld` 不存在 | LLVM 23 keg 不再带 `ld.lld`，装 `lld` 公式并建软链；同时备好 Mu-Silicium Font.h |
| 8 | 19 m | 内核链接通过、prelink 产出 `kernel.macho`，payload 里 panic screen `0xa37` 超出 `0xa30` 洞 | 只在 macOS 覆盖里 `panic_screen = false`，原因写进 board.toml |
| 9 | **11 m 40 s 成功** | — | 产出 `vermeer-macos-out`（kernel/ runtime/ payload/） |

第 9 次运行：https://github.com/qusno1/k70-macos-ci/actions/runs/49042287539 （run id 49042287539，commit `25cd881`）。

产物核对（本地解压 `D:\macos27\ci-out\out-1`）：

- `kernel/kernel.macho` 136 MB，MH_FILESET，candidate sha256 `a005c217…4fd03`，60 个 kext 闭包，`mapping_complete=true`、`loadable=false`（未上机）
- `payload/payload.img` 224 MiB，`payload_sha256 fdd76806…1cc46`，ADT `cf8e8528…b0091`，Data seed `badfcd38…be581`
- `runtime/data.dbr` 22.4 MB（200 GiB 稀疏 Data 模板）

---

## 六、固件与启动镜像（同日晚）

固件走独立工作流 `vermeer-firmware.yml`（不需要 IPSW），第二次运行成功：

- 运行：https://github.com/qusno1/k70-macos-ci/actions/runs/49044388359 （commit `8cd0c9c`）
- 第一次失败在 BaseTools：`BrotliCompress.c: './brotli/c/common/constants.h' file not found` —— 嵌套子模块没初始化，改 `git submodule update --init --depth 1 --recursive` 并补装 `acpica`
- 产物 `SILICIUM_UEFI.fd` 正好 `0x300000`（3145728 字节），sha256 `98f58fedec198c8805a0945a4e23065746303381251e92075ef938f247ca61a7`

`boot.img` 在本地 WSL 打包（`unixnu bootimg --os macos-27`，`ramdisk_compression = "uefi-chunks"`）：

- 体积 55455744 字节（52.9 MiB），远低于板级上限 193 MiB；`uefi-chunks` 把 224 MiB 的 payload 压到 53.6 MB
- `ANDROID!` v0，page 4096，kernel `0x8000` / ramdisk `0x1000000` / tags `0x1e00000`，全 0 偏移无越界
- kernel 段 = BootShim（192 B）+ FD（0x300000，sha256 与 CI 产物一致）+ vermeer.dtb（808716 B，`d00dfeed`），整体 gzip 后 1841668 字节
- ramdisk 段头 `UNXNFAT1`，解码后 234881024 字节（`payload.json` 的 `payload_bytes` 对得上）
- sha256 `0172edc9e3ce76197b2cd91f30cff917db5c40cb195d54dcbc74a21979620d65`，`hardware_tested: false`

本地补的一步：`uefi-chunks` 编码要 EDK2 的 `TianoCompress`，CI 那个是 macOS arm64 二进制，WSL 用不了 —— 稀疏克隆 `microsoft/mu_basecore` 的 `BaseTools/Source/C` + `MdePkg/Include`（缺后者会报 `ProcessorBind.h: No such file`）后 `make -C BaseTools/Source/C/TianoCompress`，把产物目录加进 PATH 即可。

---

## 七、首次上机（2026-12-13，vermeer 实机）

`fastboot boot boot.img` 后固件与内核都起来了，XNU 一路跑到根卷发布才停：

- 走过了：kext 加载、`AMFI`（developer mode forced enabled）、`AppleMobileFileIntegrity`、Sandbox、`MIC Framework`、`CoreAnalyticsHub`（`:150` / `:229` 两行都打印）、`apfs_module_start:3369: load: com.apple.filesystems.apfs, v3288.60.7`、`kdp_register_subsystem_strings`（8 条 / 7 条两组）
- 卡在：`NativeVFS: root preparation failed phase=1 window=0: nothing published`，随后
  `panic(cpu 0 caller 0xfffffff...): SourceStorage: UFS start failed (root stage 3);`
  紧接 `UFS 0x0077 FAILURE: root window preparation failed`
- 结论：**不是内核/固件缺陷，是存储布局还没做**。`vermeer-root-partition=unixnu` 会在 userdata 的嵌套 GPT 里按名字找 `unixnu` 根分区，而 `build userdata` 这一步还没跑，机器上没有任何带该分区的卷，所以根窗口准备失败、`IOFindBSDRoot` 等不到发布。
- 附带现象：panic 之后屏幕文字出现横向重影。控制台滚屏后用错了行跨度（`(FB_WIDTH - FONT_WIDTH*FontScale)*FB_BPP` 之类的 stride 问题）会把每个字形画两遍，属于渲染问题，不影响上面这几行的判读。

下一步要产出的就是 userdata 嵌套镜像（16.4 GiB `unixnu` 根 + 200 GiB Data + 日志保留区），需要 macOS 27 的 10.8 GB IPSW 先解出根卷 —— 本地 WSL 的网速是已知瓶颈。

