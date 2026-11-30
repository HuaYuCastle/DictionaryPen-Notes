# 双层权限模型：云控下发 + 用户配置的委托边界设计

> - 适用设备：有道词典笔 **RK3562 / Y02**（RK3562，Linux 5.10.160，glibc 2.36）
> - 文档版本：v1.0（2026-11-30）
> - 用途：设计一套「平台能远程管控、用户也能自己配」的权限模型，且**平台能控制用户到底能改什么**。
> - 口径：这是**设计文档**，不是已实现功能。文中的协议格式、合并算法已经过内部评审，但尚未在真机跑完整链路。实现状态会在每节标注。
> - 配套：拦截层实现见 [`permission-interception-architecture.md`](permission-interception-architecture.md)。

---

## 0. 结论速览（先看这页）

1. **核心矛盾**：平台要管控（安全底线）、用户要自主（体验）。解法不是二选一，而是**委托模型**——平台下发的不只是规则，还包括「哪些规则的决策权可以下放给用户」。

2. **三个权限级别**：`locked`（云控强制，用户不可见）、`delegated`（云控给默认值 + 用户可在范围内改）、`user_choice`（用户自主，但云控可审计）。**关键是 `delegated` 的 `user_range` 定义了用户能改的边界**。

3. **合并算法必须是硬下限**：云控 `deny` 永远优先，用户的任何配置都不能越过。这是整个模型的安全基石。

4. **同步模式**：HTTPS 直连，**开机拉一次 + 定时检查**（默认 6 小时），离线时**用最后一次有效配置且永不过期**。不做"过期降级 audit"——那会让设备在平台不知情的情况下失去强制力。

5. **签名链**：平台私钥签名，**公钥硬编码进 pm-guard**。root 要绕过必须逆向替换公钥并重编译，成本极高（但不是不可能）。

6. **防回滚**：每个策略包带单调递增 `version`，设备只接受 `version > current`。缓存**每次读取都要重新验签**，不能只在写入时验一次。

7. **UI 不能硬编码**：委托清单通过 procfs 暴露给 PM app，UI 动态生成。云控改了委托范围，UI 自动跟着变，不用发版。

8. **诚实边界**：这套设计防得住"用户误配置"和"伪造云控包"，防不住"已 root 的攻击者 patch pm-guard 换公钥"。需要 TEE/安全启动才能解决，本设备不具备。

---

## 1. 为什么需要双层

### 1.1 单层模型的两种失败

**只做云控（平台全权）**：

- 平台要枚举所有可能的使用场景，否则用户会遇到"我想允许但没权限"
- 每次策略调整都要走平台发版流程，响应慢
- 用户觉得"被监视"，抵触

**只做用户配置（用户全权）**：

- 安全底线守不住，用户可以关掉所有限制
- 企业/家长场景完全失效
- 平台无法做统一的合规审计

### 1.2 双层 + 委托

关键洞察：**"用户能控制什么"本身也应该是平台控制的。**

```
平台层（云控）        决定：哪些能力必须锁死、哪些可以下放、下放的默认值
       ↓ 下发
设备层（用户配置）    决定：在下放范围内，具体选什么
       ↓ 合并
最终策略             判定时用
```

这比 Android 的 Device Owner 模型更彻底：Android 的"委托"是粗粒度的（整个权限给不给），这里的 `user_range` 可以细到"只允许在 deny/allow/ask 之间选"。

---

## 2. 三个权限级别

### 2.1 定义

| 级别 | 用户可见 | 用户可改 | 云控可否收回 | 典型用途 |
|---|---|---|---|---|
| `locked` | ❌ 否（不出现在 UI） | ❌ 否 | — | 平台安全底线：`deny /oem`、`deny /etc` |
| `delegated` | ✅ 是 | ✅ 但仅在 `user_range` 内 | ✅ 是（下发新版本） | 摄像头、麦克风、网络 |
| `user_choice` | ✅ 是 | ✅ 完全自主 | ✅ 是（可改默认值） | 通知开关、主题 |

