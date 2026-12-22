---
name: mcgs-powerpack
display_name: 昆仑通态 MCGS 全系列自动生成功能包 1.0
description: 统一调度本机 D:\mcgs-tools 工具链，覆盖 MCGS Pro(.MCP)、McgsStu 教学版(.MCS)、MCGS 嵌入版 7.7(.MCE)、MCGS 通用版 6.2 上位机(.MCG) 的画面自动生成、工程编辑、跨代移植、变量/设备注入与原厂验收。当用户提出「生成/改画面/做触摸屏工程/做上位机/移植老工程/批量改变量或 IP/组态检查」等昆仑通态相关需求时使用本入口，按产品分支自动路由到合适工具链。
version: 1.0.1
author: 自动化林工
agent_created: true
---

# 昆仑通态 MCGS 全系列功能包 1.0 · 智能体统一入口

本包是**路由与纪律层**，不重复搬运 D 盘的大体积工具链。它的职责是：识别目标产品与任务类型 → 选出唯一最合适的工具链 → 给出可执行命令 → 按该产品对应的原厂软件验收。

- 本机工具链根目录：`D:\mcgs-tools`
- 详细能力矩阵：[references/工具链能力矩阵.md](references/工具链能力矩阵.md)
- 一键命令速查：[references/一键命令速查.md](references/一键命令速查.md)
- 分发与安装指南：[references/分发与安装指南.md](references/分发与安装指南.md)
- 环境自检：`tools\check_env.cmd`

---

## 一、产品分支路由表（先判产品，再选工具）

| 用户说的产品 / 文件后缀 | 原厂软件与安装目录 | 首选生成/编辑路线 | 一键入口 |
|---|---|---|---|
| **MCGS Pro 触摸屏** `.MCP`（3.3.6 / 3.5.x） | `D:\McgsPro` McgsSetPro.exe | 从零生成：`mcgs-file-create` V0.14.0；HTML 原型/标注：`mcgspro-hmi` v1.0.6；可视化画布：`mcgs-studio` V1.1.1-wb；已有工程离线/在线编辑：`mcgs-engineering` | `启动_MCGS_FileCreate.cmd`、`toolkit\mcgspro-hmi\mcgs.cmd`、`启动_mcgs-studio.cmd` |
| **McgsStu 教学版** `.MCS`（3.5.3.9018） | `D:\McgsStu` McgsSetStu.exe | `mcgs-file-create` + 外部底版 `blank-stu`；在线编辑用 `mcgs-engineering --family stu`；原厂验收用 `mcgsstu` | `启动_McgsStu工具.cmd` |
| **MCGS 嵌入版 7.7** `.MCE` | `D:\MCGSE` McgsSetE.exe | `mcgse` 的 `build --spec`、`import-mcg` 跨代移植、`check` 原厂 F4 | `启动_MCGS嵌入版工具.cmd` |
| **MCGS 通用版 6.2 上位机** `.MCG` | `D:\MCGS` McgsSet.exe | `mcgs62`：模板克隆 + Modbus 参数化 + 变量注入/改名 + 画面文本等长替换；**不支持从零造画面** | `启动_MCGS62.cmd` |

**严禁混用产品系列**：`.MCP` / `.MCS` 虽同为 Jet 4 数据库，但 McgsPro 打不开 `.MCS`（弹「产品系列不兼容」）；`.MCG` / `.MCE` 是 12 表同源的上一代格式；产物后缀必须与原厂软件一致。

---

## 二、按任务类型选工具（Pro 分支内部再分流）

