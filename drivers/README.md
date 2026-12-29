# drivers/ — DKMS 相机内核模块

本目录是 Yoga Duet 82MA 的 IPU6 相机**内核层** DKMS 包，产出 6 个模块：

> 📄 本目录中 OV5678 的 PLL/VTS 等寄存器值、以及 int3472 的 GPIO 电源映射**从何而来**
> （厂商 Windows `.sys` 逆向 + ACPI DSDT 解析）详见
> **[`../docs/WINDOWS-REVERSE-ENGINEERING.md`](../docs/WINDOWS-REVERSE-ENGINEERING.md)**。

| 模块 | 说明 | 来源 |
|------|------|------|
| `ov5675` | 前置 5MP RGB-IR，媒体实体仍为 `ov5678 <bus>-0036` | 基于 Linux v7.3.9，按 ACPI HID 或设备树 compatible 选择 PLL 和帧长 |
| `intel-ipu6-isys` | 采集队列停流顺序调整 | 内核基线 + 补丁 005 |
| `gc5035` | 后置 5MP RGB 自动对焦传感器驱动 | vendored（Intel ipu6-drivers，mainline 内核不含） |
| `ipu-bridge` | 传感器 ↔ IPU6 桥接（新增 OVTI5678/GCTI5035 到支持列表） | in-kernel 基线 + 补丁 002 |
| `intel_skl_int3472_discrete` | INT3472 GPIO/电源管理（新增 OVTI5678/GCTI5035 GPIO 类型映射） | in-kernel 基线 + 补丁 003 |
| `intel-ipu6-psys` | **PSYS 层**（IPU6 后处理子系统，mainline 内核完全不提供） | vendored（Intel ipu6-drivers，含全部必需头文件） |

旧版独立 ov5678 源码保留作对照，不再参与构建。升级前应确认内核的
CONFIG_VIDEO_OV5675=m，排除旧 ov5678.ko 与新模块同时匹配同一 HID。
内建驱动无法由 DKMS 替换。从 0.2.0 升级时先构建新版本，再用 DKMS 卸载当前内核的旧版并安装新版。
将 modprobe 的 softdep 和 initramfs 模块列表里的 `ov5678` 改成 `ov5675`。
使用 Limine 的 CachyOS 机器运行 `sudo limine-mkinitcpio linux-cachyos` 更新启动镜像。

## 0.2.1 实机验证

Yoga Duet 82MA 在 7.3.9-1-cachyos 上重启后，六个模块均从 updates/dkms 加载，
运行中的 srcversion 与独立构建结果一致。两颗传感器各有三个供电依赖，两个 INT3472
设备均已绑定。启动时仍有升级前就存在的 INT3472:01 GPIO 类型 0x0e 警告。

| 测试 | 结果 |
|---|---|
| OV5678 RAW10 2592×1944 | 连续 90 帧，29.84 fps |
| OV5678 RAW10 1296×972 | 连续 90 帧，58.58 fps |
| GC5035、OV5678 分别采集 1280×720 NV12 | 每颗 3 轮，每轮 90 帧 |
| OV5678 同步采集 NV12 和 1296×972 Y16 | 3 轮共 270 对，序号和时间戳逐对一致 |

使用本机支持 RGB-IR 的 Intel HAL。每轮结束两摄均回到运行时挂起。
HAL 每轮交付序号 0 和 4 至 92。跟踪显示输入序号 0 至 4 连续，第二个输出请求指定序号 4。
测试未覆盖原版 OV5675 硬件、设备树平台、整机休眠恢复和图像质量。

## 目录结构

```
drivers/
  dkms.conf              # DKMS 配置（6 个 BUILT_MODULE_NAME）
  Makefile               # 顶层串行构建
  install.sh             # 一键 add/build/install/verify/clean（bash）
  scripts/
    prepare.sh           # DKMS PRE_BUILD：抓取 in-kernel 基线 + 打补丁
    verify-gc5035-fix.sh # 校验 gc5035 时钟修改是否生效
  patches/
    002-ipu-bridge.patch        # ipu-bridge 支持 OVTI5678 / GCTI5035
    003-int3472-discrete.patch  # INT3472 GPIO 类型映射
    005-ipu6-isys-watermark-order.patch  # 停流后再更新水位
  baseline-cache/        # in-kernel 基线缓存（按内核版本）+ vendored 源码
    <kver>/{ipu_bridge,int3472,isys}/   # 按内核版本抓取并缓存
    ov5675/ov5675.c                # vendored（不随内核版本变化）
    gc5035/gc5035.c                # vendored（不随内核版本变化）
  src/
    ov5675/ gc5035/ ipu_bridge/ int3472/   # 由 prepare.sh 生成（.gitignore）
    psys/                                  # vendored PSYS 源码 + 头文件（跟踪）
```

## 构建机制

`dkms.conf` 使用**单个** `MAKE[0]` 入口调用顶层 `Makefile`，串行编译 6 个子目录。
之所以不用 6 个并行 `MAKE[]` 条目：并行构建会在共享的 `/lib/modules/.../build`
内核树里触发 MODPOST / BTF 竞态，导致 gc5035 / ipu-bridge 间歇失败。

两类源码来源：

- **in-kernel 基线 + 补丁**（`ipu-bridge`、`int3472`、`isys`）：`scripts/prepare.sh`（DKMS
  PRE_BUILD）优先使用精确版本缓存，缺失时从 `gregkh/linux` 抓取对应 tag 的原始 `.c`，再打本仓库补丁。
  抓取结果缓存到 `baseline-cache/<kver>/`，离线也能重建。
- **vendored**（`ov5675`、`gc5035`、`psys`）：完整源码直接随包发布，不依赖网络，
  也不随内核版本漂移。

> PSYS 的源码与头文件全部 vendored：mainline 内核的
> `/lib/modules/.../build` **既没有** ipu6/ipu 头文件，**也没有** psys 目录，
> 因此 PSYS 必须自带全部依赖头文件才能独立构建（见 `src/psys/`）。

## 全新安装

```bash
sudo bash install.sh            # add → build → install
sudo mkinitcpio -P              # Limine 用户改用上文对应命令
sudo reboot
sudo bash install.sh verify     # 重启后校验 vermagic
```

或分步：

```bash
sudo bash install.sh add
sudo bash install.sh build
sudo bash install.sh install
```

## 前置条件

- CachyOS / Arch 系内核以 clang 构建（`CONFIG_CC_IS_CLANG=y`），因此模块**必须**
  用 clang 编译（顶层 Makefile 固定 `LLVM=1`）。用 gcc 会因内核构建参数
  （`-mllvm` / `-fexperimental-late-parse-attributes`）报错。
- 需要 `dkms`、`linux-headers`（或对应内核的 `-headers` 包）、`curl`（首次抓取基线）。

## 许可

本包中的驱动源码来自 Linux 内核与 Intel ipu6-drivers，均为 **GPL-2.0**。
