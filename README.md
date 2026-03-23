# Email_AIAgent
This Email Agent recognizes the type of your email categories and has an automatization process to identify binary attachments turn it into strings and attach data files in Google Drive and Notion Database. 



# 📧 Email AI Agent – n8n Workflow

Automatisierter E-Mail-Agent, der eingehende E-Mails klassifiziert und Rechnungen (Invoices) automatisch in Google Drive und Notion ablegt.

---

## 🧩 Übersicht

Dieses Projekt besteht aus **zwei n8n-Workflows**, die zusammenarbeiten:

| Workflow | Datei | Funktion |
|---|---|---|
| **Email Agent** | `Email_Agent.json` | Hauptworkflow – liest E-Mails, klassifiziert sie per AI und leitet Rechnungen weiter |
| **Invoice Process** | `Invoice_Process.json` | Subworkflow – verarbeitet den PDF-Anhang, lädt ihn nach Google Drive hoch und erstellt einen Notion-Eintrag |

---

## 🔄 Workflow-Diagramm

### Email Agent (Hauptworkflow)

```
Gmail Trigger (every minute)
        │
        ├──────────────────────────────────────┐
        ▼                                      ▼
 Clean up fields                            Merge (Input 2)
        │                                      ▲
        ▼                                      │
 Message a model (GPT)             Check if email has attachment
   → Klassifiziert E-Mail                      ▲
        │                                      │
        ▼                                   [YES]
      Switch                                   │
   ┌────┴────┐                                 │
[invoice] [2fa] [other]           ─────────────┘
   │
   ▼
Check if email has attachment
   │ [YES]
   ▼
Merge (Input 1)
   │
   ▼
Extract from File (binary → base64)
   │
   ▼
Call 'Invoice Process' (Subworkflow)
```

### Invoice Process (Subworkflow)

```
Start (Trigger from Hauptworkflow)
        │
        ▼
     Decode (base64 → Binär-PDF)
        │
        ├─────────────────────────┐
        ▼                         ▼
Extract from File (PDF → Text)   Upload file (→ Google Drive)
        │                         │
        ▼                         ▼
 Information Extractor          Share file (öffentlicher Link)
   (GPT-4.1-mini extrahiert:    │
    Nummer, Betrag,             │
    Währung, Datum, Name)       │
        │                       │
        └────────┬──────────────┘
                 ▼
              Merge
                 │
                 ▼
     Create a database page (→ Notion Invoice DB)
```

---

## ✨ Features

- **Automatisches E-Mail-Polling** jede Minute via Gmail
- **KI-Klassifizierung** von E-Mails in drei Kategorien: `invoice`, `2fa`, `other`
- **PDF-Erkennung** – prüft, ob ein Anhang vorhanden ist
- **Automatische Dateikonvertierung** – Binär-PDF wird dekodiert und als Datei nutzbar gemacht
- **Google Drive Upload** – Rechnung wird automatisch gespeichert und ein öffentlicher Link erstellt
- **Notion-Datenbank** – Eintrag mit allen relevanten Rechnungsdaten (Nummer, Betrag, Währung, Datum, Status, Link)
- **KI-Extraktion** der Rechnungsdaten via GPT-4.1-mini

---

## 📋 Voraussetzungen

### Accounts & Services

