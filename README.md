# polish-skill

基于**《金字塔原理》**与**互联网高效工作沟通实战模式**构建的表达结构化重构 Agent Skill（支持 Claude Code / OpenAI Codex / Google Antigravity 等兼容 `SKILL.md` 的助手）。

> **核心理念**：不做单纯的“语气美化”，而是做**结构化重构 + 发送前检查**——让对方读完第一句就知道发生了什么、是否需要自己行动，读完正文就能低成本做决定或执行。

---

## 核心特性

1. **双核方法论融合**
   - **《金字塔原理》骨架**：结论先行、以上统下、归类分组（MECE）、逻辑递进（时间 / 结构 / 程度顺序），覆盖 **SCQA 四种序言变体**（`A-S-C` 开门见山、`S-C-Q-A` 标准式、`C-S-Q-A` 突出忧虑、`Q-S-C-A` 突出信心）、消灭“缺乏思想的总结句”，以及方案/复盘常用的 **R1–R2 问题界定框架**。
   - **互联网高效沟通规范**：基于一线工作群消息、周报与会议纪要提炼的通用公式（`结论/状态 → 依据 → 影响/风险 → 请求 → 下一步`）、**数据三要素**（对比对象 + 统计口径 + 显著性）、**请求四要素**（`@唯一 owner + 具体动作 + DDL + 阻塞/前提）、**风险四要素**（触发条件 + 影响范围 + 卡点 + 备选）及 **8 大高频反模式拦截**。

2. **场景 × 受众自动路由**
   - **8 类高频场景**：秒回轻量确认、普通工作消息、向上汇报与决策、风险升级、跨团队协调、周报与验收、会议纪要与变更广播、长文转群摘要。
   - **4 类受众适配**：上级/管理者、平级/协作方、下游/执行方、上游/依赖方。
   - **3 种执行模式**：默认直接重构、长文/汇报金字塔重构、诊断后重构（“看看哪里有问题、怎么改”）。

3. **防编造与发送前缺口检查**
   - 严禁替作者编造数字、统计口径、DDL、负责人或备选方案。
   - 关键决策信息缺失时，正文内联 `[待补: ...]` 占位，并在末尾附 1–3 行克制的 `⚠️ 发送前缺口提醒`；信息完整时直接交付可复制粘贴的正文。

---

## 快速安装

将本仓库克隆到任意兼容 `SKILL.md` 的 Agent Skill 目录即可使用：

### Claude Code / Codex / Antigravity（推荐统一安装到 `~/.agents/skills/`）

```bash
git clone https://github.com/markelotffam-sys/polish-skill.git ~/.agents/skills/polish
```

如同时使用多个客户端，可将 `~/.codex/skills/polish` 与 `~/.claude/skills/polish` 软链接/目录联接指向 `~/.agents/skills/polish`。

- **Windows PowerShell**：
  ```powershell
  git clone https://github.com/markelotffam-sys/polish-skill.git "$HOME\polish-skill"
  New-Item -ItemType Junction -Path "$HOME\.agents\skills\polish" -Target "$HOME\polish-skill"
  New-Item -ItemType Junction -Path "$HOME\.codex\skills\polish" -Target "$HOME\.agents\skills\polish"
  New-Item -ItemType Junction -Path "$HOME\.claude\skills\polish" -Target "$HOME\.agents\skills\polish"
  ```

---

## 使用方式

直接输入 `/polish` 加原始草稿，或用自然语言描述沟通目标：

- `/polish <零散消息或草稿>` — 默认直接重构为可发送正文
- `帮我改成向上汇报，请老板在 A/B 两个方案里拍板：<草稿>` — 自动切换金字塔 + A-S-C 开门见山结构
- `帮我看看这段周报/群通知哪里有问题、怎么改：<草稿>` — 触发“先诊断、后重构”模式

---

## 目录结构

```text
polish-skill/
├── SKILL.md                             # 核心路由、重构流程、防编造与输出边界
├── references/
│   ├── pyramid-principles.md            # 金字塔原理实战手册（4 原则 / SCQA / MECE / R1-R2）
│   ├── bytedance-templates.md           # 9 大场景模板、4 类受众适配、8 大反模式与发送前 6 问
│   └── examples.md                      # 12 组覆盖不同场景的 Before → After 改造案例
├── LICENSE                              # MIT License
└── README.md
```

---

## License

[MIT](LICENSE)
