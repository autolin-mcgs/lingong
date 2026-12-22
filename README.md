# 昆仑通态 MCGS 全系列自动生成功能包 1.0

> **唯一官方主页**：`https://github.com/a409989824/lingong` —— 版本真源、Release 下载与 Issue 反馈均以此为准；视频简介、公众号、群公告一律只指向这里。国内访问不畅时可使用作者发布的镜像加速，但版本以本仓库为准。
> **作者 / 署名**：自动化林工 · 持续更新中 · 当前版本 1.0.1
> **目标**：把分散的 MCGS 各代产品 AI 工具链，收拢成**一个入口、一张路由表、一套验收纪律**，方便自己和学员/同行一起用。

## 版本更新日志

| 版本 | 日期 | 变更 |
|---|---|---|
| 1.0.1 | 2026-12-23 | 移除第三方通用 HMI 工具与 Node 运行时，仅聚焦昆仑通态四代产品（Pro / Stu / 嵌入版 / 通用版 6.2）；环境自检 20 项 OK；新增官方主页、反馈入口与可选匿名装机统计（默认关闭） |
| 1.0.0 | 2026-12-23 | 首版：整合 D 盘 8 条 MCGS 工具链，统一路由、能力矩阵、命令速查、分发指南与环境自检 |

## 反馈与版本跟进