### 2.2 为什么需要 `locked`

有些规则**不应该让用户看到**。原因不是"怕用户改"，而是：

- 用户看到 `deny /oem` 会问"为什么我不能改系统文件"，解释成本高
- 隐藏比禁用更简洁（UI 上不出现，就没有"灰掉的开关"这种尴尬）

**但 `locked` 不是"偷偷摸摸"**：设备的用户协议里应该说明"系统级安全策略由平台统一管理"。

### 2.3 `delegated` 的 `user_range`

这是整个模型最核心的字段。

```json
"camera": {
  "default": "deny",
  "user_range": ["deny", "allow"]
}
```

含义：

- 平台默认 `deny`（保守）
- 用户可以在 `deny` 和 `allow` 之间选
- 用户**不能**选 `ask`（不在 range 里）

对比另一个例子：

```json
"network": {
  "default": "deny",
  "user_range": ["deny", "allow", "ask"]
}
```

- 用户三档都能选（包括"每次询问"）

**range 的价值**：平台可以精确控制"自由度"。某些高危能力只给两档（关/开），低危能力给三档（关/开/询问）。

### 2.4 `user_choice` 和 `delegated` 的区别

看起来很像，区别在**云控能否强制覆盖**：

- `delegated`：云控改了 `default`，用户没设置过的话立即跟随新默认值
- `user_choice`：用户设置过就永远优先于云控默认值（云控只能改默认值，不能改用户已选的）

**适用场景**：`user_choice` 给"纯体验类"配置（主题、通知），`delegated` 给"安全相关但可以商量"的配置（摄像头）。

---

## 3. 策略包格式

### 3.1 完整结构

```json
{
  "version": 42,
  "timestamp": 1795800000,
  "check_interval": 21600,
  "payload": {
    "locked": [
      "deny /oem @*",
      "deny /etc @*",
      "deny /proc/self/mem @*",
      "deny /dev/mem @*"
    ],
    "delegation": {
      "camera":      {"default": "deny",     "user_range": ["deny", "allow"]},
      "microphone":  {"default": "deny",     "user_range": ["deny", "allow"]},
      "network":     {"default": "deny",     "user_range": ["deny", "allow", "ask"]},
      "storage":     {"default": "own_only", "user_range": ["own_only", "shared"]},
      "exec":        {"default": "deny",     "user_range": ["deny", "allow"]}
    },
    "defaults": {
      "cross_app": "deny",
      "file_write": "own_only"
    }
  },
  "signature": "BASE64(ECDSA-SHA256(payload || version || timestamp || check_interval))"
}
```

**字段说明**：

| 字段 | 作用 | 注意 |
|---|---|---|
| `version` | 单调递增，防回滚 | 必须是**全局单调**，不能按通道各算 |
| `timestamp` | 签名内容的一部分，防篡改 | 不用于过期判断（见 §6） |
| `check_interval` | 下次检查间隔（秒） | **云控可配**，默认 6 小时 |
| `locked` | 硬规则，用户不可见 | 直接进内核策略 |
| `delegation` | 委托定义 | 见 §2 |
| `defaults` | 未在 delegation 中列出的项的默认值 | 兜底 |
| `signature` | 签名 | **覆盖 payload + version + timestamp + check_interval** |

### 3.2 签名为什么包含 `check_interval`

如果把 `check_interval` 排除在签名外，攻击者可以：

1. 截获合法策略包
2. 把 `check_interval` 改成极大值（比如 10 年）
3. 设备就再也不检查更新了

同理 `version` 和 `timestamp` 也必须在签名内——否则可以改版本号做回滚攻击。

**签名字符串的拼接方式必须在实现里固定**，不能用 JSON 序列化（字段顺序不固定）。建议：

```
待签名数据 = version + "\n" + timestamp + "\n" + check_interval + "\n" + 规范化JSON(payload)
```

---

## 4. 合并算法

### 4.1 判定流程

