# Reisekosten teilen (Firebase + Firestore)

Ein einzelnes `index.html`, das eure Reisekosten in **Cloud Firestore** speichert.
Funktioniert auf iOS & Android im Browser.

## Start

- **Trip-ID** wählbar per URL: `?trip=MEIN-TRIP` (z. B. `?trip=kroatien-2025`)
- Im UI gibt es einen Button **„Link kopieren“**, der eine teilbare URL erzeugt.

## Deploy (Option A: GitHub Pages)

1. Neues Repository anlegen (z. B. `reisekosten`).
2. Diese Dateien ins Repo legen:
   - `index.html`
   - `.nojekyll`
3. Commit & Push.
4. In den Repo-Einstellungen: **Pages** aktivieren → Source: `Deploy from a branch` → Branch: `main` (oder `master`) → `/ (root)`.
5. Die Seite ist dann erreichbar unter `https://<dein-user>.github.io/<repo>/`.
6. Den Link mit `?trip=<ID>` an die Gruppe schicken.

## Deploy (Option B: Netlify)

1. Auf https://app.netlify.com einloggen (GitHub verbinden) und **New site from Git**.
2. Repo wählen, Build Command leer lassen, Publish directory: `/`.
3. Deploy. Danach die zugewiesene URL teilen (mit `?trip=<ID>`).

## Sicherheit (wichtige Firestore-Regeln)

Die Firebase-Konfiguration liegt bewusst im Client. **Sichert deshalb Firestore mit Regeln**,
damit nur die Trips bearbeitet/ausgelesen werden, die ihr erlaubt.

Beispiel-Regeln (Lesen erlaubt, Erstellen mit Feldvalidierung erlaubt, Update/Delete gesperrt – passt die Listen an eure Personen/Kategorien an):

```
// firestore.rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /trips/{tripId}/expenses/{docId} {
      allow read: if true;
      allow create: if request.resource.data.keys().hasAll(['payer','category','amountCents','timestamp']) &&
                     request.resource.data.amountCents is int &&
                     request.resource.data.amountCents > 0 &&
                     request.resource.data.payer in ['Valeri','Irina','Ricky','Andres','Isabel','Annika'] &&
                     request.resource.data.category in ['Vignetten','Tank','Maut','Frühstück'];
      allow update, delete: if false;
    }
  }
}
```

**Optional härter:** Nur bestimmte Trip-IDs erlauben oder Auth verlangen (z. B. anonyme Anmeldung).

## Firebase-Projekt

In `index.html` steht eure vorhandene Firebase-Konfiguration. Wenn ihr ein neues Projekt nutzt, die Config dort austauschen.

## Nutzung

- Öffnet `https://dein-host/index.html?trip=MEIN-TRIP`
- Oben „Ausgabe hinzufügen“ → Hinzufügen.
- Unten seht ihr Salden/Ausgleichszahlungen.
- Mit „Export (Backup)“ ladet ihr eine JSON-Sicherung herunter.
