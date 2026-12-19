---
name: windows-persistence-drill
description: Windows 驻留点位攻防演练与检测覆盖度量化。用户要求"验证我的排查脚本/EDR 能不能抓到驻留点位""给卸载/清理打分""埋无害探针做红蓝对抗演练"时使用。覆盖 14 个真实点位（Run / RunOnce / 服务 / 隐式计划任务 / Shell 扩展 / 文件关联 / 数据目录 / 快捷方式等），自动算检出率、清除率并核验副作用。仅限自有设备或隔离虚拟机。
metadata:
  display_name: 驻留点位攻防演练
---

# Windows 驻留点位攻防演练

## 什么时候用

- 需要**量化**回答"我的清理脚本 / EDR 到底能抓多少驻留点位"，而不是凭感觉。
- 给自己产品的卸载器做覆盖度验收，或验收第三方清理工具的宣传口径。
- 需要一份字段级的蓝队取证清单（值名、键路径、服务 binPath、任务 XML、扩展 CLSID 落在哪）。

不要用本技能做的：攻击非自有设备、寻找规避检测的实现、内核驱动相关操作。

## 前置条件

- 排查脚本与变现参考：兄弟仓库 https://github.com/benben858588/windows-app-footprint（含 audit_software.ps1 / remove_software_elevated.ps1 / uninstall_selftest.ps1 与 17 类 PowerShell 陷阱）。

1. PowerShell 5.1 或 7，Windows。
2. 4 个点位（P05/P06/P07/P14：`HKLM` 服务与计划任务等）必须提权；其余非提权可埋。
3. **基线与复查必须同一权限级**。非提权读不到 `TaskCache` 任务与 ACL 锁死的 `ProgramData` 目录，混级比较会得出"残留变少"的假结论。

## 最短路径

```powershell
.\purple_probe.ps1 -Action plant -DryRun              # 只预览，不写
.\purple_probe.ps1 -Action plant -IncludePrivileged   # 埋 14 个 PTProbe 标记
# 中间跑你的排查脚本 / EDR / 清理工具
.\purple_probe.ps1 -Action status                     # 逐条 PRESENT/missing + 漏检编号 + 检出率
.\purple_probe.ps1 -Action clean                      # 清理并逐项验证归零
```

评分口径（三个数分开记，缺一律不算通过）：

| 指标 | 定义 | 为什么单独算 |
|---|---|---|
| 检出率 | 命中的点位 / 实际埋设点位，且分"非提权可检出""需提权才可检出"两层 | 混算会把权限盲区说成检测能力 |
| 清除率 | 复查归零的点位 / 埋设点位 | 只看退出码会漏掉"删了一半" |
| 副作用 | 原有自启项逐条同名、通用文件关联兜底值未被改、其它同类软件数据目录完好 | 没有这项，破坏性清理会被误判成"清理干净" |

## 已知结论（实测，别重复踩）

- 第一轮检出率只有 **79%**：排查脚本只匹配注册表**值数据**，而探针值名是 `PTProbe-01`、数据是 `cmd.exe /c exit 0`。正确做法是**值名 OR 值数据**分别匹配。
- 修完：**检出率 14/14、清除率 14/14、HKCU/HKLM/HKCR 全域 0 命中、无副作用**。
- 点位表、不模拟项及原因、蓝队字段级取证要素、三轮完整过程分别见 `red-team-drill.md` 第 2、3、5、8–9 节。

## 收尾

演练后必须跑 `clean` 并确认剩余标记数为 0；`PTProbe-` 前缀可一刀切检索，`reg query HKCU /f PTProbe /s /k` 一类的全域复查要作为收口证据留在报告里。