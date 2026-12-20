<p align="center">
  <h1 align="center">TEESimulator-RS</h1>
  <p align="center"><b>在已 Root 的 Android 手机上通过硬件安全检测</b></p>
  <p align="center"><a href="README.md">English</a> · <a href="docs/detector-research-zh.md">检测器对抗研究报告</a></p>
  <p align="center">
    <a href="https://github.com/dhdhddjj994/oui/actions/workflows/build.yml"><img src="https://github.com/dhdhddjj994/oui/actions/workflows/build.yml/badge.svg" alt="Build"></a>
    <img src="https://img.shields.io/badge/Android-10%2B-green?logo=android" alt="Android 10+">
    <a href="https://t.me/superpowers9"><img src="https://img.shields.io/badge/Telegram-community-blue?logo=telegram" alt="Telegram"></a>
  </p>
</p>

---

> [!NOTE]
> 本仓库是 [JingMatrix/TEESimulator](https://github.com/JingMatrix/TEESimulator) 的 fork，在 Rust 证书生成、密钥跨重启持久化、贴近原厂 Android 的认证行为之外，额外加入了针对环境检测器的加固。原始项目请见上游仓库。

## 它能做什么

有些 Android 应用拒绝在已 Root 的手机上运行。它们会要求手机证明自己仍拥有真实的安全芯片，这种检查叫硬件认证（hardware attestation）。已 Root 的手机通常会在这项检查上失败。

TEESimulator 让它通过。Android 里有一个叫 `keystore2` 的系统进程负责应答这些证明请求。TEESimulator 挡在 `keystore2` 前面，观察应用建钥、读证书的请求，然后自己把证明造出来：用你的 `keybox.xml` 签出完整证书链。在应用看来，这台手机就是原装正品。

它可以完全替代 TrickyStore 及其各类 fork。配置读的是同一套文件，切换无需迁移；但内部实现全部重写：证书由 Rust 生成、密钥跨重启保存、每个应用有独立的硬件密钥申请限速。

## 前置条件

> [!IMPORTANT]
> 你需要一个有效的 `keybox.xml`。它是签名证明的凭据，没有它 TEESimulator 只能产出纯软件证书，严格的应用会拒绝。

1. Android 10 及以上
2. Root 管理器：KernelSU、Magisk 或 APatch
3. `/data/adb/tricky_store/keybox.xml` 处放置 `keybox.xml`

## 快速开始

1. 从 [Releases](https://github.com/dhdhddjj994/oui/releases) 下载最新 ZIP。
2. 用 Root 管理器安装，重启。
3. 把 `keybox.xml` 放到 `/data/adb/tricky_store/keybox.xml`。
4. 把要覆盖的应用写进 `/data/adb/tricky_store/target.txt`。
5. 用 Play Integrity 或 Key Attestation Demo 验证效果。

## 工作原理

```
   应用
    |  请求手机证明自己有真实安全硬件
    v
+----------------------------------------------------+
| keystore2  （负责应答的 Android 进程）               |
|                                                    |
|   ioctl  <- TEESimulator 在这里挂钩拦截             |
|     |                                              |
|     v                                              |
|   生成证书链，并用你的 keybox.xml 签名               |
+----------------------------------------------------+
    |  签名后的证书链返回给应用
    v
   应用  ->  看到一台"原装、硬件级安全"的设备
```

**Rust 生成证书。** 原生库 `libcertgen.so` 用 Rust 的 `ring` 密码库手写 DER 编码生成 X.509 证书链。三种 ring 不支持的密钥类型（P-224、P-521、Curve25519）回退到 Java 的 BouncyCastle。

**挂钩 keystore2。** 在 `keystore2` 进程内，TEESimulator 重定向 `ioctl`——Android 进程间传消息的底层系统调用，使用的挂钩库是 `lsplt`。由此可以读取并应答三类请求：建钥、导钥、取钥证书。

**贴合原厂 Android。** 输出与真实设备一致：未认证的密钥使用自签名证书，认证记录字段顺序与 AOSP 相同，仅特定版本存在的字段只在对应版本出现，密钥使用前执行同样的用途检查。

**密钥跨重启存活。** 生成的密钥落盘保存，重启后依旧有效；文件锁防止两个写入者损坏存储。

**按应用限速。** 每个应用每 30 秒最多申请 2 个硬件级密钥、同时存在 2 个；超出后只给软件级证书。

## 检测器加固

Luna、Duck Detector 这类检测器的制胜手段是"两个平面做减法"：真实平面（真 TEE 密钥、真实的解锁 RootOfTrust）与伪造平面（keybox 签名、宣称已锁定的证书链）。TEESimulator 保证同一应用的每一笔请求始终落在单一自洽平面上：

- 密钥描述符一律按 Java `readTypedObject` 语义解析：任何非零存在标记都视为对象存在，构造特殊 Parcel 的请求无法滑落到真实后端。
- `updateSubcomponent` 之后的密钥读回依然返回补丁链，而不是真实 TEE 链。
- 开机时把认证所用的 boot 哈希与 boot 密钥镜像进 `ro.boot.vbmeta.digest` 与 `ro.boot.vbmeta.public_key_digest`，属性检查与证书检查永远一致。
- 检测器应用应使用纯软件密钥模式（target.txt 里加 `!` 后缀）：这样它们只会看到伪造平面，与 OhMyKeymint 服务 scoop 应用的架构相同——真 TEE 里的真钥正是那些探针要找的东西。

## 配置

所有配置文件都在 `/data/adb/tricky_store/` 下，保存即刻热加载，无需重启。

### target.txt

每行一个 TEESimulator 要处理的应用包名。后缀决定处理方式。

| 后缀 | 含义 |
|--------|--------------|
| `!` | 总是使用软件密钥 |
| `?` | 保留真实硬件密钥，只替换证书链 |
| 无 | 自动决定 |

Luna、Duck Detector 这类检测器应使用 `!`。自动模式下它们拿到的是补丁模式密钥（真钥留在 TEE、只换证书链），而它们的探针专门抓这种模式。强制软件密钥让它们只能看到合成平面，与 OhMyKeymint 服务 scoop 应用的方式一致。

```text
luna.safe.luna!
com.eltavine.duckdetector!
```

支付、银行类应用保持默认（无后缀），让它们在设备能力允许时继续使用真实硬件密钥。

需要多个 keybox 时，在对应应用上方加 `[文件名.xml]` 区块头：

```text
com.google.android.gms!
io.github.vvb2060.keyattestation?

[aosp_keybox.xml]
com.google.android.gsf
```

### security_patch.txt

设置认证证书里报告的安全补丁日期。全局默认写在顶部，用 `[包名]` 区块头按应用覆盖。

| 键 | 作用 |
|-----|--------------|
| `system` | 系统补丁级别 |
| `vendor` | 供应商补丁级别 |
| `boot` | Boot 与内核补丁级别 |
| `all` | 三者同时设置 |

可选值：`today`、`YYYY-MM-DD` 模板、`no`（省略该字段）、`device_default`、`prop`（从系统属性读取）。

```text
system=YYYY-MM-05
vendor=device_default
boot=no

[com.google.android.gms]
system=2025-10-01
```

### boot_props_mode

控制全局 `ro.boot.*` 属性伪装。取值：`auto`（默认）、`force`、`disable`。

`auto` 模式下，Oplus 系设备（OnePlus/OPPO/realme/Oplus）跳过启动状态属性伪装，避免与超声波指纹校准等厂商 TEE 服务冲突。在 `/data/adb/tricky_store/boot_props_mode` 里写 `force` 可恢复旧行为，写 `disable` 可在任意设备上关闭。

独立于该开关，开机时还会把认证所用的 boot 哈希与 boot 密钥镜像进 `ro.boot.vbmeta.digest` 与 `ro.boot.vbmeta.public_key_digest`，让对比属性与证书 RootOfTrust 的检测器看到一致的结果。`disable` 同样会关闭此镜像。

### 诊断

Debug 构建按 UID 在 `/sdcard/TEESimulator` 下写 NDJSON 文件（`teesim-uid-<uid>.ndjson`）。每笔被拦截的交易都记录：所做决策、实际返回的证书链、各设备值的来源，以及 `boot-props` 实时启动属性快照。Release 构建不写文件，并在开机时清理该目录。

## 从源码构建

需要 JDK 21、Android SDK 与 NDK 29、Rust（stable，含 `aarch64-linux-android` 目标）以及 `cargo-ndk`。

```bash
git clone --recursive https://github.com/dhdhddjj994/oui.git
cd oui
./gradlew zipRelease zipDebug
```

ZIP 输出在 `out/`。Gradle 会调用 `cargo ndk` 交叉编译 `libcertgen.so`。也可以用 CI 构建：推送到 `main`，或运行 Actions > Build > Run workflow。

## 兼容性

| Root 管理器 | 状态 |
|---|---|
| KernelSU | 已测试，含 Action 按钮与生命周期脚本 |
| Magisk | 支持 |
| APatch | 支持 |

## 社区

<p align="center">
  <a href="https://t.me/superpowers9">
    <img src="https://img.shields.io/badge/SuperPowers_Telegram-Join-blue?style=for-the-badge&logo=telegram" alt="Telegram">
  </a>
</p>

## 致谢

- [JingMatrix](https://github.com/JingMatrix/TEESimulator)：最初的 TEESimulator 与拦截设计
- [ring](https://github.com/briansmith/ring)：Rust 密码库
- [fatalcoder524](https://github.com/fatalcoder524)：贡献与协作
- [huguangares](https://github.com/huguangares)：协作与测试

## 许可证

[GNU General Public License v3.0](LICENSE)
