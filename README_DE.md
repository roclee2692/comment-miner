Deutsch | [中文](README.md) | [English](README_EN.md)

# CommentMiner – Tiefenanalyse von Videokommentaren

CommentMiner ist eine lokale Webanwendung mit Browser-Erweiterung für YouTube- und Bilibili-Kommentare. Die Pipeline besteht aus drei Stufen:

1. **Stage 0 – Regelbasierte Filterung:** entfernt unter anderem reine Emojis, sehr kurze Kommentare, Duplikate und offensichtlichen Spam.
2. **Stage 1 – LLM-Lektüre:** verarbeitet die gefilterten Kommentare stapelweise und schreibt ausgewählte Fundstücke in `gems.md`.
3. **Stage 2 – Bericht:** ein Denkmodell gruppiert und analysiert die Fundstücke und erzeugt einen Bericht in Chinesisch, Englisch oder Deutsch.

## Schnellstart

Voraussetzungen: Python 3.10+ und die Abhängigkeiten aus `requirements.txt`.

```bash
pip install -r requirements.txt
python server.py
```

Öffne anschließend [http://localhost:8000](http://localhost:8000). Für die CLI:

```bash
cp config.yaml.example config.yaml
python main.py "https://www.bilibili.com/video/BV1xxxxxxxxx"
python main.py "https://www.youtube.com/watch?v=VIDEO_ID"
```

Für YouTube ist ein YouTube-Data-API-v3-Schlüssel erforderlich. Bilibili funktioniert über die öffentlichen Schnittstellen; `SESSDATA` kann optional für mehr Stabilität gesetzt werden. Ollama kann als lokaler Modellanbieter genutzt werden. Weitere Konfigurationen stehen in [USAGE.md](USAGE.md).

## Browser-Erweiterung

Nach dem Start des lokalen Backends kann das gebaute Verzeichnis geladen werden:

- Chrome/Edge: Entwickler-Modus in `chrome://extensions` bzw. `edge://extensions` aktivieren und `extension-dist/chrome/` laden.
- Firefox: `about:debugging` öffnen und `extension-dist/firefox/manifest.json` temporär laden.
- Build: `python extension/build.py`.

Chrome und Edge bieten zusätzlich eine Seitenleiste; Firefox nutzt Popup und neuen Tab. Eine temporäre Firefox-Installation endet beim Neustart des Browsers.

## Datenumfang und Sicherheitsgrenzen

- Stage 2 analysiert `gems.md`, nicht automatisch den vollständigen Kommentarbereich. Der Bericht fasst die ausgewählten Fundstücke zusammen und ist keine vollständige Transkription oder unabhängig geprüfte Belegsammlung.
- Die Eingabegrenzen liegen ungefähr bei 80.000 Zeichen (Quick) bzw. 120.000 Zeichen (Deep), nicht bei Tokens. Bei längeren Dateien werden Anfang und Ende bevorzugt; der Mittelteil kann fehlen und bei Bedarf wird hart abgeschnitten. Prüfe Logs, `gems.md` und Bericht.
- `.user_config.json` kann API-Schlüssel, den YouTube-Schlüssel und Bilibili-`SESSDATA` enthalten. Diese Datei nicht committen oder ungeschützt veröffentlichen.
- `/api/saved-config` hat derzeit keine Authentifizierung und CORS ist weit geöffnet. Render/Docker eignet sich für persönliche oder kontrollierte Netzwerke. Für öffentliche Bereitstellung sind Authentifizierung, Zugriffskontrolle und sichere Secret-Verwaltung erforderlich.
- Es gibt keine eingebaute Mandantentrennung, Rechteverwaltung oder Audit-Protokollierung. Ein erfolgreicher Cloud-Deploy ist kein Nachweis für Produktionssicherheit.

- Die mitgelieferte Browser-Erweiterung darf standardmäßig nur das lokale Backend unter `localhost:8000` / `127.0.0.1:8000` aufrufen. Ein Render-Deploy kann die Weboberfläche bereitstellen, aber die Erweiterung verbindet sich nicht automatisch mit dem Cloud-Dienst. Für Hosting der Erweiterung müssen Origin und Build ausdrücklich angepasst werden.\n\n## Projektstruktur

Wichtige Einstiegspunkte sind `main.py` (CLI), `server.py` (FastAPI und SSE), `stage0_prefilter.py`, `stage1_llm_read.py`, `stage2_report.py`, `frontend/`, `extension/` und `extension-dist/`.

## Lizenz

[CC BY-NC 4.0](LICENSE) – private Nutzung, Änderung und Weitergabe sind erlaubt; kommerzielle Nutzung ist nicht erlaubt.

Erstellt von **Raelon**.
