# Dein Server in CrazyClient

Gestalte, wie dein Minecraft-Server in der Serverliste von CrazyClient aussieht: eigene Farben und ein Banner. Das ist kostenlos und für jeden Server offen.

## So geht es

1. Klick oben rechts auf **Fork**. Du bekommst eine eigene Kopie dieses Repos.
2. Leg in deiner Kopie den Ordner `server/dein-server/` an. Der Name darf a bis z, Ziffern und Bindestriche haben, 2 bis 32 Zeichen.
3. Leg darin die Datei `server.json` an:

```json
{
  "name": "Mein Server",
  "adressen": ["play.beispiel.de", "beispiel.de"],
  "farbe": "#ffc93c",
  "farbe2": "#7c3aed"
}
```

4. Wenn du ein Banner möchtest, leg `banner.png` in denselben Ordner.
5. Stell einen **Pull Request**. Wir schauen ihn an und nehmen ihn an oder lehnen ihn ab.

Nach dem Annehmen sehen alle mit CrazyClient deinen Server so, wenn er in ihrer Liste steht. Die Mod fügt niemandem Server hinzu.

## Die Angaben

| Feld | Was hinein muss |
|---|---|
| `name` | Name des Servers, höchstens 40 Zeichen |
| `adressen` | 1 bis 8 Adressen, unter denen man deinen Server erreicht. Einen anderen Port als 25565 hängst du mit Doppelpunkt an |
| `farbe`, `farbe2` | Rand und Farbverlauf, in der Form `#rrggbb` |
| `banner.png` | PNG, am besten 610×72. Höchstens 1024×128 und 512 KB, mindestens viermal so breit wie hoch. Kann weg |

## Regeln

- Reiche nur Server ein, die dir gehören oder für die du sprechen darfst.
- Nimm nur Bilder, die du nutzen darfst.
- Dein Design bleibt deins. Mit dem Einreichen erlaubst du uns, es in CrazyClient, auf unserer Website und in diesem Repo zu zeigen.
- Nichts Beleidigendes, nichts ab 18, keine Werbung für Betrug.
- Ein eigenes Design macht deinen Server nicht zum Partner. Die Labels „Partner“ und „Offiziell“ vergeben nur wir. Ein Feld `schild` in der `server.json` lehnen wir ab. Schreib so etwas auch nicht in dein Banner.
- Ein Pull Request ändert genau einen Server und sonst nichts.

## Abgelehnt?

Im Pull Request steht der Grund. Ändere deine Dateien und stell einen neuen Pull Request. Wer genau dasselbe noch einmal einreicht, wird von selbst wieder abgelehnt.

## Später etwas ändern oder löschen

Zum Ändern stellst du einen neuen Pull Request für denselben Ordner, am besten mit demselben GitHub-Konto. Zum Löschen schreib an admin@crazyde.de.

## Datenschutz

Pull Requests sind öffentlich. Unser Server speichert deinen GitHub-Namen, deine GitHub-Nummer und was du einreichst. Mehr steht in der [Datenschutzerklärung](https://client.crazydevelopment.de/datenschutz).

CrazyClient ist kein offizielles Minecraft-Produkt und nicht von Mojang oder Microsoft genehmigt oder mit ihnen verbunden.
