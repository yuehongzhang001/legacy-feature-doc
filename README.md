# legacy-feature-doc

A [Claude Code](https://claude.com/claude-code) skill for investigating how a
feature works in the legacy FortiVoiceUC client (C++ core + Kotlin/Swift UI) and
writing an English reference doc for porting it to the Flutter project.

The doc it produces has two parts: a short, diagram-led explanation a human can
read in five minutes, followed by an exhaustive detail dump an AI can implement
from.

## Install

Copy into either location:

```bash
# per-project
git clone git@github.com:yuehongzhang001/legacy-feature-doc.git \
  .claude/skills/legacy-feature-doc

# or user-wide
git clone git@github.com:yuehongzhang001/legacy-feature-doc.git \
  ~/.claude/skills/legacy-feature-doc
```

Then invoke it with `/legacy-feature-doc`, or just ask Claude to investigate a
legacy feature — the skill triggers on requests like "调查旧项目" / "研究老代码"
/ "参考旧实现".

## Assumptions

The skill hardcodes paths for this environment:

- legacy repo at `/storage/build64/git/linux/fortivoiceuc`
- output written to `doc/<feature>.md` in the current project

Edit `SKILL.md` if your layout differs.
