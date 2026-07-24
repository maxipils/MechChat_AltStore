# MeshChat für AltStore

Dieser Ordner ist direkt als GitHub-Pages-Repository vorbereitet. Er enthält die
unsigned Release-IPA von MeshChat 2.3. AltStore signiert die App bei der
Installation mit der Apple-ID des jeweiligen Nutzers.

## Inhalt

- `apps.json` – AltStore-Source
- `downloads/MeshChat-2.3.ipa` – signierbare Release-IPA
- `icon.png` – App-Icon (1024 × 1024 px)
- `screenshots/` – zwei iPhone-Screenshots
- `index.html` – einfache GitHub-Pages-Startseite

## GitHub Pages veröffentlichen

1. Erstelle auf GitHub ein öffentliches Repository namens `MechChat_AltStore`.
2. Kopiere den **Inhalt dieses Ordners** in die Wurzel des Repositorys.
3. Committe und pushe alle Dateien.
4. Öffne auf GitHub **Settings → Pages**.
5. Wähle unter **Build and deployment** die Option **Deploy from a branch**.
6. Wähle den Branch `main`, den Ordner `/(root)` und klicke auf **Save**.
7. Warte, bis GitHub Pages die Seite veröffentlicht hat.

Die URL der AltStore-Source lautet anschließend:

```text
https://maxipils.github.io/MechChat_AltStore/apps.json
```

## In AltStore installieren

### Über die Source

1. Installiere AltStore Classic und verbinde AltStore mit AltServer.
2. Öffne in AltStore **Sources**.
3. Tippe oben rechts auf `+`.
4. Füge die URL zu `apps.json` ein und bestätige.
5. Öffne die Source, wähle **MeshChat** und tippe auf **Install**.
6. Melde dich bei Bedarf mit deiner Apple-ID an. AltStore signiert die
   bereitgestellte unsigned IPA für dein Gerät.

### IPA direkt installieren

1. Übertrage `downloads/MeshChat-2.3.ipa` auf das iPhone.
2. Öffne AltStore und gehe zu **My Apps**.
3. Tippe auf `+` und wähle die IPA in der Dateien-App.

## MeshChat einrichten

1. Erstelle ein Supabase-Projekt.
2. Führe `supabase/setup.sql` aus dem MeshChat-Projekt im Supabase SQL Editor aus.
3. Trage in MeshChat die Project URL und den Publishable Key ein.
4. Hinterlege in Supabase als Redirect URL exakt
   `meshchat://reset-password`.

## Technische Daten

- Bundle Identifier: `at.maximilian.meshchat.altstore`
- Version: `2.3`
- Build: `1`
- Mindestversion: iOS/iPadOS 17.0
- Geräte: iPhone und iPad
- IPA-Signing: unsigned; Signierung erfolgt durch AltStore

Hinweis: Bei kostenlosen Apple-IDs müssen Apps normalerweise regelmäßig über
AltStore/AltServer erneuert werden.
