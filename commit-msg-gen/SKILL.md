---
name: "commit-msg-gen"
description: "识别待提交的代码改动，统计产出，并生成符合 pref/fix + desc + version 三段式校验正则的提交描述。当用户说\"帮我写提交信息\"\"生成 commit message\"\"统计这次改动\"时使用。"
---

# 提交信息生成器 (commit-msg-gen)

识别 Git 待提交代码 → 统计分析 → 产出符合项目 commit-msg 校验规则的提交描述。

## 产出契约（必须严格遵守）

项目的 commit-msg 钩子使用如下正则校验提交信息，生成的内容**必须能通过它**：

```
^(?:(?:pref|fix)[:：][ \t]*.*?(?:[ \t]*[\r\n]*[ \t]*|$)(?:desc)[:：][ \t]*.*?(?:[ \t]*[\r\n]*[ \t]*|$)(?:version)[:：][ \t]*.*?|Merge .* into .*(?: from .*)?[\s\S]*)$
```

解码后，合法提交只有两种形态：

**形态 A —— 普通提交（三段式，字段顺序固定）：**

```
pref: <一句话标题>
desc: <一行详细描述>
version: <版本号>
```

硬性约束：

* 第一字段类型**只能是 `pref` 或 `fix`**。`feat`/`docs`/`chore` 等一律不合法。
  * `pref:` → 非缺陷类变更（新增功能、优化、重构、配置、文档等）。
  * `fix:`  → 缺陷修复。
* 字段顺序固定：`pref|fix` → `desc` → `version`，三者缺一不可。
* 冒号半角 `:` 或全角 `：` 均可，统一用半角。
* **每个字段的值都必须是单行**（正则中 `.` 不匹配换行）。标题、desc、version 内严禁出现换行。
* 字段之间用单个换行符分隔。

**形态 B —— 合并提交：** 形如 `Merge xxx into yyy` 的消息整条放行，**不要改写**。

## 执行步骤

### 1. 确认环境与改动范围

```bash
git rev-parse --is-inside-work-tree   # 确认在 git 仓库内
git diff --cached --stat              # 暂存区改动统计
```

* **默认只分析暂存区**（`git diff --cached`），最贴合实际要提交的内容。
* 若 `git diff --cached` 为空，则回退到工作区全部改动（`git diff`），并明确提示用户「暂存区为空，已基于工作区未暂存改动生成」。
* 若两者都为空，告知用户没有可提交的改动，停止。

### 2. 采集统计数据

```bash
git diff --cached --numstat           # 每个文件的 增行/删行/路径
git diff --cached --name-status       # 文件状态: A新增 M修改 D删除 R重命名
```

从中汇总：

* 改动文件总数、新增/修改/删除文件数。
* 总新增行数、总删除行数。
* 语言/类型分布（按扩展名归类，如 `.java/.ts/.vue/.go/.sql/.md`）。
* 主要改动集中的目录或模块。

### 3. 判定类型 pref 还是 fix

读取实际 diff 内容（`git diff --cached`，必要时限制行数避免过长）判断：

* diff 中出现修复缺陷的信号（如修正条件判断、空指针/越界处理、补丁回滚、`fix`/`bug`/`修复` 相关上下文）→ 用 `fix:`。
* 其余（新增能力、优化性能、重构、调整配置、补文档）→ 用 `pref:`。
* 拿不准时优先 `pref:`，并在回复中说明判断依据。

### 4. 探测 version

按顺序探测，取第一个命中的：

```bash
# Node
[ -f package.json ] && grep -m1 '"version"' package.json
# Maven
[ -f pom.xml ] && grep -m1 '<version>' pom.xml
# 通用版本文件
[ -f VERSION ] && cat VERSION
# Python
[ -f pyproject.toml ] && grep -m1 '^version' pyproject.toml
```

* 探测到 → 直接填入。
* 探测不到 → 用占位 `0.0.0` 并提示用户「未探测到版本号，已用 0.0.0 占位，请按需替换」，或询问用户当前版本。

### 5. 生成提交信息

* **标题（pref/fix 行）**：一句话概括本次改动的核心目的，单行，简洁。中文描述。
* **desc 行**：单行，融合统计信息。模板：
  `<改动要点>，涉及 N 个文件（+X/-Y 行），主要改动 <模块/语言>`
  注意全部压成一行，不能换行。
* **version 行**：第 4 步探测到的版本号。

输出示例：

```
pref: 新增用户登录接口与 JWT 鉴权
desc: 实现登录/登出与令牌刷新，涉及 3 个文件(+128/-12 行)，主要改动 service 层 Java 代码
version: 1.2.0
```

### 6. 自校验（关键，不可省略）

生成后，用上面的正则在本地校验一遍再交付：

```bash
python3 - << 'PY'
import re
pat = r'^(?:(?:pref|fix)[:：][ \t]*.*?(?:[ \t]*[\r\n]*[ \t]*|$)(?:desc)[:：][ \t]*.*?(?:[ \t]*[\r\n]*[ \t]*|$)(?:version)[:：][ \t]*.*?|Merge .* into .*(?: from .*)?[\s\S]*)$'
msg = """<把生成的提交信息粘到这里>"""
print("PASS" if re.match(pat, msg) else "FAIL")
PY
```

若 FAIL，最常见原因是某字段值里混入了换行——压成单行后重试。

### 7. 交付

* 把校验通过的提交信息用代码块呈现给用户。
* 提供可直接执行的命令，但**不要自动 commit**（提交是用户决定的动作），交由用户确认：

```bash
git commit -m "pref: ..." -m "desc: ..." -m "version: ..."
```

或写入临时文件再 `git commit -F <file>`，以确保多行格式准确。

## 注意事项

* 提交是否执行由用户决定，本 skill 只负责「识别 + 统计 + 生成 + 自校验」，绝不擅自 `git commit` / `git add` / `git push`。
* 不读取 `.env`、密钥等敏感文件内容用于描述。
* 全程中文回复。