```
decision(app, resource, op):
    # 第 1 步：云控硬规则（最高优先级）
    if match(locked, app, resource, op):
        return DENY

    # 第 2 步：跨 app 隔离（硬兜底，不参与委托）
    if resource is "cross_app" and defaults.cross_app == "deny":
        return DENY

    # 第 3 步：委托项
    if resource in delegation:
        user_val = read_user_policy(app, resource)
        d = delegation[resource]

        if user_val is not None:
            if user_val in d.user_range:
                return user_val          # 用户值在范围内，采用
            else:
                log_warn("user value out of range, ignored")
                return d.default         # 越界，回退云控默认

        return d.default                 # 用户没设过，用默认

    # 第 4 步：未定义的资源
    if resource in defaults:
        return defaults[resource]

    return ALLOW                         # 默认放行（保守反面）
```

### 4.2 关键点：越界值要丢弃并告警

用户配置文件可能被手动编辑（root 可以随便改）。如果用户写了 `"camera": "always_allow_forever"` 这种不在 `user_range` 里的值：

- **不能采用**（否则绕过边界）
- **不能静默忽略**（否则用户以为设置生效了）
- **要记日志**，便于排查

```c
if (!value_in_range(user_val, d.user_range)) {
    pr_warn("[fs-audit] user value '%s' out of range for %s, fallback to '%s'\n",
            user_val, resource, d.default);
    return d.default;
}
```

### 4.3 为什么默认放行而不是默认拒绝

第 4 步的 `return ALLOW` 看起来和"安全"矛盾。理由：

- 这个函数只处理**委托项之外的资源**，而委托项已经覆盖了所有安全敏感能力
- 如果默认拒绝，任何**未在 schema 里定义的新资源**都会导致设备功能异常（比如固件升级引入了新 API）
- 保守的正确做法是：**新资源出现时，平台必须显式配置**，在配置之前按"不影响现有功能"处理

**但这有个前提**：委托 schema 必须覆盖完整。如果有遗漏，遗漏项就是漏洞。所以 schema 的完整性需要专门测试。

---

## 5. 签名链与密钥

### 5.1 密钥体系

| 密钥 | 存放位置 | 用途 | 防护强度 |
|---|---|---|---|
| 平台私钥 | 平台服务端（离线保管） | 签名策略包 | 取决于平台 |
| 平台公钥 | **编译进 pm-guard 二进制** | 验签 | 高（root 需逆向+重编译） |
| 设备私钥 | 设备首次启动生成，`/userdisk/pm/state/device.key` | 设备身份认证（可选） | 中（可被复制） |
| HTTPS 凭据 | 编译期注入或首次配网写入 | 平台 API 认证 | 中 |

### 5.2 为什么公钥硬编码，不用 amr 审核密钥

有两个选择：

1. **复用 amr 审核的签名体系**（trusted-apps 白名单用的那套）
2. **独立的云控密钥体系**

选 2。理由：

- **信任域隔离**：amr 审核密钥泄露 → 攻击者能签恶意 app；云控密钥泄露 → 攻击者能改权限策略。两个混在一起，一次泄露影响两个体系。
- **轮换独立**：换云控密钥不影响已发布的 app 签名。
- **权限分离**：签 app 的人和下发策略的人可能是不同角色。

**代价**：多一套密钥要管理。值得。

### 5.3 公钥怎么"硬编码"

不是存成字符串（那样 `strings` 就能看到，虽然看到也没用——公钥本来就是公开的），而是：

- 编译期以 `const unsigned char pubkey[]` 数组形式嵌入 `.rodata`
- 或者用 `__attribute__((section(".pm_pubkey")))` 单独放一段
- 关键是：**不能从可写文件加载**，否则 root 改个文件就能换公钥

```c
/* 编译期嵌入，运行时只读 */
static const unsigned char platform_pubkey[65] __attribute__((aligned(16))) = {
    0x04, /* 未压缩点前缀 */
    /* ... 64 字节 X/Y ... */
};
```

### 5.4 验签时机

