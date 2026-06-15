# 🍅 Pomodoro Timer — Fokus & Entspannung

Ein Pomodoro-Timer als reine Web-App (eine HTML-Datei, keine Installation, kein Build).
Funktioniert in jedem modernen Browser und offline.

## Funktionen

- **Pomodoro-Timer** mit Fokus-, kurzer und langer Pause, einstellbaren Dauern und Sessions bis zur langen Pause
- **Atemtechniken**: Box Breathing, 4-7-8, Kohärenz-Atmung, Beruhigung, Tiefenentspannung, Dreieck-Atmung, Energie, Wim-Hof-Stil — mit animiertem Atemkreis
- **Geführte Entspannung**: 5-4-3-2-1-Erdung, Progressive Muskelentspannung, Body-Scan — Schritt-für-Schritt mit Timing
- **Grafisch anpassbar**: 6 Design-Vorlagen (Midnight, Forest, Ocean, Sunset, Lavender, Hell) plus freie Farbwahl für Hintergrund, Akzente, Oberfläche und Atemfarbe
- **Statistiken**: abgeschlossene Sessions, Fokus-Minuten, Tages-Streak (lokal gespeichert)
- **Sounds & Benachrichtigungen**: Alarm am Ende, optionaler Tick, Browser-Benachrichtigungen
- **Tastenkürzel**: `Leertaste` Start/Pause · `R` Reset · `S` Einstellungen · `B` Atemübung · `1/2/3` Modus
- **PWA**: installierbar auf Desktop & Handy, läuft offline

## Lokal öffnen

Doppelklick auf `index.html` genügt. Für die volle PWA-/Offline-Funktion über einen lokalen Server starten:

```bash
cd ~/Documents/pomodoro
python3 -m http.server 8000
# dann im Browser: http://localhost:8000
```

## Veröffentlichen (GitHub Pages)

1. Repository auf GitHub anlegen und diese Dateien hochladen:
   `index.html`, `manifest.webmanifest`, `icon.svg`, `sw.js`, `README.md`
2. Im Repo: **Settings → Pages → Branch: `main` / `/ (root)` → Save**
3. Nach ein paar Minuten ist die App unter `https://<dein-name>.github.io/<repo>/` erreichbar.

## Dateien

| Datei | Zweck |
|-------|-------|
| `index.html` | Komplette App (HTML, CSS, JavaScript) |
| `manifest.webmanifest` | PWA-Metadaten (Name, Farben, Icon) |
| `icon.svg` | App-Icon |
| `sw.js` | Service Worker für Offline-Betrieb |
