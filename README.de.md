<p align="center">
  <img src="Design/Export/png/VaultSearch-256.png" width="128" alt="VaultSearch-Symbol">
</p>

<h1 align="center">VaultSearch</h1>

<p align="center">
  Eine Mac-App, die deinen Obsidian-Vault schon beim Tippen durchsucht und exportiert, was sie findet.<br>
  <a href="https://studio.ileif.de/projekte/vaultsearch">Website</a> ·
  <a href="docs/benutzerhandbuch.md">Benutzerhandbuch</a> ·
  <a href="docs/automatisierung.md">Automatisierung</a> ·
  <a href="docs/development.md">Entwicklerhandbuch (Englisch)</a> ·
  <a href="README.md">English</a>
</p>

---

<p align="center">
  <img src="docs/images/de/main-window.png" width="820" alt="VaultSearch: links die Trefferliste, rechts die Vorschau mit hervorgehobenen Fundstellen">
</p>

VaultSearch liest die Markdown-Notizen eines [Obsidian](https://obsidian.md)-Vaults in ein lokales Verzeichnis ein und durchsucht sie sofort nach Text, Tag, Frontmatter-Eigenschaft oder Datum. Es ergänzt Obsidian, es ersetzt es nicht: Jeder Treffer öffnet sich mit einem Tastendruck in Obsidian. Deine Notizen verlassen deinen Mac nicht.

## Funktionen

- **Treffer beim Tippen.** Die Ergebnisse ändern sich mit jedem Buchstaben. Groß- und Kleinschreibung sowie Akzente spielen keine Rolle, und zu jedem Treffer steht die passende Textstelle.
- **Tags, Eigenschaften und Datum.** `tag:idee` findet auch verschachtelte Tags wie `projekt/idee`, sortiert nach Nähe. Gefiltert wird nach jeder Frontmatter-Eigenschaft (`status:aktiv`) oder nach Datum (`geändert:letzte 7 Tage`, `erstellt:diese Woche`).
- **UND / ODER.** Leerzeichen verbinden Begriffe; `ODER` trennt Alternativen, wie in Obsidian.
- **Vorschau mit Suchen.** Die Vorschau springt zur ersten Fundstelle und geht alle weiteren durch (⌘G / ⇧⌘G).
- **Export.**
  - Eine Trefferliste als Markdown-Notiz im Vault speichern, mit Links oder eingebetteten Notizen.
  - Einzelne Notizen oder Trefferlisten als PDF, Word, OpenDocument, RTF, HTML, EPUB oder Markdown exportieren.
  - Ist Pandoc installiert, wird es verwendet, sonst die Umwandlung, die macOS mitbringt. Vorlagen werden unterstützt.
- **Kurzbefehle, Spotlight, Siri und AppleScript.** Notizen in Kurzbefehlen finden, filtern und exportieren und die Kurzbefehle mit Siri starten, Notizen in Spotlight suchen oder VaultSearch mit AppleScript steuern.
- **Eine echte Mac-App.** Mit Seitenleiste und Suchfeld von macOS, Menüs mit Tastaturkurzbefehlen, einem Einstellungsfenster und Beschriftungen für VoiceOver. Die Oberfläche gibt es auf Deutsch und Englisch.

## Voraussetzungen

- macOS 27 oder neuer
- Ein Obsidian-Vault (jeder Ordner mit Markdown-Dateien geht)
- Optional, für mehr Exportformate und besseren Satz: [Pandoc](https://pandoc.org) und ein PDF-Programm, z. B. `brew install pandoc`

## Installation

VaultSearch wird aus dem Quellcode gebaut:

```sh
git clone https://github.com/iLeif-de/VaultSearch.git
cd VaultSearch
open VaultSearch.xcodeproj
```

**Signierung:** Kurzbefehle und Siri führen die Aktionen der App nur aus, wenn sie mit einem Entwicklerteam signiert ist. Eine Apple ID mit dem kostenlosen Personal Team in Xcode reicht. Lege dafür `Config/Signing.local.xcconfig` an (wird von Git ignoriert), mit deiner Team ID und einer eigenen Kennung:

```
DEVELOPMENT_TEAM = DEINETEAMID
VAULTSEARCH_BUNDLE_ID = de.deinname.VaultSearch
```

Die Kennung muss eine eigene sein, denn die vorgegebene ist schon von einem anderen Team registriert. Dann **Product ▸ Run** (⌘R) wählen, oder **Product ▸ Archive** für eine fertige Fassung. Dafür wird Xcode 27 oder neuer benötigt. Beim ersten Start wählst du deinen Vault-Ordner.

**Product ▸ Test** (⌘U) führt die Tests aus. Wer die App ohne eigene Notizen ausprobieren möchte, wählt den Beispiel-Vault in [`docs/demo-vault`](docs/demo-vault).

## Suche auf einen Blick

| Du tippst | VaultSearch findet |
|---|---|
| `budget besprechung` | Notizen, die beide Wörter enthalten |
| `"budget besprechung"` | genau diese Wortfolge |
| `budget ODER tag:finanzen` | das eine oder das andere |
| `tag:idee` | den Tag `idee`, dann `idee/…`, dann `…/idee` |
| `contenttag:idee` | `#idee`, `#projekt/idee` oder `[[idee]]` im Text |
| `status:aktiv` | Notizen, deren Frontmatter-Eigenschaft den Wert enthält |
| `erstellt:2025-04-28`, `erstellt:28.04.25` | an diesem Tag erstellte Notizen |
| `geändert:>=2025-04-01` | an oder nach diesem Tag geändert (auch `>`, `<=`, `<`) |
| `geändert:diese Woche`, `erstellt:letzte 30 Tage` | Zeitangaben relativ zu heute (englisch: `modified:this week`, `created:last 30 days`) |

Die vollständige Syntax steht im [Benutzerhandbuch](docs/benutzerhandbuch.md#suchsyntax) und in der App unter **Hilfe ▸ Suchsyntax**.

## Dokumentation

- [Benutzerhandbuch](docs/benutzerhandbuch.md): Bedienung, Suchsyntax, Export, Einstellungen, Fehlerbehebung
- [User Guide](docs/user-guide.md): dasselbe auf Englisch
- [VaultSearch automatisieren](docs/automatisierung.md) / [Automating VaultSearch](docs/automation.md): Siri, Kurzbefehle und AppleScript, mit Beispielen
- [Developer Guide](docs/development.md) (Englisch): Aufbau, Rundgang durch den Code, Übersetzungen, Symbole, Bauen

## Ohne Gewähr, ohne Support

Dies ist ein privates Hobbyprojekt, entstanden in meiner Freizeit. Es wird so bereitgestellt, wie es ist, ohne Gewähr und ohne Support: Ich sage weder Fehlerfreiheit noch Weiterentwicklung zu, und auch keine Antworten auf Fehlermeldungen oder Fragen. Die Nutzung erfolgt auf eigene Gefahr; sichere vorher deine Daten.

## Lizenz

VaultSearch steht unter der [MIT-Lizenz](LICENSE).

VaultSearch ist ein unabhängiges Projekt und steht in keiner Verbindung zu Obsidian.
