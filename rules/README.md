# 分流规则引擎工作原理与使用指南 (Ruleset Engine Guide)

本项目采用「原子中间源 + 语法推断 + 自动聚合」的多平台规则管理架构。日常只需以纯文本维护 `rules/*.txt`，编译脚本会自动完成语法转换、父子后缀去重、主从汇聚与三端分发。

---

## 1. 架构与工作原理

```mermaid
flowchart TD
    subgraph Layer1["1. 原子中间源 (rules/*.txt 与子目录)"]
        ai["ai/ (OpenAI, Claude, Gemini, ...)"]
        social["social/ (Meta, Twitter, Telegram, Discord, Reddit, TikTok)"]
        streaming["streaming/ (YouTube, Netflix, Spotify, General, ...)"]
        game["game/ (Steam, General, ...)"]
        ms["microsoft/ (Microsoft, GitHub, OneDrive, ...)"]
        proxy["proxy.txt (通用代理域名)"]
        direct["wechat / appstore / supercell (直连白名单)"]
    end

    subgraph Layer2["2. 编译与装配引擎 (.github/scripts/build-rules.js)"]
        discover["目录自动发现 (Convention over Configuration)"]
        infer["语法推断 (Suffix / Keyword / Domain / CIDR)"]
        assembly["主从汇聚: proxy.lsr = 各非直连子规则 + proxy.txt"]
        dedup["重复项与父子域名后缀去重"]
    end

    subgraph Layer3["3. 客户端订阅产物"]
        loon["Loon (loon/*.lsr)"]
        qx["Quantumult X (quanX/rules/*.list)"]
        mihomo["Mihomo (mihomo/*.yaml)"]
    end

    Layer1 --> Layer2
    Layer2 --> Layer3
```

### 设计原则
1. **单一数据源 (SSOT)**：每个域名仅在一个原子源文件中维护，避免跨文件重复定义。
2. **主从自动汇聚**：`proxy` 全量代理规则在编译时自动汇聚所有非直连子规则与 `rules/proxy.txt`，同时在聚合产物中自动剔除已被上级 `DOMAIN-SUFFIX` 覆盖的子域名（原子子规则本身保持完整以便单独订阅）。
3. **直连白名单隔离**：首行声明 `# policy: direct` 的直连规则（如 `appstore.txt`、`social/wechat.txt`、`game/supercell.txt`）独立输出，不混入代理聚合规则。
4. **推荐规则订阅顺序**：客户端配置分流时，建议按 `streaming -> appstore -> proxy` 的先后顺序排列，使 Apple TV+（`tv.apple.com`）优先命中流媒体代理，App Store 及 iCloud Private Relay（`apple-relay.cloudflare.com`）命中直连，其余 `cloudflare.com` 流量由通用代理兜底。

---

## 2. 源文件书写规范 (`rules/*.txt`)

| 意图 | 编写格式 | 编译产物类型 | 示例 |
| :--- | :--- | :--- | :--- |
| **域名后缀匹配** | 直接写主域名或带点子域 | `DOMAIN-SUFFIX` / `host-suffix` | `google.com` |
| **关键词匹配** | 前缀 `keyword:` 或纯英文词 | `DOMAIN-KEYWORD` / `host-keyword` | `keyword: firefox` |
| **精准域名匹配** | 前缀 `exact:` 或 `full:` | `DOMAIN` / `host` | `exact: one.one.one.one` |
| **IPv4 网段** | 标准 CIDR 格式 | `IP-CIDR` / `ip-cidr` | `91.108.4.0/22` |
| **IPv6 网段** | 标准 IPv6 CIDR 格式 | `IP-CIDR6` / `ip6-cidr` | `2001:b28:f23d::/48` |
| **分类注释** | `#` 开头的简短英文标题 | 原样保留分类注释 | `# Development` |

> **注释规范 (English Only)**：`rules/*.txt` 内的注释统一使用纯英文（如 `# Tools`、`# Models`），不要混入中文注释。

---

## 3. 目录划分与日常维护

### 3.1 现有分类目录
- `rules/ai/`：`openai`、`claude`、`gemini`、`copilot`、`grok`、`perplexity`、`midjourney`、`tools`、`models`、`media`，自动聚合生成 `ai` 主规则。
- `rules/streaming/`：`youtube`、`netflix`、`spotify`、`music`、`podcast` 及综合流媒体 `general`（含 Apple TV+、Disney+、HBO Max、Prime Video、Hulu、Bahamut、Bilibili Intl 等），自动聚合生成 `streaming` 主规则。
- `rules/social/`：`meta`、`twitter`、`telegram`、`discord`、`reddit`、`tiktok`（以及直连规则 `wechat`），代理类自动聚合生成 `social` 主规则。
- `rules/game/`：`steam`、`nintendo`、`playstation`、`xbox`、`twitch`、`general`（以及直连规则 `supercell`），代理类自动聚合生成 `game` 主规则。
- `rules/microsoft/`：`microsoft`、`services`、`onedrive`、`github`，自动聚合生成 `microsoft` 主规则。
- `rules/proxy.txt`：未归入上述专有子目录的通用开发、云服务与工具代理域名。

### 3.2 新增直连白名单片段
新建 `rules/<name>.txt` 并在首行声明 `# policy: direct`：
```ini
# policy: direct
# Example Direct Ruleset
example.cn
```
编译脚本会将其输出为直连规则集，不会合入 `proxy` 聚合产物。

---

## 4. 编译与校验命令

```bash
# 全量重编译 Loon / Quantumult X / Mihomo 三端产物
node .github/scripts/build-rules.js

# 本地监听模式（保存 rules/*.txt 后自动重编译）
node .github/scripts/build-rules.js --watch

# 命令行追加规则
node .github/scripts/build-rules.js --add example.com --target proxy
node .github/scripts/build-rules.js --add-keyword example --target proxy

# 运行语法与沙盒校验
node .github/scripts/validate.js
```
