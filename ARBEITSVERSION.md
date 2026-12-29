# Arbeitsversion, Stand 29.12.2026

Dieses Blatt zeigt, was im Repo brauchbar ist, was nicht stimmt und was als Nächstes zu tun ist. Der bisherige Inhalt stammt vom 16.04.2025.

**Zweck des Projekts:** Pflichten aus der KI-Verordnung (EU) 2024/1689 in Offenlegungselemente übersetzen, die Entwicklung und Prüfung gleichermaßen verstehen. Ein Offenlegungselement ist ein Nachweis mit fester Form, zum Beispiel ein Protokoll menschlicher Eingriffe.

Keine Rechtsberatung, keine Zertifizierung.

## Was vorhanden ist

| Teil | Stand |
|---|---|
| Liste der Elemente (`3_Disclosure_Model/Disclosure_Elements.md`) | sechs Elemente, DE-001 bis DE-006 |
| Ausgearbeitete Elemente (`disclosure_elements_sample.json` und `.md`) | drei: DE-004 bis DE-006 |
| Begriffstabelle Recht → Technik | drei Einträge |
| Auszug aus Anhang IV | nur Überschriften, kein Text |
| Vorlage für die Konformitätsbewertung | Gerüst |

## Was sich an der Rechtslage geändert hat

Die Verordnung (EU) 2026/1744 („Digital Omnibus“) ändert die KI-Verordnung und gilt seit 27.07.2026. Für dieses Projekt wichtig:

| Bereich | Gilt ab |
|---|---|
| Hochrisiko-Systeme nach Anhang III (eigenständige Systeme) | 02.12.2027 statt 02.08.2026 |
| Hochrisiko-Systeme nach Anhang I (Teil geregelter Produkte) | 02.08.2028 |
| Transparenzpflichten nach Art. 50 | 02.08.2026 |
| Kennzeichnung nach Art. 50 Abs. 2 bei Systemen, die vor dem 02.08.2026 auf dem Markt waren | 02.12.2026 |

Alle sechs Elemente betreffen Hochrisiko-Systeme. Die Transparenzpflichten nach Art. 50 gelten bereits, dazu gibt es hier noch kein Element.

Diese Angaben stammen aus Suchergebnissen und Fachbeiträgen. Der amtliche Text war beim Erstellen nicht abrufbar und ist noch gegenzulesen (Schritt 1).

## In dieser Version korrigiert

- **Nummern:** Die Projektdokumentation nannte die drei ausgearbeiteten Elemente DE-001 bis DE-003. In Liste und Datei heißen sie DE-004 bis DE-006.
- **Rechtstext:** Das Feld `legal_text` enthielt sinngemäße Zusammenfassungen, die wie Zitate aussahen. Es heißt jetzt `legal_summary`.
- **DE-003:** Die Prüfung auf Verzerrungen stützt sich auf Art. 10. Der gilt für Hochrisiko-Systeme, nicht für alle Risikostufen.
- **Quellen:** Amtliche Fundstellen ergänzt. artificialintelligenceact.eu ist als nicht amtlich gekennzeichnet.

## Noch nicht geprüft

- Die Verweise auf ISO 42001, ISO 31000, NIST und OECD (`crosswalk_tags`) sind nicht belegt.
- DE-006 sieht vor, die Identität eingreifender Personen zu protokollieren. Das sind personenbezogene Daten. Zweck, Zugriff und Löschfrist fehlen.
- Die Inhalte stehen in JSON und Markdown doppelt. Vorschlag: JSON als einzige Quelle, Markdown daraus erzeugen.

## Nächste Schritte (je 10 bis 15 Minuten)

1. [ ] Die vier Termine oben im [amtlichen Text](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng), Art. 113 und Art. 111, nachlesen.
2. [ ] DE-004 gegen Anhang IV Nummer 1 prüfen und die Zusammenfassung anpassen.
3. [ ] DE-005 gegen Art. 9 prüfen.
4. [ ] DE-006 gegen Art. 14 und Art. 12 prüfen.
5. [ ] Entscheiden: Kommt ein Element zu Art. 50 dazu (KI-Kennzeichnung)?
6. [ ] Entscheiden: JSON als einzige Quelle?
7. [ ] DE-001 als viertes Element ausarbeiten.

Fragen und Ergebnisse bitte als Kommentar im zugehörigen Issue.

## Quellen

- [Verordnung (EU) 2024/1689, konsolidierte Fassung vom 27.07.2026](https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng) (noch gegenzulesen)
- [Verordnung (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) (noch gegenzulesen)
- [Cuatrecasas: Digital Omnibus on AI has been published](https://www.cuatrecasas.com/en/global/intellectual-property/art/digital-omnibus-ai-has-been-published)
- [CMS: Digital Omnibus on AI, adjusted timelines and transitional provisions](https://cms.law/en/gbr/publication/digital-omnibus-on-ai-adjusted-timelines-and-transitional-provisions-explained)

---

Erstellt mit KI-Unterstützung (Claude), fachlich noch nicht von einem Menschen geprüft.
