# Claude Code skills

Skills I wrote for my own AI-assisted product workflow while building [PrawoAI](https://prawo-ai.com), an AI legal research product for Polish lawyers. I use them daily with Claude Code.

| Skill | What it does |
|---|---|
| [`overfitting-prompt`](en/overfitting-prompt/SKILL.md) | Stops the agent from fixing the one failing case it sees. It must find the general mechanism behind the error, fix that, and keep the original case only as a regression test. Works for prompts, code, parsers, ranking, tests and config. |
| [`prawoai`](en/prawoai/SKILL.md) | Turns any plan, audit or recommendation into a decision document a busy product owner reads once and acts on: decision → now vs. after → benefits → trade-offs → steps. Built on first principles (try to delete the requirement first), evidence before verdicts, and plain language. |
| [`landing-pages`](en/landing-pages/SKILL.md) | Lessons from shipping 100+ landing pages: research demand before building, embed the real product instead of screenshots, copy that sells without revealing the mechanism, layouts that never repeat, verified proof content, static delivery that survives crawlers, and running several agents in parallel. |

Each skill is available in English (`en/`) and Polish (`pl/`).

## Install

Copy a skill folder into your project's `.claude/skills/` (or `~/.claude/skills/` for all projects):

```bash
cp -r en/overfitting-prompt ~/.claude/skills/
```

Claude Code loads it automatically when the task matches the description, or call it directly with `/overfitting-prompt`.

---

# Skille do Claude Code (PL)

Skille, które napisałem pod własny sposób pracy z AI przy budowie PrawoAI. Każdy jest po angielsku (`en/`) i po polsku (`pl/`).

- **`overfitting-prompt`** — agent nie naprawia jednego przypadku, tylko mechanizm, który go zepsuł.
- **`prawoai`** — plan, audyt albo rekomendacja jako dokument decyzyjny: decyzja → teraz i po zmianie → korzyści → tradeoffy → kroki.
- **`landing-pages`** — lekcje z ponad 100 landingów: research przed budową, prawdziwy produkt zamiast zrzutów, copy bez zdradzania mechanizmu, układy, które się nie powtarzają, statyczne serwowanie.

Instalacja: skopiuj folder skilla do `.claude/skills/` w projekcie albo do `~/.claude/skills/`.

## License

MIT — see [LICENSE](LICENSE).
