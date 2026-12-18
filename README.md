# code-review-skill

An evidence-first code review skill for Codex and Claude Code. It supports GitHub/GitLab PR links, raw diffs, code snippets, commits, module reviews, and issue analysis while prioritizing actionable findings over checklist noise.

[中文文档](#中文文档)

---

## Features

- **Auto-detects input type** — PR URL, diff, code snippet, commit range, or issue link
- **Issue analysis** — paste a GitHub/GitLab issue URL, get problem analysis and solution ideas
- **Evidence-first findings** — requires a reachable path, concrete impact, and precise location
- **Calibrated grading** — separates Critical/Major/Minor impact from confidence
- **Complete PR reports** — overview, motivation, core changes, technical approach, severity sections, verification, and verdict
- **Adaptive focused output** — concise for snippets and explicitly scoped reviews
- **Risk-based review depth** — selects requirements, implementation consistency, and system-impact checks by change semantics and affected contracts, not line count
- **Human decision boundaries** — validates technical facts independently and surfaces unresolved product, workflow, or API decisions for human judgment
- **Key methods for human review** — points reviewers to the exact branch that changes an outcome and explains what to check against the intended behavior
- **Existing-review assessment** — independently checks substantive AI/bot comments against the current PR head
- **GitHub & GitLab** — works with both platforms via `gh` and `glab` CLIs
- **Language-aware** — security checklist covers Go, Python, JS/TS, Rust, Java

## Installation

### Claude Code one-line install

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/googs1025/code-review-skill/main/scripts/install.sh)
```

### Codex install

```bash
git clone https://github.com/googs1025/code-review-skill.git \
  ~/.codex/skills/code-review-skill
```

### Manual install

```bash
git clone https://github.com/googs1025/code-review-skill.git \
  ~/.claude/skills/code-review-skill
