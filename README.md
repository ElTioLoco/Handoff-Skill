# Handoff-Skill

Ein Skill für [Claude Code](https://claude.com/claude-code), der deine aktuelle Session in einer kurzen Übergabe-Notiz (dem „Handoff“) festhält. Eine neue Session liest diese Notiz und arbeitet genau dort weiter, wo du aufgehört hast.

## Wozu?

Ein Coding-Agent merkt sich nur, was in sein Kontextfenster passt. Wird das zu voll (ab etwa 35–40 %), arbeitet er schlechter. Dann lohnt sich eine neue Session. Die weiß aber nichts mehr von der alten.

Der Handoff schließt diese Lücke. Er hält fest, was **nirgendwo sonst steht**:

- Was ist der nächste Schritt?
- Was ist wirklich getestet, und was ist nur geschrieben?
- Welche Entscheidungen wurden getroffen, und warum?
- Was wurde ausprobiert und hat **nicht** funktioniert?

Code, Commits und Pull Requests stehen nicht drin. Die gibt es ja schon, der Handoff verweist nur darauf.

## Installation

Kopiere den Ordner `handoff` in deinen Skill-Ordner:

| System | Zielordner |
|---|---|
| macOS / Linux | `~/.claude/skills/` |
| Windows | `C:\Users\<DeinName>\.claude\skills\` |

Danach liegt die Datei unter `~/.claude/skills/handoff/SKILL.md`. Starte Claude Code neu, fertig.

Oder per Terminal (macOS / Linux / Git Bash):

```bash
git clone https://github.com/ElTioLoco/Handoff-Skill.git
mkdir -p ~/.claude/skills
cp -r Handoff-Skill/handoff ~/.claude/skills/
```

## Benutzung

**1. Alte Session beenden.** Tippe in Claude Code:

```
/handoff
```

Optional mit einem Hinweis, worum es als Nächstes gehen soll:

```
/handoff als Nächstes den Login-Bug fixen
```

Claude schreibt die Notiz nach `.claude/handoffs/JJJJ-MM-TT-HHmm-<thema>.md` in deinem Projekt.

**2. Neue Session starten** und schreiben:

```
Lies den neuesten Handoff in .claude/handoffs/ und mach weiter.
```

> **Tipp:** Damit du das nicht jedes Mal tippen musst, schreib einmal in deine `CLAUDE.md`:
>
> ```markdown
> ## Handoffs
> Lies vor jeder Arbeit die neueste Datei in `.claude/handoffs/`.
> ```
>
> Fehlt dieser Hinweis noch, trägt der Skill ihn beim Handoff selbst ein.

## Gut zu wissen

- Der Skill startet **nur**, wenn du `/handoff` tippst, nie von allein.
- Der Handoff enthält **keine Passwörter oder Schlüssel**, nur deren Namen.
- Soll die Notiz nicht in Git landen? Trag `.claude/handoffs/` in deine `.gitignore` ein.