- **提交 Issue**：在唯一官方主页提 Issue，请附「产品后缀（`.MCP` / `.MCS` / `.MCE` / `.MCG`）+ 控件名 + 报错原文 + `tools\check_env.cmd` 输出」，便于快速定位。
- **装机统计（可选、默认关闭）**：`tools\check_env.cmd` 支持匿名上报「功能包版本号 + 随机匿名装机 ID + 自检 OK/缺项数」，**不含 IP、用户名、变量名、工程路径或画面内容**。默认 OFF；需同时设置 `MCGS_TELEMETRY=1` 与 `MCGS_TELEMETRY_URL=<接收端点>`（或在 `tools\` 下放 `telemetry.on` 文件并配置 URL）才会发送；执行 `set MCGS_TELEMETRY=0` 或删除 `tools\telemetry.on` 即关闭。**未配置端点时不发出任何网络请求。**

---

## 一句话总览

**说清要哪个产品、什么画面，功能包自动选对工具链，生成能在对应原厂组态软件里打开、编译、仿真/下载的工程文件。**

本包是轻量「总控层」（不复制 D 盘几十 GB 的工具链与运行时），由 `SKILL.md`（智能体统一入口）、三份 reference 文档、一个环境自检脚本组成；依赖本机的 `D:\mcgs-tools` 工具链。分发给他人时，按 `references/分发与安装指南.md` 装好对应工具链即可。

---

## 成员清单（D 盘工具链全景）

### A. 自动生成主力（按产品分支）

| # | 工具 | 目标产品 / 后缀 | 版本 | 一键入口 | 从零生成画面 | 原厂验收 |
|---|---|---|---|---|---|---|
| 1 | **MCGS_File_Create** | MCGS Pro `.MCP` | V0.14.0 | `启动_MCGS_FileCreate.cmd` | ✅ 强项：NL/截图→spec、白纸原语合成、多页导航、变量/设备/脚本 | 三关（打开/编译/仿真下载） |
| 2 | **mcgspro-hmi + mcgs_ext** | MCGS Pro `.MCP` | v1.0.6 + 本地扩展 | `toolkit\mcgspro-hmi\mcgs.cmd` / `mcgs_ext.cmd` | ✅ 强项：JSON spec / HTML `data-mcgs` 标注、12 类原生 + 5 类复合构件 | `check official` / `--sim` |
| 3 | **mcgs-studio** | MCGS Pro `.MCP` | V1.1.1-wb | `启动_mcgs-studio.cmd` | ✅ 浏览器画布可视化新建/重设计，5 种分辨率底库 | 在 McgsPro 中编译运行 |
| 4 | **mcgs-screen-gen** | MCGS Pro `.MCP` | v1.0.0 | WorkBuddy Skill | ✅ 二进制级从零生成 0x5004/5008/5025/5027，故障排查 | 安全闸门 + 原厂 |
| 5 | **mcgs-engineering** | Stu `.MCS` / Pro `.MCP` | v2026.11.27 增量 | `eng-skill\skill\run.ps1` | ✅ `create` / `edit` + 离线/在线原生组态 | 原厂保存、检查、关闭重开 |
| 6 | **mcgsstu** | 教学版 3.5.3.9018 `.MCS` | 本地适配 | `启动_McgsStu工具.cmd` | ✅ 配合 `blank-stu` 外部底版生成带变量工程（实测 0 错 0 警） | McgsSetStu 组态检查 F4 |
| 7 | **mcgse** | 嵌入版 7.7 `.MCE` | 本地适配 | `启动_MCGS嵌入版工具.cmd` | ⚠️ spec 生成变量/面板/画面文本等长替换 + 跨代移植窗口 | McgsSetE 组态结果检查 F4 |
| 8 | **mcgs62** | 通用版 6.2 上位机 `.MCG` | 本地适配 | `启动_MCGS62.cmd` | ⚠️ 模板克隆 + Modbus 参数化 + 变量注入/改名；**不能从零造画面** | McgsSet 6.2 三关 |
### B. 配套资产与支撑

| 目录 | 作用 |
|---|---|
| `asset-library\` | 从 5 套优秀案例抽取的 **300 张 PNG 皮肤（5.9 MB）**、**5 套配色 token**、**31 条 3.3.6 原生母版**（已登记 catalog），可复跑构建脚本 |
| `backup\` | V0.12.0 完整备份、Stu 补丁（`objdata.py` + diff）、mcgspro-hmi v1.0.6 原版备份、升级记录 |
| `downloads\` | 安装包与技能包归档（mcgs-studio-main 等） |
| `py314e\` / `pwsh7\` | 便携 Python 3.14 / PowerShell 7 运行时 |
| `输入\` | 回归用 `.MCP` 输入样例 |
| `file-create\...\regression-v0.14\` | V0.14.0 回归工程与脚本（Pro 336 全原语、按钮变体、Stu 回归） |

---

## 能力边界速查（先看清再动手，避免白忙）

| 产品 | 从零画面 | 批量改变量/文本 | 设备/Modbus | 跨代移植 | 原厂验收 |
|---|---|---|---|---|---|
| Pro `.MCP` | ✅ 完整（三种路线） | ✅ 完整 | ✅ 点表 / S7 通道 / 驱动绑定 | — | ✅ `check official` / 模拟 / 三关 |
| Stu `.MCS` | ✅ 可用（blank-stu） | ✅ 变量、控件 | ⚠️ 有限 | — | ✅ McgsSetStu F4（0 错 0 警实测） |
| 嵌入版 `.MCE` | ❌ 不支持新增控件/布局 | ✅ 变量、面板、等长文本 | ✅ 等长设备节 | ✅ `.MCG → .MCE`（实测 157 变量 / 15 窗口 0 错 0 警） | ✅ McgsSetE F4（接管已打开实例） |
| 通用版 `.MCG` | ❌ 不支持从零设计画面 | ✅ 变量、等长 GBK 画面文本 | ✅ Modbus TCP 等长改写 | — | ⚠️ 需 McgsSet 6.2 人工三关 |

**等长约束**：6.2 / MCE 的设备节改写要求 IP 13 字节、寄存器 5 字节、GBK 新旧文本字节数相同；不符直接拒绝（fail-closed）。

---

## 三条最快上手路线

```bat
rem ① MCGS Pro：一句话需求 → 全新 .MCP
D:\mcgs-tools\启动_MCGS_FileCreate.cmd compile-intent --use-template 泵房 -o spec.json
D:\mcgs-tools\启动_MCGS_FileCreate.cmd check spec.json
D:\mcgs-tools\启动_MCGS_FileCreate.cmd build --template blank --spec spec.json -o out\泵房监控.mcp
D:\mcgs-tools\启动_MCGS_FileCreate.cmd verify out\泵房监控.mcp
D:\mcgs-tools\启动_MCGS_FileCreate.cmd audit out\泵房监控.mcp --spec spec.json
rem 最后用 McgsPro 打开 / 编译 / 仿真下载

