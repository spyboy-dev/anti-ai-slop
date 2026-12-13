# Anti AI Slop

Removes AI-slop patterns from writing, code, UI, and marketing copy.

## Install

```sh
npx skills add spyboy-dev/anti-ai-slop
```

Manual install: clone this repo into your agent's skills directory.

Claude Code plugin:

```sh
/plugin marketplace add spyboy-dev/anti-ai-slop
/plugin install anti-ai-slop@anti-ai-slop
```

## Use

In an agent session:

> Check this file for AI slop and rewrite what fails.

The skill audits the file and scores the result out of 50. Below
35, it revises and rescores.

Without an agent, run the checker directly:

```sh
uvx --from git+https://github.com/spyboy-dev/anti-ai-slop anti-ai-slop-check <file>
```

From a clone, `python3 scripts/check_slop.py <file>` does the same.

Text files get pattern and measurement checks in English,
Spanish, or Chinese, reference and package checks (shape
offline; resolution and registry evidence with `--online`),
voice-profile and rewrite-delta reports, and a glossary check
(`--glossary`). Python files get a complexity scan; HTML and
CSS files get the UI scan. `check_slop.py --export-rules`
emits the rule pack as JSON, and `scripts/render_check.py`
checks a browser's computed styles at each shipped width.

## License

MIT.
