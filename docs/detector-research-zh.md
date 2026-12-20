# 检测器对抗研究报告：Luna 对 Bootloader / Trickystore 类模块的检测原理与修复记录

> 版本：v1 ｜ 日期：2026-12-20
> 覆盖范围：CustomMyKeymint v1.3.5-243/244/245/246 差异分析、TEESimulator-RS（本仓库 oui）的漏洞定位与修复、王者荣耀坐标加密相关性调查。

## 摘要

目标：搞清楚 Luna（luna.safe.luna）这类环境检测软件如何在解锁 Bootloader 的设备上识别出 Trickystore / TEESimulator / OhMyKeymint 等密钥伪造模块，并把结论应用到本仓库（oui）。

核心结论：

1. CustomMyKeymint v1.3.5-246 修复的检测点是 **Java Parcel 非零对象存在标记语义**（bug 2），244 的“隔离进程归属”修复（bug 1）经实测与此无关。
2. 检测器的本质武器是**双平面做减法**：让同一应用的部分请求落到真实 TEE、部分落到伪造平面，再比较两份答案。任何“解析失败即放行”的路径都是逃逸口。
3. oui 一共发现并修复了四个相关问题（三个已合并保留，一个经用户决定移除），最终方案：检测器应用手动配置 `!`（纯软件密钥），普通应用保持默认。
4. 王者荣耀“坐标加密”与 keystore 平面的关联为弱信号，日志证明模块行为正常，主因在游戏风控的环境侧检测。

## 1. 背景

- 用户设备：解锁 Bootloader 的 Android 17 设备（Xiaomi），已 Root。
- 检测软件：Luna（闭源环境检测，检测 Root / Bootloader / 模拟器 / 硬件伪装 / Trickystore 类模块）。
- 被检测模块：CustomMyKeymint（OMK 系，纯软件 keystore）与 oui（TEESimulator-RS 系，真钥 + 证书换皮 / 软件密钥双模式）。
- 已知事实：CustomMyKeymint v1.3.5-243 被 Luna 识破，v1.3.5-246 通过；oui 修复前被 Luna 识破，修复并配置 `!` 后通过。

## 2. 检测原理

Luna 这类检测器对“Bootloader / 发现 Trickystore 或类似模块”的判定，本质是把两个证据平面做差：

- 真实平面：真 TEE 密钥、真实证书链、解锁的 RootOfTrust（deviceLocked=false、verifiedBootState=Unverified）、真实设备属性（ro.boot.vbmeta.digest 等）。
- 伪造平面：keybox 签名链、宣称已锁定的 RootOfTrust、被伪装过的启动属性。

触发判定的三类典型情形：

1. **请求逃逸**：伪造模块解析失败/未命中目标时静默放行，请求落到真实 keystore2 → 检测器拿到真链，解锁状态直接暴露。
2. **前后不一致**：同一密钥两次读取得到不同来源的答案（如 updateSubcomponent 前后），检测器对比后识破。
3. **属性与证书矛盾**：证书声称 locked/Verified，而系统属性仍是 orange/unlocked，或 vbmeta 摘要对不上。

因此对抗原则只有一条：**让每个应用看到的永远是单一、自洽的平面**，并对任何“非标准形状”的请求保持与真实框架一致的语义。

## 3. CustomMyKeymint 243 → 246 差异分析

### 3.1 提交范围

v1.3.5-243（fe712e2）到 v1.3.5-246（5d245cb）之间共 3 个提交：

| 构建 | 提交 | 内容 |
|---|---|---|
| 244 | 2c097d0 `fix(injector): route isolated callers by host application` | 隔离进程 / SDK 沙箱 / PCC 调用归属到宿主 App（bug 1 候选） |
| 245 | a91e8a0 `修复一些已知问题` | Tencent SOTER 伪装重写（246 已整体删除，净效果为零） |
| 246 | 5d245cb `feat: 精简功能并完善应用管理与RKP` | 移除 SOTER、RKP 增强、**修复 Java Parcel 非零对象标记导致的 OMK/System 路由分裂**（bug 2） |

### 3.2 排除法实验

- 实测 244（只含 bug 1 修复）：Luna 仍报错 → 排除“隔离进程归属”。
- 245 为 SOTER 改动且被 246 删除 → 排除。
- 结论：246 的修复 = Parcel 标记语义修复。

### 3.3 244 日志实证

用户提供的 CustomMyKeymint 244 注入器日志（injector.log）中，Luna 扫描窗口内出现 25 次：

```text
event=decision failed to parse IKeystoreService request code=0x2: UnexpectedNull
（0x2=getKeyEntry x18，0x3=updateSubcomponent x1，0x5=deleteKey x6）
```

