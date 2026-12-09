# Claude Code Toolkit

Die fünf Tools aus dem Reel „Want all five?“ – mit offiziellen Quellen und
Installationsbefehlen für den eigenen Rechner.

| Tool | Was es macht | Quelle |
|---|---|---|
| Claude Code Setup | Offizielles Anthropic-Plugin: analysiert ein Projekt und schlägt Hooks, Skills, MCP-Server und Subagents vor | [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| ClaudeMem | Plugin für dauerhaftes Gedächtnis über Sitzungen hinweg (lokale SQLite-/Vektor-Datenbank) | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) |
| Agent Reach | CLI, das Agenten Zugriff auf Web, YouTube, GitHub, RSS u. a. gibt | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) |
| Strix | KI-Agenten für Sicherheitstests (Pentesting) eigener Apps | [usestrix/strix](https://github.com/usestrix/strix) |
| Free LLM API | Liste kostenloser LLM-APIs (ursprünglich `cheahjs/free-llm-api-resources`, auf GitHub nicht mehr erreichbar) | Lokale Kopie: [docs/free-llm-api-resources.md](docs/free-llm-api-resources.md) |

## Plugins (automatisch in diesem Repo)

`.claude/settings.json` aktiviert **Claude Code Setup** und **ClaudeMem** für
dieses Projekt. Beim Öffnen des Repos in Claude Code das Vertrauen bestätigen;
die Plugins werden dann installiert. Manuell:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install claude-code-setup@claude-plugins-official
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

ClaudeMem braucht Node.js 20+ (Bun und uv installiert es bei Bedarf selbst).

## Kommandozeilen-Tools

```bash
# Agent Reach
pip install https://github.com/Panniantong/agent-reach/archive/main.zip
agent-reach install --env=auto
agent-reach doctor

# Strix (benötigt Docker und einen LLM-API-Schlüssel, z. B. STRIX_LLM / LLM_API_KEY)
pipx install strix-agent
docker pull ghcr.io/usestrix/strix-sandbox:1.4.2
export STRIX_LLM="anthropic/claude-sonnet-5-5"   # Anbieter/Modell
export LLM_API_KEY="..."
strix --target ./mein-projekt
```

**Wichtig:** Strix nur gegen eigene Apps oder mit ausdrücklicher Erlaubnis
einsetzen. Agent Reach nutzt teils inoffizielle Zugänge zu Plattformen – die
Nutzungsbedingungen der verbundenen Konten beachten.

## Cloud-Umgebung

Das Setup-Skript der Claude-Code-Cloud-Umgebung installiert Strix und Agent
Reach in jeder neuen Sitzung automatisch. Das Strix-Sandbox-Image muss pro
Sitzung mit `docker pull` geladen werden (Docker-Daemon vorher mit `dockerd`
starten).