| 需求 | 用什么 | 关键理由 |
|---|---|---|
| 一句话需求 / 截图 / PDF → 全新 `.MCP` | `mcgs-file-create` | `compile-intent` / `image-to-spec` → `check` → `build` → `verify` → `audit`，白纸原语合成，不依赖本机母版 |
| 带 `data-mcgs` 标注的 HTML 原型 → `.MCP` | `mcgspro-hmi` | `html2spec --build`，含 12 类原生控件 + `mcgs_ext` 复合构件（pie/clock_label/barcode/run_timer/scale_bar） |
| 想拖拉拽、边看边改 | `mcgs-studio` | 浏览器画布，内置 MCP 转换器，无需先开 McgsPro |
| 批量锁参数、改输入上下限、博途 DB 对账 | `mcgspro-hmi` 的 `field_ops` | `protect-params` / `set-limit` / `audit-s7-db` |
| 修改已打开工程里的控件/页面/动画/策略配方 | `mcgs-engineering` | 离线受限修改 + 在线原生组态（Stu / Pro），支持保存与同进程重开 |
| 排查「文件损坏」/ 二进制级控件模板 | `mcgs-screen-gen` | 直接读写 `WndUser.lbObjects`，带安全闸门 |
| 自动改 IP / 寄存器 / 通道 / 画面文案（老工程） | `mcgs62` / `mcgse` | 等长参数化改写 + GBK 长度前缀精确匹配，fail-closed |
| 把 6.2 `.MCG` 老工程转成嵌入版 `.MCE` | `mcgse import-mcg` | 同构窗口 blob 直接搬运，之后必须 `check` 由 McgsSetE 判定 |

---

## 三、标准工作流与验收纪律

1. **环境先自检**：`tools\check_env.cmd`，确认 Python 运行时、启动脚本、原厂软件路径在位。
2. **先备份、输入输出分路径**：任何写回都基于副本，输出用新文件名；组态软件锁文件期间覆盖同名文件会被内存旧状态冲掉。
3. **分层验证，不可跳级**：
   - Pro：`check spec → project → check audit → check official`（或 `--sim`），最后 **McgsPro 打开 / 编译 / 仿真下载三关**是唯一裁判；`mcgs-file-create` 用 `check → build → verify → audit → 组态三关`。
   - Stu：`build --template blank-stu → verify → 启动_McgsStu工具.cmd open <.MCS>`，以 McgsSetStu 组态检查 0 错误为准；`verify` 的 V14/V15 在 Stu 上因原生按钮 metadata +4B 恒 FAIL，属已知差异非损坏。
   - MCE：`build → verify → 启动_MCGS嵌入版工具.cmd check <.MCE>`，接管**已打开**的 McgsSetE 做 F4 并自动恢复原工程。
   - MCG 6.2：`inspect → modbus-plan → modbus-build → verify`，最后在 McgsSet 6.2 三关。
4. **fail-closed**：等长约束（6.2/MCE 的 IP 13B、寄存器 5B、GBK 文本字节数）不符直接拒绝，不静默截断；未取证字段不可改。
5. **原厂弹窗纪律**：组态检查结果弹窗必须按「确定」按钮结束；遇「是否保存/覆盖/另存」一律中止，不替用户决定；验收后恢复用户原工程。
6. **如实说明验证边界**：静态检查、原厂检查、本机模拟、现场通信是四个不同层级，不得互相替代；现场 Modbus TCP 与 PLC 点表需现场核对。

---

## 四、本机关键路径（分发给他人时按 `分发与安装指南.md` 替换）

```
D:\mcgs-tools\                                  工具链总根
  启动_MCGS_FileCreate.cmd                      Pro 脚手架
  启动_mcgs-studio.cmd                          Pro 可视化编辑器
  启动_McgsStu工具.cmd                          Stu 适配与验收
  启动_MCGS嵌入版工具.cmd                       嵌入版 7.7
  启动_MCGS62.cmd                               通用版 6.2
  file-create\MCGS_File_Create-main\            V0.14.0 正本 + .venv(Py3.13.14)
  toolkit\mcgspro-hmi\                          v1.0.6 + mcgs_ext 扩展层
  mcgs-studio-main\                             V1.1.1-wb
  mcgsstu\  mcgse\  mcgs62\                     三条产品分支实现
  asset-library\                                300 张 PNG 皮肤 / 5 套配色 / 31 条母版
  eng-skill\  backup\  downloads\               工程技能 / 备份 / 安装包
  py314e\  pwsh7\                               便携运行时
```
