<p align="center"><a href="README.md">中文</a> · <a href="README.en.md">English</a></p>

# freefall-patches

Freefall(app bundle 内捆绑 brain Python 源码)的本地补丁仓库。2026-12-27 由 DSH 会话创建。

> 后续全部补丁与完整源码见 [freefall-src](https://github.com/yanlike20003-sketch/freefall-src)(分支 `transcript-log`,macOS 汇总见其中 [MAC-PATCHES.md](https://github.com/yanlike20003-sketch/freefall-src/blob/transcript-log/MAC-PATCHES.md));本仓库保留最早的 confirm_closes 补丁与重放记录。

## 为什么

Freefall 的 `rule_check` 把 `cmd+q` / `cmd+w` 等 close 组合键恒判 confirm:`confirmations = false` 只豁免其他确认,退出/关闭仍弹 Now 确认卡;无人点即超时 deny。

实测 20 个 run 全部死在确认卡(`steps=[]` 或单条 open + `Task stopped: command failed or denied`)。

## 补丁(confirm_closes)

| 文件 | 改动 |
|---|---|
| `freefall/safety/gate.py` | `SafetyGate.__init__` 增加 `confirm_closes: bool = True`;`ordered_verdict` 的 confirmations-off 分支 `if closes:` → `if closes and self.confirm_closes:`;末尾 `return v` 前新增 confirmations=True 路径的降级(allow,理由 `(confirm_closes off)`) |
| `freefall/config.py` | `Config` dataclass 增加 `confirm_closes: bool = True` 字段 |
| `freefall/server/dispatch.py` | `WireGate.__init__` 向 `super().__init__` 传 `confirm_closes=getattr(cfg, "confirm_closes", True)` |
| `config.toml` | `confirm_closes = false`(恢复原行为改 `true` 即可,不必回退代码) |
| `freefall-confirm-closes.patch` | 上述改动的重放记录(行号锚点) |

## 重放步骤(Freefall 升级覆盖 bundle 后)

1. 对新版 bundle 的 `Contents/Resources/brain/python/lib/python3.13/site-packages/freefall/` 重打三文件补丁;
2. **清空 `__pycache__`**:

   ```bash
   find <SP> -name __pycache__ -type d -exec rm -rf {} +
   ```

   bundle 自带预编译 pyc,不清则源码改动被忽略(本次踩过:旧 pyc 使补丁完全不生效);
3. 重启 Freefall,app 监督进程拉起新 brain;
4. `config.toml` 的开关行必须放在 `[base_urls]` 等 table 段**之前**,否则键掉进 table,报 `config 'base_urls' must be a table of strings`、brain 起不来。

## 验证(2026-12-27)

- drive 模式跑「退出夸克网盘」:steps 含 `press cmd+q ok=True`(hid-events)直接执行,全程无 Now 卡;夸克进程退出。
- 残留:该 run 模型 open/quit 循环烧满 10 turns 未发 done(`Stopped after 10 turns without finishing`)——模型质量问题(Qwen4 ngram 本地模型),与门控补丁无关;非 quit 类任务正常 done。

## 目录

- `freefall/` —— 打过补丁的完整 brain 源码(与升级后的新版整树 diff 即可看漂移)
- `freefall-confirm-closes.patch` —— 补丁重放记录
- `config.toml` —— `~/.config/freefall/config.toml` 参考副本
