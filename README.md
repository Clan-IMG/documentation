# Clan IMG – Wissen für Sunny

Dieses Repo ist das Grundwissen für **Sunny**, die KI-Assistentin im Auftragschat von Clan IMG.
Sunny nutzt es, um Fragen zum Clan, zu OPSUCHT und zum Ablauf eines Auftrags zu beantworten.

## So kommt das Wissen zu Sunny

- Es zählt **nur der Branch `main`**. Änderungen landen per Pull Request (z. B. von `beta`) auf `main`.
- Der Sync-Dienst (`api.clan-img.net`, Dienst `anythingllm-sync`) liest `main` alle 10 Minuten und
  überträgt jede Seite als eigenes Dokument in die Dify-Wissensdatenbank (`clanimg-<ordner>.md`).
  Geänderte Seiten werden aktualisiert, gelöschte Seiten auch in Dify gelöscht.
- Zusätzlich legt der Sync die aktuell buchbaren Dienste als `clanimg-dienste-aktuell.md` an.
- **Nicht** übertragen werden: `README.md`, `system-prompt/` (alter Prompt des früheren Bots „Zane“)
  und alles unter `archiv/`.

## Aufbau

| Ordner | Inhalt |
| --- | --- |
| `on-boarding/` | Wer ist Clan IMG, was bauen wir, was ist OPSUCHT, was ist ein Bauclan |
| `about-us/` | Gründung, Größe, Mitglied werden, Builder-Stufen |
| `quickstart/` | Auftrag auf clan-img.net anlegen, Wartezeit |
| `ablauf/` | Wie es nach der Anfrage weitergeht: Angebot, Bau, Abnahme, Rechnung |
| `immomarkt/` | Immomarkt |

## Schreibregeln (damit Sunny gute Antworten findet)

- Eine Seite = ein Thema. Jede Seite liegt als `page.mdx` in einem eigenen Ordner.
- Überschriften (`##`) als Frage formulieren, so wie Kund:innen fragen würden
  („Wie lange ist die Wartezeit?“). Darunter eine kurze, vollständige Antwort.
- Nur Fakten, die stimmen. Zahlen mit Stand angeben („Stand Mai 2026“).
- Links als ganze Adresse ausschreiben (https://…).
- Keine Passwörter, Schlüssel oder persönlichen Daten – alles hier kann Sunny an Kund:innen weitergeben.