```
消息到达
  ↓
解析 JSON
  ↓
提取 signature
  ↓
用内置公钥验签
  ├─ 失败 → 丢弃 + 上报告警，不应用
  ↓ 成功
版本检查：version > current_version ?
  ├─ 否 → 丢弃（防重放）
  ↓ 是
写入 /userdisk/pm/state/cloud-policy.json
  ↓
热更新到内核
```

**关键原则：先验签，后落盘。** 任何未签名的策略文件都不能生效，哪怕它已经在磁盘上（比如被 root 手动放进去的）。

### 5.5 每次读取都要重新验签

这是**防回滚攻击的关键**。

威胁场景：

1. 攻击者拿到一份**旧的、但签名合法**的策略包（version=10，限制较松）
2. 把 `/userdisk/pm/state/cloud-policy.json` 替换成这份旧包
3. 如果设备只在"写入时验签"，重启后直接加载，就会接受这份旧策略

**正确做法**：

```c
static int load_cached_policy(struct policy *out)
{
    read_file(POLICY_CACHE, buf, sizeof(buf));

    /* 每次读取都验签，不能信任磁盘上的内容 */
    if (verify_signature(buf) != 0) {
        log_error("cached policy signature invalid");
        return -1;
    }

    parse_json(buf, out);

    /* 版本必须比"已见过的最高版本"高 */
    if (out->version <= get_highest_seen_version()) {
        log_error("cached policy version %d <= highest %d, rollback detected",
                  out->version, get_highest_seen_version());
        return -1;
    }
    return 0;
}
```

**`highest_seen_version` 要存在哪？**

- 存在同一个文件里 → 可以被一起回滚
- 存在另一个文件 → 可以被分别回滚
- **正确做法**：存在**内核模块**里（不可写），或者存在硬件安全区（本设备没有）

**本设备的实际做法**：存在内核模块的静态变量里（重启丢失，但重启后第一次拉取会拿到最新版本）。这个方案的缺口是"重启 + 替换缓存"组合攻击，但成本已经很高了。

---

## 6. 同步机制

### 6.1 三个触发源

```
① 开机          拉一次全量（异步，不阻塞启动）
② 定时检查      每 check_interval 秒（默认 21600 = 6 小时）
③ 手动触发      用户点"检查更新"（可选）
```

**为什么不做"服务器主动推送"**：

- 词典笔大多在 NAT 后面，服务器连不进来
- 设备是电池供电，长连接耗电
- MQTT 长连接需要额外的基础设施

**代价**：紧急策略（比如"立刻封禁某个恶意 app"）最多延迟 6 小时才生效。

**缓解**：如果有紧急需求，可以：
- 缩短 `check_interval`（云控可配）
- 通过 OTA 通道附带策略更新
- 或者接受延迟（大多数场景不要求秒级）

### 6.2 开机流程（关键：不阻塞）

```
1. pm-guard 启动
2. 读本地缓存 → 验签 → 立即应用（不等网络）
3. 后台线程发起 HTTPS GET
4. 收到响应 → 验签 → 版本检查 → 写缓存 → 热更新 → ack
5. 网络失败 → 保持缓存策略，记录失败，等下次重试
```

**为什么第 2 步必须在第 3 步之前**：

设备开机时网络通常还没就绪（WiFi 要连、DHCP 要等）。如果等云端返回才生效：

- 断网设备**完全没有权限管控**（这是最危险的）
- 网络慢的设备开机要卡几十秒

**先用缓存，后台更新**是唯一正确的顺序。

### 6.3 定时检查的退避

```c
/* 连续失败时指数退避，避免耗电 */
int interval = base_interval;      /* 默认 6 小时 */
int fail_count = 0;

on_check_failed():
    fail_count++;
    interval = min(base_interval * (1 << min(fail_count, 4)), MAX_INTERVAL);
    /* 6h → 12h → 24h → 48h → 96h，上限 96h */

on_check_success():
    fail_count = 0;
    interval = base_interval;
```

**为什么要退避**：设备可能长期离线（放在抽屉里）。如果每 6 小时尝试一次网络，会持续唤醒 WiFi 模块，耗电明显。

### 6.4 离线策略：永不过期

