# 诊断取证

复现不了的问题，先取日志，再改代码。

## 默认日志

- 主路径：`%LOCALAPPDATA%\QcClip\QcClipData\log\qcclip-<日期>.log`
- 目录不可写时回退到：`%LOCALAPPDATA%\QcClip\log-fallback\`

默认过滤器是 `off,QcClip=info`，`tracing::debug!` 不落盘。

## 带 debug 轨迹启动

```powershell
Get-Process QcClip -ErrorAction SilentlyContinue | Stop-Process
$env:RUST_LOG = 'QcClip=debug'
& 'E:\Github\QcClip\target\debug\QcClip.exe'
```

`RUST_LOG` 只对这一次进程有效，托盘启动的实例读不到；先关掉旧实例再启动。

## 拖拽相关的行

| 日志 | 含义 |
|---|---|
| `开始列表拖拽 source_id=…` | 拖拽真的开始；**没有这一行**说明按下没进入拖拽（合成输入常见） |
| `列表拖拽松手：… committed=false` | 松手时没解析到落点，问题在几何或状态层 |
| `列表拖拽松手：… committed=true` | 已提交；顺序没变就去查仓储层 |
| `列表排序失败：… CHECK constraint failed` | 写库被约束拒绝 |

## 轨迹常驻，不要靠重编取证

「加日志 → 复现 → 删日志 → 再改」每轮都丢证据。轨迹长期留在 `debug` 级别，需要时用上面的开关打开。