每次解析失败后紧跟着真实后端的应答（328 字节错误回复），而相同的请求另一笔却被 OMK 正常回答（3756 字节合成回复）——同一应用的两笔请求分别落到 System 与 OMK 两个后端，即官方所称“OMK/System 路由分裂”。

根因：rsbinder 生成的 Rust 读取器只接受存在标记 == 1；Java `readTypedObject` 语义是**任何非零值都表示存在**。Luna 发送非标准非零标记（2、-1 等），243/244 解析失败后 `return false` 放行到真实后端。246 改为自行读取 i32 标记（0=空，其余=存在），并补了 1/2/-1/INT_MAX 的解析测试。

## 4. oui 的定位与修复

oui 是 Kotlin + Java Parcel 实现，OMK 246 的那行 Rust 修复没有字面对应物，因此按“逃逸口”逐一从设备日志定位。

| 提交 | 内容 | 依据 |
|---|---|---|
| b18a587 | 旧版（Android 10/11）keystore 路径中两处 `readInt() == 1` 改为 `!= 0`，对齐 Java 语义 | 与 OMK 246 相同的错误语义，oui 中仅有的字面对应物 |
| bd33778 | `updateSubcomponent` 后读回不再无条件跳过补丁：返回链仍带认证扩展时照常换皮 | Luna `_views2` 探针日志：post-getKeyEntry 无任何补丁记录，真 TEE 链原样返回 |
| 1d97472 | 开机把认证 bootHash/bootKey 镜像进 `ro.boot.vbmeta.digest` / `public_key_digest`，并新增 `boot-props` 诊断事件 | 属性平面与证书平面一致性（对齐 OMK 后续 vbmeta 镜像思路） |
| b0af14f（已按用户要求移除） | 内置检测器包名清单自动走软件密钥 | 曾实装，后决定由用户在 target.txt 手动加 `!` |

最终配置结论（已写入 README/README_ZH）：检测器应用（luna.safe.luna、com.eltavine.duckdetector 等）手动加 `!`，支付/银行/游戏类保持默认。

## 5. 王者荣耀坐标加密调查

### 5.1 现象与日志结论

游戏（com.tencent.tmgp.sgame）能正常运行，但环境风控触发坐标加密。其 keystore 流量多次抓包（teesim-uid-10290*.ndjson）结论：

- 所有请求均被正常拦截，链自洽返回，无异常、无逃逸。
- 同一别名 `key` 的多次 generateKey 因请求形状不同而分派到三种模式：
  - 带 challenge → PATCH（真钥 + 换皮链）
  - 无 challenge → PASSTHROUGH（直通真 TEE）
  - ATTEST_KEY（认证密钥请求）→ 强制 FORGE（软件密钥）
- 混合成因在游戏 SDK 自己发送了三种不同形状的请求，而非模块随机行为。

### 5.2 认证密钥为何必须软件生成

认证密钥用于给其它密钥签证书。若把它放进真 TEE（PATCH），一旦被用于 attestKey 流程：

- 真 TEE 用真钥签出的新钥证书链中间会夹着这把认证钥的**真实证书**（含解锁 RootOfTrust）→ 直接泄露；
- 若只换皮叶子而保留中间真证书 → 叶子签发者与中间证书主体不匹配，链验证失败；
- 若整链换成 keybox 链 → 游戏可凭读回时拿到的认证钥公钥发现签名者被掉包。

因此认证钥子系统必须整体落在软件平面，不可改为换皮。这是设计红线，不是缺陷。

### 5.3 结论

keystore 平面与坐标加密的关联是弱信号。游戏功能正常、模块应答自洽，坐标加密主因应在环境侧（root/hook 痕迹、挂载、设备指纹、内核特征）。建议按环境侧排查：模块排除法（仅留 Root + Denylist）→ 内核/指纹 → 最后才用 `!` 做 A/B。

## 6. 原则与后续

1. **单一自洽平面**：同一应用要么全真、要么全假，绝不允许同一会话内混搭来源。
2. **语义对齐**：任何 Parcel/协议解析必须与真实框架语义一致，解析失败不得静默放行。
3. **属性与证书同源**：属性伪装必须与证书宣称值来自同一套数据，开机早期完成镜像。
4. **可观测性**：debug 构建按 UID 落盘 NDJSON（含 boot-props 快照），检测器升级后一份日志即可重新定位，不用从零猜。

对闭源且持续更新的检测器没有数学意义上的一劳永逸；但守住上述原则 + 日志体系，新攻击面出现时修复成本可控。