| 场景 | 行为 |
|---|---|
| 从未收到过策略 | 用编译期默认（保守：audit 模式，全放行只记录） |
| 曾收到策略，当前离线 | **继续用最后一次有效策略，无时间限制** |
| 离线很久后重新联网 | 拉新版本，验签通过后热更新 |
| 收到新策略但验签失败 | 保留旧策略，告警上报 |

**为什么不做"过期降级 audit"**：

这个决策值得展开说，因为它是**和常见做法相反的**。

常见做法是：策略超过 `max_age`（比如 7 天）没用上新的，就降级到 audit（只记录不拦截），理由是"避免设备被过期策略锁死"。

**但这台设备的实际情况是**：词典笔不是常联网设备，可能几周才连一次 WiFi。如果 7 天就降级：

- 大部分时间设备处于"无强制力"状态
- 而且**平台不知道**（设备离线，无法上报"我已降级"）
- 攻击者只要让设备离线 7 天，就能绕过所有限制

**结论**：宁可一直用旧策略（可能不够新），也不能失去强制力。

**补偿措施**：审计上报里带 `last_sync_time` 和 `offline_duration`，平台能看到设备用了多久的旧策略。

---

## 7. 委托清单的动态 UI

### 7.1 问题

PM app 的权限设置界面要显示"用户可以配置哪些项"。如果硬编码：

```javascript
// 错误做法
const items = [
  { key: 'camera', label: '摄像头' },
  { key: 'microphone', label: '麦克风' },
];
```

云控改了 `delegation`（新增一项、删除一项、改 `user_range`），UI 不会变。要么发新版 app，要么用户看到过时的选项。

### 7.2 解法：procfs 暴露委托清单

```
/proc/fs_guard/delegated
```

输出格式（每行一项）：

```
camera deny deny,allow
microphone deny deny,allow
network deny deny,allow,ask
storage own_only own_only,shared
exec deny deny,allow
```

格式：`<资源名> <当前生效值> <可选值列表>`

PM app 读取后动态生成 UI：

```javascript
// 正确做法
const raw = fs.readFileSync('/proc/fs_guard/delegated', 'utf8');
const items = raw.trim().split('\n').map(line => {
  const [key, current, range] = line.split(' ');
  return {
    key,
    current,
    options: range.split(','),
  };
});
// 用 items 渲染 UI
```

### 7.3 为什么这很重要

**这是"云控控制用户能控制什么"的最后一环**。

如果没有动态 UI：

- 云控下发了新的委托范围，但用户看到的还是旧选项
- 用户选了不在新 range 里的值，会被后端丢弃（§4.2），体验很差

有了动态 UI，整个链路闭合：云控改 → 设备拉取 → procfs 更新 → UI 重绘。

---

## 8. 安全边界（诚实）

### 8.1 能防住的

| 攻击 | 防护机制 | 强度 |
|---|---|---|
| 用户改 `user-policy.json` 越权 | 边界校验，越界值丢弃 + 告警 | ✅ 强 |
| 伪造云控策略包 | ECDSA 签名验证，公钥硬编码 | ✅ 强（除非逆向） |
| 重放旧策略包 | 版本号单调递增 | ✅ 强 |
| 篡改 `check_interval` 让设备不更新 | `check_interval` 在签名范围内 | ✅ 强 |
| 替换缓存文件 | 每次读取重新验签 | ✅ 中（见 §5.5 的缺口） |
| 中间人篡改 HTTPS | CA 证书校验 | ✅ 强 |

### 8.2 防不住的

| 攻击 | 为什么防不住 | 需要什么才能防 |
|---|---|---|
| **root 逆向 pm-guard 换公钥** | root 可以反汇编、patch 二进制、重编译 | TEE / 安全启动 |
| **root 直接改内核策略** | root 可以写 `/proc/fs_guard/policy` | 内核模块签名强制 |
| **root patch 内核内存** | `CONFIG_STRICT_DEVMEM` 未开，`/dev/mem` 可写 | 开启 STRICT_DEVMEM + 安全启动 |
| **物理接触刷机** | 可以刷入改过的固件 | 安全启动 + 签名固件 |

