# Tailscale 异地调用家里 Magpie AI 网关 - 微信

> 一句话：家里 Mac mini 常开跑 Magpie，外出用 Tailscale 组虚拟局域网，客户机带网关密钥打 `http://<机器名>:3425/v1`，即可异地调用（也可塞进 Codex / Claude Code 等 Agent）。

## 上手顺序

1. **前置**：家中有一台常开机已部署 Magpie（本文接上一篇本地部署）。
2. **注册 Tailscale**：官网 Personal 套餐（设备数不限个人够用）→ 建 tailnet。
3. **装客户端并登录同一账号**
   - macOS：`brew install --cask tailscale-app`（或官网 GUI）
   - Linux：`curl -fsSL https://tailscale.com/install.sh | sh && sudo tailscale up` → 浏览器授权
4. **确认入网**：Admin Console → Machines 都出现；本机跑 `tailscale status` / `tailscale ip -4`。
5. **测连通**：`tailscale ping <机器名>`；MagicDNS 可用时 `ping <机器名>`。
6. **开放 Magpie**：网关页 → 局域网开放 → 添加网关密钥。
7. **客户机调用**：OpenAI 兼容客户端，`base_url=http://<机器名或100.x>:3425/v1`，`api_key=` 网关密钥；或把同一地址配进 Codex / Claude Code / Deepseek Harness。

## 拓扑（作者示例）

| 节点 | 角色 |
|---|---|
| Mac mini（家） | 常开；Magpie AI 网关 :3425 |
| MacBook Pro（随身/公司） | 客户机；Agent / 屏幕共享 |
| 云服务器 | 开发环境；只对私网开 SSH/端口 |
| 手机 / Grok Bot 等 | 也可进同一 tailnet |

目标：任意有网处都能通到家里 Magpie。

## 为什么用 Tailscale（作者对比）

| 方案 | 作者观点 |
|---|---|
| 公网 IP 直挂 Magpie | 最简单，但很多人没服务器经验 |
| FRP 经公网机暴露 | 多服务/高带宽贵；公网机被攻则连带暴露 |
| 传统整网 VPN | 个人几台设备杀鸡用牛刀，运维重 |
| **Tailscale 虚拟局域网** | 装客户端 + 同账号即可；运维轻，推荐个人用 |

## 可复制命令 / 代码

```bash
# macOS
brew install --cask tailscale-app

# Linux
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# 身份与地址
tailscale status
tailscale ip -4

# 连通
tailscale ping mac-mini
ping mac-mini
```

```bash
uv init magpie_ai_gateway
cd magpie_ai_gateway
uv add openai
```

```python
from openai import OpenAI

def main() -> None:
    client = OpenAI(
        base_url="http://mac-mini:3425/v1",  # 换成你的 Tailscale 机器名或 100.x
        api_key="[从 Magpie 复制的网关密钥]",
    )
    r = client.chat.completions.create(
        model="workbuddy/deepseek-v4.1-flash",
        messages=[{"role": "user", "content": "你是什么模型"}],
    )
    print(r.choices[0].message.content)
```

## 能力表

| 能力 | 说明 |
|---|---|
| 异地 HTTP 调 Magpie | Tailscale 同网 + 局域网开放 + 网关密钥 |
| MagicDNS | 较新 tailnet 默认开；可用机器名代替 IP |
| Agent 直连 | Magpie 多协议 → Codex / Claude Code / Deepseek Harness 等填 base_url |
| 手机进网 | 一并装 Tailscale，玩法更多 |
| 会话可追溯 | 远程调用会出现在家里 Magpie 会话详情 |

## 坑与注意

- **先通再调**：本质是「客户机 ↔ 网关机」必须网络可达；不通就别查 API。
- **密钥与局域网开关**：Magpie 要开「局域网开放」并单独建网关密钥；别把密钥写进公开仓。
- **机器名/IP**：示例 `mac-mini` 要换成 Machines 页实际名或 `tailscale ip -4` 的 100.x。
- **端口**：文中网关端口为 **3425**（`/v1`）。
- **模型名**：示例 `workbuddy/deepseek-v4.1-flash` 取决于你 Magpie 里已配的上游。
- **FRP/公网暴露**：作者明确不推荐个人高带宽/多服务场景（贵 + 攻击面）。
- **截图依赖**：Machines 列表、ping、Magpie 网关页以原文截图为准；本稿用 `[图片]` 占位。

## 适合谁

- 已在家内部署 Magpie，想出门/公司继续用
- 不想买公网机或维护 FRP/整网 VPN 的个人开发者
- 想把家里网关接到 Codex / Claude Code 等 Agent 的人

## 章节导航（原文）

1. 什么是 Tailscale  
2. 网络拓扑结构  
3. 为什么是 Tailscale（而不是裸暴露 / 重 VPN）  
4. 最小复现：三台进同一 tailnet（安装 → 身份地址 → 测连通）  
5. 把 Magpie 暴露给远程客户机（密钥 + Python 调用 + Agent）

## 外链

- Tailscale：https://tailscale.com/  
- Quickstart：https://tailscale.com/docs/how-to/quickstart  
- 原文：https://mp.weixin.qq.com/s/f_8NdreEACYjDWr7pVpigQ  
- 账号：编程进阶录（上一篇为本地部署 Magpie）
