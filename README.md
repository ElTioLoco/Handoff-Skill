# Handoff-Skill

Dieser Skill kann genutzt werden, um eine Session mit einem Coding-Agenten zusammenzufassen, bevor eine neue Session gestartet werden soll, da das Kontextfenster bereits zu voll ist (ca. 35% - 40%).

## Was macht der Skill?

Er schreibt eine kurze Übergabe-Notiz (den „Handoff“). Eine neue Session liest sie und arbeitet genau dort weiter, wo die alte aufgehört hat. In der Notiz steht nur, was **nirgendwo sonst steht**:

- der nächste Schritt
- was wirklich getestet ist und was nur geschrieben
- welche Entscheidungen getroffen wurden, und warum
- was ausprobiert wurde und **nicht** funktioniert hat

Code, Commits und Pull Requests stehen nicht drin, darauf verweist die Notiz nur.

---

## Einbinden in Claude Code

### Schritt 1: Skill-Ordner kopieren

Lade dieses Repo herunter (grüner Button **Code → Download ZIP**) und entpacke es. Kopiere dann den Ordner `handoff` in deinen Skill-Ordner:

| System | Skill-Ordner |
|---|---|
| Windows | `C:\Users\<DeinName>\.claude\skills\` |
| macOS / Linux | `~/.claude/skills/` |

Gibt es den Ordner `skills` noch nicht, leg ihn an. Am Ende muss die Datei hier liegen:

```
.claude/skills/handoff/SKILL.md
```

Alternativ per Terminal (macOS / Linux / Git Bash unter Windows):

```bash
git clone https://github.com/ElTioLoco/Handoff-Skill.git
mkdir -p ~/.claude/skills
cp -r Handoff-Skill/handoff ~/.claude/skills/
```

> Nur für ein einzelnes Projekt? Dann kopiere den Ordner stattdessen nach `<dein-projekt>/.claude/skills/`.

### Schritt 2: Claude Code neu starten

Beende Claude Code und starte es neu. Tippe dann `/`: In der Liste sollte jetzt **handoff** auftauchen. Wenn ja, hat alles geklappt.

### Schritt 3: Handoff schreiben

Wenn deine Session zu voll wird, tippe:

```
/handoff
```

Optional mit einem Hinweis, worum es als Nächstes gehen soll:

```
/handoff als Nächstes den Login-Bug fixen
```

Claude speichert die Notiz in deinem Projekt unter `.claude/handoffs/` und sagt dir den Dateinamen.

### Schritt 4: Neue Session starten

Tippe `/clear` (oder starte Claude Code neu) und schreibe:

```
Lies den neuesten Handoff in .claude/handoffs/ und mach weiter.
```

Damit du das nicht jedes Mal tippen musst, kannst du einmal in deine `CLAUDE.md` schreiben:

```markdown
## Handoffs
Lies vor jeder Arbeit die neueste Datei in `.claude/handoffs/`.
```

Fehlt dieser Hinweis noch, trägt der Skill ihn beim Handoff selbst ein.

---

## Andere Coding-Agenten

Der Skill ist eine einfache Textdatei mit Anweisungen (`handoff/SKILL.md`), also läuft er mit jedem Agenten:

- **Agent unterstützt Skills** (`SKILL.md`-Ordner): Kopiere den Ordner `handoff` in dessen Skill-Ordner. Wo der liegt und wie man Skills aufruft, steht in der Doku deines Agenten.
- **Agent unterstützt keine Skills:** Lege `SKILL.md` in dein Projekt und schreibe am Ende der Session:

  ```
  Lies handoff/SKILL.md und schreibe danach einen Handoff.
  ```

Den Handoff liest du in der neuen Session genauso wie oben in Schritt 4 ein.

---

## Gut zu wissen

- In Claude Code startet der Skill **nur**, wenn du `/handoff` tippst, nie von allein.
- Die Notiz enthält **keine Passwörter oder Schlüssel**, nur deren Namen.
- Soll die Notiz nicht in Git landen? Trag `.claude/handoffs/` in deine `.gitignore` ein.