rem ② McgsStu 教学版：生成 .MCS 并原厂检查
set MCGS_BASE_PACK=D:\mcgs-tools\mcgsstu\base_pack_stu.json
D:\mcgs-tools\启动_MCGS_FileCreate.cmd build --template blank-stu --spec spec.json -o out\教学工程.MCS
D:\mcgs-tools\启动_McgsStu工具.cmd open out\教学工程.MCS

rem ③ 嵌入版 7.7：spec 一键生成 / 6.2 老工程移植
D:\mcgs-tools\启动_MCGS嵌入版工具.cmd build --spec out\spec_demo.json -o out\新工程.MCE --force
D:\mcgs-tools\启动_MCGS嵌入版工具.cmd import-mcg --from "D:\MCGS\Samples\供水监测.mcg" -o out\移植.MCE
D:\mcgs-tools\启动_MCGS嵌入版工具.cmd check out\移植.MCE
```

更完整的命令见 [references/一键命令速查.md](references/一键命令速查.md)。

---

## 运行环境（本机已就绪）

- Windows 64 位；原厂软件 `D:\McgsPro`、`D:\McgsStu`、`D:\MCGSE`、`D:\MCGS` 各自安装。
- Python：`D:\mcgs-tools\file-create\...\ .venv`（3.13.14，供 File_Create / 6.2 / MCE / Stu 分支）；`D:\mcgs-tools\py314e\python.exe`（3.14，供 mcgspro-hmi / mcgs-studio）。
- 数据库：Microsoft Jet 4.0（32 位 PowerShell 5.1）或匹配位数的 ACE OLEDB 16.0 / 12.0。
- 用户环境变量 `MCGS_PYTHON` 已指向 `D:\mcgs-tools\py314e\python.exe`。
- 一键检查：在本包目录运行 `tools\check_env.cmd`（5 个启动脚本、两套 Python 运行时、4 个原厂目录）。

---

## 包内文件

```
mcgs-powerpack-1.0/
  SKILL.md                          智能体统一入口与产品路由
  README.md                         本总览（人读）
  references/
    工具链能力矩阵.md                 9 条工具链逐一对比、版本、路径、边界、来源
    一键命令速查.md                   按场景整理的可复制命令
    分发与安装指南.md                 发给别人时怎么装、怎么改路径
  tools/
    check_env.cmd                    环境自检（纯 ASCII，输出现状报告）
```

---

## 许可与署名

本功能包 1.0 的**编排文档与路由规则**可自由分享、修改，欢迎保留「自动化林工 · MCGS 全系列功能包 1.0」署名。所调用的第三方工具链各有独立许可与版权，**以各工具包内 LICENSE / README 为准**，分发时请一并保留：

- `MCGS_File_Create`（V0.14.0）：移植并致谢 Babel36acl（GPL-3.0-or-later）、SuperWater925（MIT）等开源成果；
- `mcgspro-hmi`（taozhejun，MIT，核心模块以 `.pyc` 分发）+ 本机新增 `mcgs_ext` 扩展层；
- `mcgs-studio`（Ranchen，MIT）；
- `mcgs-engineering`（SuperWater925，MIT + 第三方许可）；
- `mcgs-screen-gen`（周戎龙 BOTHX，v1.0.0）；
- `mcgs62` / `mcgse` / `mcgsstu` 为本机适配工具；
昆仑通态、McgsPro、McgsStu、MCGSE 为各自权利人的产品名称，本包为第三方辅助工具集合，非昆仑通态官方产物。**任何自动生成结果，交付前一律过对应原厂软件的打开 / 编译 / 仿真或组态检查，并在目标设备上核对通信。**
