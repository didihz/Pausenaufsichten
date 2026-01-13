# 📋 Pausenaufsichtsplan - Speichern in Google Drive

## Übersicht

Der Pausenaufsichtsplan ist eine Web-Anwendung, die es Lehrkräften ermöglicht, sich für Pausenaufsichten einzutragen. Die Daten werden derzeit im Browser gespeichert.

---

## ✅ Wie Kollegen ihre Eintragungen speichern können

### **Option 1: Export als Excel-Datei zu Google Drive** (EMPFOHLEN)

#### Schritt-für-Schritt Anleitung:

1. **Pausenaufsichtsplan öffnen**
   - Rufen Sie die Webseite `index.html` im Browser auf

2. **Admin-Ansicht öffnen**
   - Klicken Sie auf den orangefarbenen Button **"👤 Admin-Ansicht"**
   - Hier sehen Sie alle eingetragenen Aufsichten

3. **Excel-Datei exportieren**
   - Klicken Sie auf den grünen Button **"📊 Als Excel exportieren"**
   - Eine Datei `Pausenaufsichten.xlsx` wird heruntergeladen

4. **In Google Drive hochladen**
   - Öffnen Sie [Google Drive](https://drive.google.com)
   - Klicken Sie auf **"Neu"** → **"Datei hochladen"**
   - Wählen Sie die heruntergeladene `Pausenaufsichten.xlsx` aus

5. **Excel-Datei in Google Drive öffnen**
   - Die Datei wird nun in Google Drive gespeichert
   - Sie können sie mit **Google Sheets** öffnen und bearbeiten
   - Alle Kollegen mit Zugriff können die Datei einsehen

#### Was enthält die Excel-Datei?

Die exportierte Excel-Datei enthält mehrere Arbeitsblätter:

- **Übersicht**: Gesamtübersicht aller Aufsichten
- **Montag, Dienstag, Mittwoch, Donnerstag, Freitag**: Detailansicht pro Tag
- **Lehrer**: Übersicht aller Lehrer und ihrer Aufsichten

---

### **Option 2: Export als Text-Datei**

1. In der **Admin-Ansicht** auf **"📄 Als Text exportieren"** klicken
2. Die Datei `Pausenaufsichten.txt` wird heruntergeladen
3. Diese Datei kann ebenfalls in Google Drive hochgeladen werden

---

## 📱 Regelmäßiges Sichern der Daten

### **WICHTIG:**
Die Daten werden im Browser gespeichert. Wenn der Browser-Cache gelöscht wird oder ein anderer Browser verwendet wird, gehen die Daten verloren!

### **Empfohlenes Vorgehen:**

1. **Wöchentlicher Export**: Exportieren Sie die Daten jede Woche als Excel-Datei
2. **Google Drive Backup**: Laden Sie die Excel-Datei in einen gemeinsamen Google Drive Ordner
3. **Versionierung**: Benennen Sie die Datei z.B. `Pausenaufsichten_KW05_2026.xlsx`

---

## 🔄 Automatische Google Drive Integration (für Fortgeschrittene)

### Möglichkeit: Google Drive API Integration

Um die Daten **automatisch** in Google Drive zu speichern, müsste die Anwendung erweitert werden:

1. **Google Drive API einbinden**
   - Erfordert ein Google Cloud Projekt
   - OAuth 2.0 Authentifizierung
   - JavaScript-Code muss erweitert werden

2. **Vorteile:**
   - Daten werden automatisch synchronisiert
   - Zugriff von überall möglich
   - Kein manueller Export nötig

3. **Nachteile:**
   - Technisch anspruchsvoll
   - Erfordert Google-Konto-Login
   - Setup und Wartung notwendig

---

## 💡 Tipps für die gemeinsame Nutzung

### **Für Administratoren:**

1. **Gemeinsamen Ordner erstellen**
   - Erstellen Sie einen Google Drive Ordner "Pausenaufsichten 2026"
   - Geben Sie den Ordner für alle Kollegen frei

2. **Regelmäßige Exports**
   - Bestimmen Sie eine Person, die wöchentlich exportiert
   - Legen Sie einen festen Tag fest (z.B. Freitag)

3. **Backup-Strategie**
   - Behalten Sie alte Versionen
   - Nutzen Sie die Versionsverwaltung von Google Drive

### **Für Lehrkräfte:**

1. **Eintragungen vornehmen**
   - Öffnen Sie die Webseite
   - Geben Sie Ihr Kürzel ein (z.B. "ML")
   - Wählen Sie Ihre Unterrichtsstunden
   - Wählen Sie Ihre gewünschten Aufsichten

2. **Bestätigung**
   - Nach erfolgreicher Eintragung erscheint eine Bestätigung
   - Die Daten sind nun im Browser gespeichert

3. **Überprüfung**
   - In der Admin-Ansicht können Sie alle Eintragungen sehen
   - Überprüfen Sie, ob Ihre Aufsichten korrekt eingetragen sind

---

## ❓ Häufig gestellte Fragen (FAQ)

### **Wo werden meine Daten gespeichert?**
Die Daten werden im Browser-Speicher (Local Storage oder ähnlich) gespeichert. Ein Export sichert die Daten dauerhaft.

### **Können mehrere Personen gleichzeitig eintragen?**
Ja, aber jeder arbeitet mit seinen eigenen Browser-Daten. Erst durch den Export in Google Drive werden die Daten für alle sichtbar.

### **Was passiert, wenn ich den Browser-Cache lösche?**
Alle eingetragenen Aufsichten gehen verloren! Daher ist der regelmäßige Export wichtig.

### **Kann ich die Excel-Datei bearbeiten?**
Ja, die Excel-Datei kann in Google Sheets oder Excel geöffnet und bearbeitet werden.

### **Wie oft sollte ich exportieren?**
Mindestens einmal pro Woche, am besten nach jeder größeren Änderungsrunde.

---

## 🔧 Technische Details

### Aktuelle Speicherfunktion (Code-Zeilen 484-509):

```javascript
async function saveToStorage() {
    try {
        if (window.storage && typeof window.storage.set === 'function') {
            await window.storage.set('aufsicht-plaetze',
                JSON.stringify(state.availableSlots), true);
        }
    } catch (error) {
        console.log('Speichern nicht möglich');
    }
}
```

Die Daten werden als JSON-String im Browser gespeichert. Dies ist eine **lokale Speicherung**, keine Cloud-Speicherung.

---

## 📞 Support

Bei Fragen oder Problemen wenden Sie sich an den IT-Administrator Ihrer Schule.

---

**Stand:** Januar 2026
**Version:** 1.0