- [n8n](https://n8n.io/) (Self-hosted oder Cloud)
- Gmail-Konto (für den Trigger)
- OpenAI API-Zugang (GPT-4.1-mini oder GPT-5.1)
- Google Drive-Konto
- Notion-Konto mit einer Datenbank

### Notion-Datenbank Struktur

Erstelle eine Notion-Datenbank mit folgenden Properties:

| Property | Typ |
|---|---|
| `Invoice Number` | Title |
| `Name` | Text (Seitentitel) |
| `Currency` | Select |
| `Total Amount` | Number |
| `Date` | Date |
| `Status` | Status |
| `Invoice File` | URL |

---

## 🚀 Installation & Setup

### Schritt 1: Workflows importieren

1. n8n öffnen → **Workflows** → **Import from file**
2. Zuerst `Invoice_Process.json` importieren (Subworkflow)
3. Dann `Email_Agent.json` importieren (Hauptworkflow)

### Schritt 2: Credentials einrichten

Folgende Credentials müssen in n8n eingerichtet und den Nodes zugewiesen werden:

#### Gmail OAuth2
1. n8n → **Credentials** → **New** → **Gmail OAuth2 API**
2. Google Cloud Console: OAuth 2.0 Client erstellen
3. Scopes: `https://www.googleapis.com/auth/gmail.readonly`
4. Credential dem **Gmail Trigger** Node zuweisen

#### OpenAI API
1. n8n → **Credentials** → **New** → **OpenAI API**
2. API Key von [platform.openai.com](https://platform.openai.com) eintragen
3. Credential den Nodes **Message a model** und **OpenAI Chat Model** zuweisen

#### Google Drive OAuth2
1. n8n → **Credentials** → **New** → **Google Drive OAuth2 API**
2. Gleicher Google Cloud OAuth Client wie Gmail (oder separater)
3. Scopes: `https://www.googleapis.com/auth/drive`
4. Credential den Nodes **Upload file** und **Share file** zuweisen

#### Notion API
1. Notion → **Settings** → **Integrations** → **New integration**
2. Integration-Token kopieren
3. n8n → **Credentials** → **New** → **Notion API** → Token einfügen
4. In Notion: Datenbank mit der Integration teilen (Share → Invite)
5. Credential dem Node **Create a database page** zuweisen

### Schritt 3: Workflow-IDs anpassen

Im **Email Agent** Workflow muss der Node `Call 'Invoice Process'` auf die korrekte Workflow-ID des importierten Subworkflows zeigen:

1. Node `Call 'Invoice Process'` öffnen
2. Workflow-ID des Subworkflows auswählen (erscheint in der Dropdown-Liste nach dem Import)

### Schritt 4: Notion Datenbank-ID eintragen

Im **Invoice Process** Workflow:

1. Node `Create a database page` öffnen
2. **Database** → Deine Notion-Datenbank aus der Liste auswählen

### Schritt 5: Workflows aktivieren

1. Zuerst `Invoice Process` aktivieren (Subworkflow)
2. Dann `Email Agent` aktivieren
3. ✅ Der Agent läuft nun und pollt jede Minute das Gmail-Postfach

---

## 🔧 Konfiguration

### E-Mail-Klassifizierung anpassen

Im Node **Message a model** kann der System-Prompt angepasst werden. Aktuell gibt es drei Kategorien:

```
1) invoice – E-Mails mit Rechnung oder Beleg
2) 2fa     – E-Mails mit 2FA-Codes oder Magic Links
3) others  – Alle anderen E-Mails
```

Weitere Kategorien können durch Erweiterung des Prompts und eines zusätzlichen Switch-Pfades hinzugefügt werden.

### Polling-Intervall ändern

Im **Gmail Trigger** Node → `Poll Times` → Intervall nach Bedarf anpassen (z.B. `every 5 minutes`).

### KI-Modell wechseln

- **Hauptworkflow**: Node `Message a model` → `gpt-5.1` kann durch jedes OpenAI-Modell ersetzt werden
- **Subworkflow**: Node `OpenAI Chat Model` → aktuell `gpt-4.1-mini`

---

## 📂 Dateistruktur

```
.
├── README.md
├── Email_Agent.json        # Hauptworkflow
└── Invoice_Process.json    # Subworkflow (Invoice Processing)
```

---

## ⚠️ Hinweise zur Sicherheit

- Die JSON-Dateien enthalten **keine** API-Keys oder OAuth-Tokens – diese werden ausschließlich in n8n Credentials gespeichert
- Die `instanceId` in den Dateien ist ein Platzhalter und hat keine sicherheitsrelevante Bedeutung
- Die Workflow-IDs sind nach dem Import in deiner eigenen n8n-Instanz anders – das ist normal

---

## 🐛 Troubleshooting

| Problem | Lösung |
|---|---|
| Gmail Trigger feuert nicht | Credentials prüfen, Gmail API in Google Cloud Console aktivieren |
| PDF wird nicht erkannt | Prüfe, ob `downloadAttachments: true` im Gmail Trigger gesetzt ist |
| Notion-Eintrag fehlt | Datenbank-ID prüfen, Integration muss mit DB geteilt sein |
| Google Drive Upload schlägt fehl | Drive API in Google Cloud Console aktivieren |
| Subworkflow nicht gefunden | Workflow-ID im `Call`-Node nach dem Import aktualisieren |

---

## 📄 Lizenz

MIT License – verwendbar und anpassbar.