chmod +x ~/.claude/skills/code-review-skill/scripts/*.sh
```

### Prerequisites

| Tool | Required | Purpose |
|------|----------|---------|
| Codex or [Claude Code](https://claude.ai/code) | ✅ Yes | Agent runtime |
| [gh CLI](https://cli.github.com) | For GitHub PRs and issues | Fetch PR/issue metadata and diff |
| [glab CLI](https://gitlab.com/gitlab-org/cli) | For GitLab MRs and issues | Fetch MR/issue metadata and diff |

**Platform compatibility**: macOS, Linux, WSL2. Native Windows (cmd/PowerShell) is not supported.

**Minimum versions**: gh >= 2.0, glab >= 1.22, git >= 2.20, bash >= 4.0.

Make sure you're authenticated:

```bash
gh auth login    # GitHub
glab auth login  # GitLab
```

## Usage

Codex can discover the skill automatically for review requests, or you can invoke `$code-review-skill` explicitly. In Claude Code, use `/code-review-skill`.

```
# Review a GitHub PR
/code-review-skill https://github.com/owner/repo/pull/123

# Review a GitLab MR
/code-review-skill https://gitlab.com/group/project/-/merge_requests/456

# Analyze a GitHub Issue
/code-review-skill https://github.com/owner/repo/issues/456

# Review a pasted diff or code snippet
/code-review-skill
```

### Example output

```
## Review 概览
- **变更类型**: Bug 修复
- **风险等级**: 中
- **变更摘要**: 修正 PD 配置中的镜像版本不一致
- **受影响模块**: deployment examples

## PR 主要工作

### 浅显版
部署示例中的 prefill 和 decode 需要使用兼容的协议版本，才能在模型推理时交接请求。

- **例子**：用户部署 PD 示例后发起一次推理。改动前，两端可能拉取不同版本的镜像，导致请求在交接时失败。改动后预期两端使用同一个已验证版本，请求能正常交接。

### 深度版
两端独立拉取镜像时，固定版本的一端可能与使用浮动 tag 的另一端使用不同协议。

### 核心变更
PR 计划将两端镜像固定到同一个已验证版本。

### 技术方案
统一配置中的镜像 tag。

## 人工必看方法
无。本次只改部署配置，需核对的镜像版本见下方 Major 问题。

## Critical Issues（必须解决才能合并）
✅ 无 Critical 问题

## Major Issues（强烈建议修复）

### [高置信度] PD YAML 中 prefill/decode 镜像版本不一致
- **位置**: `tensor-rt-pd.yaml:47` vs `:88`
- **证据**: prefill 固定 `:1.0.0`，decode 使用 `:latest`
- **场景** 常规用法。按示例启动服务即可进入这条路径，实际拉到不兼容版本的频率未知。
- **影响**: 两端可能运行不兼容协议版本
- **建议** 在示例配置里将两端固定到同一个已验证版本，从镜像选择处修复协议不匹配。

## Minor Issues（可选优化）
✅ 无 Minor 问题

## Verification
- 配置渲染测试：通过

## 总体评价
**结论**: REQUEST_CHANGES
```

## Update

```bash
cd ~/.claude/skills/code-review-skill && git pull
```

Or re-run the one-line installer.

## Uninstall

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/googs1025/code-review-skill/main/scripts/uninstall.sh)
```

Or manually:

```bash
rm -rf ~/.claude/skills/code-review-skill
```

This only removes the `code-review-skill` directory — other skills in `~/.claude/skills/` are not affected.

## File structure

```
code-review-skill/
├── SKILL.md                        # Skill prompt (loaded by Claude Code)
├── scripts/
│   ├── fetch_pr.sh                 # Fetch PR/MR metadata and diff
│   ├── fetch_issue.sh              # Fetch issue metadata and comments
│   ├── fetch_commits.sh            # Fetch commit history
│   ├── install.sh                  # One-command installer
│   └── uninstall.sh                # One-command uninstaller
├── references/
│   ├── code_review.md              # Detailed code review workflow
│   ├── issue_analysis.md           # Issue-specific analysis workflow
│   └── security_checklist.md       # Evidence-oriented security guide
└── tests/
    └── scripts_test.sh             # Fetch helper behavior tests
```

## How it works

1. The agent loads `SKILL.md` and routes the request by input type.
2. GitHub PR fetching also collects review summaries, inline threads, and general PR comments.
3. Existing AI/bot findings are independently classified as valid, fixed, partial, incorrect, or unverified against the current head.
4. Code reviews and issue analysis load separate references; security guidance loads only for security-sensitive paths.
5. Candidate findings are checked for reachability, concrete impact, change relevance, and confidence.
6. Full PR/MR reviews use a stable report structure; snippets and focused reviews stay concise.
7. Review depth follows change semantics and affected callers. Test-only changes usually receive local checks; shared behavior or contract changes trigger broader tracing even in a small diff.
8. Existing human decisions are reused. Unresolved business decisions that affect the verdict are listed separately from code findings; technical checks continue, with `COMMENT` when such decisions remain and no other established blocker exists.

## Contributing

Issues and PRs are welcome. If you want to add support for a new platform (Bitbucket, Gitea, etc.) or extend the security checklist for another language, please open an issue first.

**Local testing**:

```bash
# Test script robustness
bash scripts/fetch_pr.sh invalid-url          # Should show format error
bash scripts/fetch_issue.sh invalid-url        # Should show format error

# Test with a real PR (requires gh auth)
bash scripts/fetch_pr.sh https://github.com/owner/repo/pull/1

# Run local behavior tests
bash tests/scripts_test.sh

# Verify SKILL.md YAML frontmatter
head -10 SKILL.md
```

**Adding a new platform**: Create a new branch in `scripts/fetch_pr.sh` and `scripts/fetch_issue.sh` following the existing GitHub/GitLab pattern (CLI check, URL validation, metadata fetch, diff fetch).

## License

MIT

---

## 中文文档

一个面向 Codex 和 Claude Code 的证据优先代码审查 Skill。支持 GitHub/GitLab PR、diff、代码片段、commit、模块审查和 Issue 分析，强调可达路径、具体影响、置信度和简洁的合并建议。

审查按变更性质和影响范围选择需求正确性、实现一致性与系统影响的检查深度。纯测试通常局部检查；共享逻辑或契约变化即使只有一行，也需追踪相关影响。人决定需求、产品取舍、流程规则与接口契约，agent 验证技术事实及实现是否符合既定规则；关键业务决策缺失时单列“待人工确认”，并继续其他技术检查。

完整 PR/MR 报告会列出“人工必看方法”，帮助审查者直接定位影响结果的代码。下面的示例展示了没有发现缺陷时的复核重点。

> `orders/cancel.go:84` · `OrderService.Cancel` — 取消未发货订单时，退款从人工处理改为自动计算。普通订单全额退，预售订单只退尾款。请对照取消政策复核这条差异，分支选错会让买家少收退款或让商家退回本应保留的定金。

### 安装

**一键安装（推荐）：**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/googs1025/code-review-skill/main/scripts/install.sh)
```

**手动安装：**

```bash
git clone https://github.com/googs1025/code-review-skill.git \
  ~/.claude/skills/code-review-skill
chmod +x ~/.claude/skills/code-review-skill/scripts/*.sh
```

**前置依赖：**
- [Claude Code](https://claude.ai/code)
- GitHub PR/Issue 审查需安装 [gh CLI](https://cli.github.com) 并 `gh auth login`
- GitLab MR/Issue 审查需安装 [glab CLI](https://gitlab.com/gitlab-org/cli) 并 `glab auth login`

### 使用

```
# 审查 GitHub PR
/code-review-skill https://github.com/owner/repo/pull/123

# 审查 GitLab MR
/code-review-skill https://gitlab.com/group/project/-/merge_requests/456

# 分析 GitHub Issue
/code-review-skill https://github.com/owner/repo/issues/456

# 粘贴 diff 或代码片段直接分析
/code-review-skill
```

### 更新

```bash
cd ~/.claude/skills/code-review-skill && git pull
```

### 卸载

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/googs1025/code-review-skill/main/scripts/uninstall.sh)
```

或手动删除：

```bash
rm -rf ~/.claude/skills/code-review-skill
```

仅删除 `code-review-skill` 目录，不影响 `~/.claude/skills/` 下的其他 skill。
