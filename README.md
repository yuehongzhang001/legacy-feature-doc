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

**After cloning, tell the skill where your legacy checkout lives.** `SKILL.md`
ships with a `<LEGACY_REPO>` placeholder instead of a hardcoded path — replace
it with the absolute path of your local FortiVoiceUC checkout:

```bash
sed -i '' 's#<LEGACY_REPO>#'"$HOME"'/git/linux/fortivoiceuc#g' \
  ~/.claude/skills/legacy-feature-doc/SKILL.md
```

If you skip this, the skill will ask you for the path before it investigates
anything.

Then invoke it with `/legacy-feature-doc`, or just ask Claude to investigate a
legacy feature — the skill triggers on requests like "调查旧项目" / "研究老代码"
/ "参考旧实现".

## Assumptions

- legacy repo path is whatever you substituted for `<LEGACY_REPO>` at install
  time (see above)
- output written to `doc/<feature>.md` in the current project

The generated doc itself never contains absolute paths — every citation is
written relative to the legacy repo root or the current project root.
