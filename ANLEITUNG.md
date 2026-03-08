# ✦ Mail Assistant – Outlook Add-In

KI-gestützter E-Mail Assistent direkt in Outlook.

---

## 🚀 Einrichtung (einmalig, ca. 10 Minuten)

### Schritt 1: GitHub Repository erstellen

1. Gehe auf **github.com** und logge dich ein
2. Klicke oben rechts auf **"+"** → **"New repository"**
3. Name: `mail-assistant`
4. Setze es auf **Public**
5. Klicke **"Create repository"**

---

### Schritt 2: Dateien hochladen

Lade diese Dateien in dein Repository hoch:
- `taskpane.html`
- `commands.html`
- `manifest.xml`

Klicke im Repository auf **"Add file"** → **"Upload files"**

---

### Schritt 3: manifest.xml anpassen

Öffne `manifest.xml` im GitHub Editor und ersetze **alle** Vorkommen von:
```
DEIN-GITHUB-USERNAME
```
mit deinem echten GitHub-Benutzernamen (z.B. `sebastiank`).

---

### Schritt 4: GitHub Pages aktivieren

1. Im Repository auf **"Settings"** klicken
2. Links auf **"Pages"** klicken
3. Unter "Branch" → **"main"** auswählen → **Save**
4. Nach 1-2 Minuten ist die Seite live unter:
   `https://DEIN-USERNAME.github.io/mail-assistant/`

---

### Schritt 5: Add-In in Outlook installieren

**In Outlook Desktop (Windows):**
1. Öffne Outlook
2. Klicke oben auf **"Start"** → **"Add-Ins abrufen"** (oder "Get Add-ins")
3. Klicke unten links auf **"Meine Add-Ins"**
4. Klicke auf **"Benutzerdefiniertes Add-In hinzufügen"** → **"Aus URL hinzufügen"**
5. Gib ein: `https://DEIN-USERNAME.github.io/mail-assistant/manifest.xml`
6. Bestätigen

---

### ✅ Fertig!

Jetzt erscheint in Outlook beim Öffnen einer E-Mail oben in der Leiste der Button **"✦ Analysieren"**.

Klicke darauf → Die KI analysiert die Mail automatisch und zeigt:
- 🗑️ **Spam** → direkt in Junk verschieben
- ⏰ **Antwort nötig** → fertiger Antwort-Entwurf
- ✅ **Legitim** → kurze Zusammenfassung

---

## ❓ Probleme?

- Add-In lädt nicht: Warte 2-3 Min nach GitHub Pages Aktivierung
- Fehler bei Analyse: Internetverbindung prüfen
