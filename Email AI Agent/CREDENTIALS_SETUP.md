# 🔑 Credentials Setup Guide

Vollständige Anleitung zum Einrichten aller benötigten Accounts, API-Keys und n8n-Credentials für den Email AI Agent.

---

## 1. OpenAI

### Account & API Key
| Schritt | Details |
|---|---|
| Account erstellen | [https://platform.openai.com/signup](https://platform.openai.com/signup) |
| API Key erstellen | [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys) → **+ Create new secret key** |

> ⚠️ Den API Key direkt nach der Erstellung kopieren – er wird nur einmal angezeigt.

### In n8n verbinden
- **Credential-Typ:** `OpenAI API`
- **Feld:** `API Key` → deinen Key einfügen
- **Wird verwendet in:**
  - Node `Message a model` (Email Agent)
  - Node `OpenAI Chat Model` (Invoice Process)

---

## 2. Google (Gmail + Google Drive)

Gmail und Google Drive teilen sich **denselben Google Cloud OAuth2-Client** – du erstellst die App einmal und richtest zwei separate n8n-Credentials ein.

### Account & OAuth2 Client erstellen
| Schritt | Details |
|---|---|
| Google Account | Bestehendes Google-Konto verwenden oder neu erstellen: [https://accounts.google.com](https://accounts.google.com) |
| Google Cloud Console öffnen | [https://console.cloud.google.com](https://console.cloud.google.com) |
| Neues Projekt erstellen | Oben links → Projekt auswählen → **Neues Projekt** |
| Gmail API aktivieren | [https://console.cloud.google.com/apis/library/gmail.googleapis.com](https://console.cloud.google.com/apis/library/gmail.googleapis.com) → **Aktivieren** |
| Google Drive API aktivieren | [https://console.cloud.google.com/apis/library/drive.googleapis.com](https://console.cloud.google.com/apis/library/drive.googleapis.com) → **Aktivieren** |
| OAuth-Zustimmungsbildschirm konfigurieren | **APIs & Dienste** → **OAuth-Zustimmungsbildschirm** → Extern → App-Name eintragen → Testnutzer hinzufügen (deine E-Mail) |
| OAuth2 Client ID erstellen | **APIs & Dienste** → **Anmeldedaten** → **+ Anmeldedaten erstellen** → **OAuth-Client-ID** → Typ: **Webanwendung** |
| Redirect URI eintragen | In n8n: **Settings** → **OAuth Redirect URL** kopieren und im Google Cloud Client als autorisierte Weiterleitungs-URI eintragen |

> 📋 Du erhältst eine **Client ID** und ein **Client Secret** – diese brauchst du für beide n8n-Credentials unten.

### In n8n verbinden – Gmail

- **Credential-Typ:** `Gmail OAuth2 API`
- **Felder:**
  - `Client ID` → aus Google Cloud Console
  - `Client Secret` → aus Google Cloud Console
- Auf **Connect** klicken → Google-Login durchführen → Gmail-Zugriff erlauben
- **Wird verwendet in:**
  - Node `Gmail Trigger` (Email Agent)

### In n8n verbinden – Google Drive

- **Credential-Typ:** `Google Drive OAuth2 API`
- **Felder:**
  - `Client ID` → gleiche Client ID wie Gmail
  - `Client Secret` → gleicher Client Secret wie Gmail
- Auf **Connect** klicken → Google-Login durchführen → Drive-Zugriff erlauben
- **Wird verwendet in:**
  - Node `Upload file` (Invoice Process)
  - Node `Share file` (Invoice Process)

---

## 3. Notion

### Account & Integration erstellen
| Schritt | Details |
|---|---|
| Account erstellen | [https://www.notion.so/signup](https://www.notion.so/signup) |
| Integration erstellen | [https://www.notion.so/my-integrations](https://www.notion.so/my-integrations) → **+ New integration** |
| Name vergeben | z.B. `n8n Invoice Agent` |
| Capabilities | `Read content`, `Update content`, `Insert content` aktivieren |
| Token kopieren | **Internal Integration Token** → beginnt mit `secret_...` |
| Datenbank freigeben | In Notion: Invoice-Datenbank öffnen → **···** (oben rechts) → **Add connections** → deine Integration auswählen |

### Notion Datenbank erstellen
Falls noch keine Invoice-Datenbank vorhanden ist, eine neue Full-Page-Datenbank anlegen mit diesen Properties:

| Property Name | Typ |
|---|---|
| `Invoice Number` | **Title** |
| `Name` | Text |
| `Currency` | Select |
| `Total Amount` | Number |
| `Date` | Date |
| `Status` | Status |
| `Invoice File` | URL |

### In n8n verbinden

- **Credential-Typ:** `Notion API`
- **Feld:** `Internal Integration Token` → `secret_...` einfügen
- **Wird verwendet in:**
  - Node `Create a database page` (Invoice Process)

---

## Übersicht: Alle Credentials auf einen Blick

| Credential in n8n | Typ | Externe Website | Nodes |
|---|---|---|---|
| `OpenAI account` | OpenAI API | platform.openai.com | `Message a model`, `OpenAI Chat Model` |
| `Gmail account` | Gmail OAuth2 API | console.cloud.google.com | `Gmail Trigger` |
| `Google Drive account` | Google Drive OAuth2 API | console.cloud.google.com | `Upload file`, `Share file` |
| `Notion account` | Notion API | notion.so/my-integrations | `Create a database page` |

---

## Reihenfolge der Einrichtung (empfohlen)

```
1. OpenAI API Key erstellen
2. Google Cloud Projekt + OAuth2 Client erstellen
3. Gmail API & Drive API aktivieren
4. Notion Integration erstellen + Datenbank freigeben
5. In n8n alle 4 Credentials anlegen
6. Invoice_Process importieren & Credentials zuweisen
7. Email_Agent importieren & Credentials zuweisen
8. Workflow-ID des Subworkflows im Call-Node aktualisieren
9. Beide Workflows aktivieren ✅
```
