# K2G 32MB 闪存定制固件 — GitHub Actions 编译包

适用：斐讯 K2G（MT7620A + MT7612E），已换 32MB（256Mbit）SPI NOR，OpenWrt 23.05.6 基线。
目的：把固件分区表从 8MB 扩到 32MB，让换片后多出的 24MB 可被 overlay/rootfs_data 使用。

## 一、结论与现状

- 硬件换片已成功：内核实测识别 `w25q256 (32768 Kbytes)`。
- 官方 23.05.6 固件分区表按 8MB 写死，后 24MB 空闲未分配；LuCI 磁盘空间仍是 1.69 MiB。
- 网上无现成 K2G 16M/32M 开源固件（官方 / ImmortalWrt / GitHub 均无），需在源码改两处后自编。

## 二、改动原理与数值

整片 32MB = `0x2000000`；前 `0xa0000` 为 u-boot / u-boot-env / factory / permanent_config（**保持不动**，含 MAC 与无线校准）；`firmware` 分区扩到片尾。

| 项 | 8MB 现状 | 32MB 改后 |
|---|---|---|
| firmware 偏移 | `0xa0000` | `0xa0000` |
| firmware 大小（DTS） | `0x760000` | `0x1f60000` |
| firmware 大小（IMAGE_SIZE） | `7552k` | `32128k` |

核算：`0x2000000 - 0xa0000 = 0x1f60000 = 32,899,072 字节 = 32128 KiB`。

改动两处文件（见 `patches/0001-k2g-32m-flash.patch`）：

1. `target/linux/ramips/dts/mt7620a_phicomm_k2g.dts`
   - firmware `reg = <0xa0000 0x760000>` → `<0xa0000 0x1f60000>`
2. `target/linux/ramips/image/mt7620.mk`
   - `Device/phicomm_k2g` 的 `IMAGE_SIZE := 7552k` → `32128k`

## 三、目录结构

```
k2g_32m_build/
├─ .github/
│  └─ workflows/
│     └─ build-k2g-32m.yml      # Actions 编译流程
├─ patches/
│  └─ 0001-k2g-32m-flash.patch # 两处源码改动（-p1 应用）
├─ config/
│  └─ k2g.defconfig             # K2G 单机型最小配置
└─ README.md
```

## 四、在 GitHub 上跑编译

1. 新建一个 GitHub 仓库（私有即可），例如 `k2g-32m-build`。
2. 把本目录**内容**上传到仓库根（保留上面的相对路径）：
   - `.github/workflows/build-k2g-32m.yml`
   - `patches/0001-k2g-32m-flash.patch`
   - `config/k2g.defconfig`
3. 打开仓库 **Actions** 页，左侧选 `build-k2g-32m`，点 **Run workflow**。
4. 流程自动：clone `openwrt-23.05` 源码 → 打 patch → feeds 更新安装 → defconfig → 编译。
5. 完成后在运行记录的 **Artifacts** 里下载 `k2g-32m-sysupgrade`，内含 `*k2g*sysupgrade.bin` 与 `.manifest`。

备注：
- 流程默认跟踪分支 `openwrt-23.05`（23.05.x）。要锁 23.05.6，把 yml 里 `OPENWRT_BRANCH` 改为标签 `v23.05.6`。
- 首次编译需下载工具链与 feeds，Actions 约 1–2 小时；`timeout-minutes: 360`。
- 标准 GitHub runner（4 核 / 7GB 内存 / 14GB+ 磁盘）编 mt7620 单机型够用。

## 五、刷入路由器

产物：`openwrt-23.05.x-ramips-mt7620-phicomm_k2g-squashfs-sysupgrade.bin`。

推荐 **不保留配置** 刷写（分区表变了，避免旧 overlay 残留）：

- LuCI：系统 → 备份/升级 → 刷写新固件，**取消勾选**“保留配置”。
- 或 SSH：
  ```sh
  sysupgrade -n /tmp/openwrt-...-k2g-squashfs-sysupgrade.bin
  ```

> MAC 地址与 2.4G/5G 无线校准在 `factory` 分区（`0x40000–0x50000`），刷机不动该分区，无需重填。

## 六、上机校验

刷完进系统后核对：

```sh
dmesg | grep -i spi-nor          # 应为 w25q256 (32768 Kbytes)
cat /proc/mtd                     # firmware size 应为 001f60000
df -h /overlay                    # 可用空间应从 ~1.7M 扩大到数十 MB
```

## 七、注意事项

- 新固件只含官方默认包；现网后装的**中文语言包、rtp2httpd、文件管理器、DDNS** 均不包含，刷完需用 `K2G_backup\ipk\` 下离线包重装。
- 前 `0xa0000` 引导/工厂/配置区不动；U-Boot 仍用原厂，扩的是 firmware 分区尾段，不影响引导偏移。
- 退路：若启动异常，编程器整片烧回备份 `K2G_backup\mtd_now_openwrt\mtd0_ALL_now.img`（MD5 `1e2b04ebd521ddc0bfafab5fe008207d`）。
- 64MB RAM 不变，重服务仍受内存限制；扩容只解决闪存装包空间。