**这张表必须给用户看**。任何声称"绝对防 root"的方案都是骗人的——设备已经 root 了，内核无法区分"你的 root"和"攻击者的 root"。

### 8.3 实际防护目标

这套系统的真实目标是：**防住"普通小程序越权"和"用户误配置"，把"恶意 root 攻击"的成本提高到需要专业逆向能力。**

对于消费级设备，这个强度是合理的。对于企业级场景（比如设备要防内部人员作弊），需要额外的硬件安全模块。

---

## 9. 实现状态与后续

### 9.1 已实现（真机验证）

- ✅ 内核策略接口（`/proc/fs_guard/policy`、`/proc/fs_guard/appctx`）
- ✅ 最长前缀匹配 + 跨 app 硬兜底
- ✅ 8 个 hook 的拦截能力
- ✅ pm-guard 的 install/uninstall 拦截

### 9.2 设计完成、未实现

- 🔲 HTTPS 客户端（mbedTLS 2.16.11 设备已有，需写代码）
- 🔲 签名验证（ECDSA-SHA256）
- 🔲 `/proc/fs_guard/delegated` 接口
- 🔲 合并算法（云控 + 用户配置）
- 🔲 版本管理 + 防回滚

### 9.3 待平台确认

| # | 事项 | 影响 |
|---|---|---|
| 1 | 平台 API 地址 / CA 证书 / 认证方式 | 阻塞 HTTPS 客户端实现 |
| 2 | API 路径是否用 `/api/v1/policy` 这套设计 | 需与平台对齐 |
| 3 | 设备身份用 MAC 是否可接受 | 如平台有 SN 体系需替换 |
| 4 | 签名算法用 ECDSA-SHA256 是否可接受 | mbedTLS 支持且公钥短 |
| 5 | `check_interval` 默认 6 小时是否合理 | 影响耗电和实时性 |
| 6 | 审计上报频率（每 100 条或每 5 分钟） | 影响流量和平台存储 |

### 9.4 实现建议顺序

1. **先做 `/proc/fs_guard/delegated`**（最简单，且能验证委托模型的数据流）
2. **再做合并算法**（纯用户态逻辑，可单元测试）
3. **然后做签名验证**（mbedTLS 集成，需要平台公钥）
4. **最后做 HTTPS 同步**（依赖平台 API）
5. **防回滚在签名验证之后立刻做**（安全关键，不能拖）

---

## 10. 设计原则总结

1. **委托比二选一更好**。平台要管控、用户要自主，用"控制下放范围"来调和。
2. **`user_range` 是核心**。它把"自由度"变成了可配置项。
3. **云控 deny 是硬下限**。任何用户配置都不能越过。
4. **越界值要丢弃 + 告警**，不能静默忽略。
5. **签名要覆盖所有可被利用的字段**（尤其是 `check_interval`）。
6. **公钥必须编译进二进制**，不能从可写文件加载。
7. **每次读缓存都要验签**。信任磁盘 = 给回滚攻击开门。
8. **开机先用缓存，后台再同步**。否则断网设备没有保护。
9. **离线永不过期**。降级 audit 是给攻击者送离线绕过窗口。
10. **UI 必须动态生成**。硬编码会让云控的委托变更失效。
11. **诚实标注防不住什么**。root 无法被防住，说清楚比吹嘘重要。

---

## 11. 和另外几篇的关系

| 文档 | 讲什么 |
|---|---|
| 本文 | **策略层**：云控和用户配置怎么分工、委托边界怎么算、同步怎么做 |
| [`permission-interception-architecture.md`](permission-interception-architecture.md) | **架构层**：三层怎么分工、四个面怎么拦 |
| [`rk3562-kernel/kernel-module-inline-hook.md`](../rk3562-kernel/kernel-module-inline-hook.md) | **实现层**：hook 怎么写、9 个坑 |
| `modular-build.md` | **工程层**：模块化编译 |
