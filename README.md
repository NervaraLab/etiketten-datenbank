# NervaraLab Etiketten-Datenbank (Stand 29.11.2026)

Offener Datensatz mit 170 Einträgen zu Nahrungsergänzungsmitteln aus Drogerie, Apotheke, Versandapotheke und Onlinehandel in Deutschland. Erfasst sind die Angaben laut Produktseite bzw. Etikett: Tagesmenge, Verhältnis zur Höchstmengenempfehlung des Bundesinstituts für Risikobewertung (BfR), Preis pro Tag und ein kurzer Befund.

Quelle und Online-Tabelle: https://nervaralab.com/pages/etiketten-datenbank

## Wichtig zur Einordnung

- Grundlage sind ausschließlich Angaben auf Produktseiten und Etiketten. Es wurden **keine Laboranalysen** durchgeführt.
- Die BfR-Höchstmengen sind Empfehlungen, keine gesetzlichen Grenzwerte. „über“ bedeutet: Die Tagesmenge laut Etikett liegt über dem BfR-Vorschlag – nicht, dass ein Produkt unsicher oder unzulässig ist.
- Marken sind anonymisiert.
- **Interessenkonflikt:** NervaraLab verkauft selbst Nahrungsergänzungsmittel. 23 Einträge betreffen eigene Produkte; sie sind in der Spalte „Eigenes Produkt“ gekennzeichnet und nach denselben Kriterien erfasst.
- Einzelne Produkte kommen in zwei Stichproben (aus verschiedenen Artikeln) vor. Die 170 Zeilen sind daher Einträge, nicht 170 verschiedene Produkte.
- Dieser Datensatz ersetzt keine ärztliche Beratung.

## Erhebung

- Zeitraum: 06.11.2026 bis 29.11.2026; das Datum jeder Stichprobe steht in der Spalte „Stichprobe“.
- Stichproben stammen aus 25 Ratgeberartikeln von NervaraLab (Spalte „Quelle“) und einer Biotin-Stichprobe.
- Preis pro Tag = Packungspreis geteilt durch die Tage laut Verzehrempfehlung, am Abrufdatum.
- Faktor BfR = Tagesmenge geteilt durch den BfR-Höchstmengenvorschlag für Nahrungsergänzungsmittel.

## Spalten (Trennzeichen Semikolon, UTF-8)

| Spalte | Inhalt |
| --- | --- |
| Kategorie | Nährstoffgruppe (11 Kategorien) |
| Produkt (anonymisiert) | Beschreibung ohne Markenname |
| Kanal | Drogerie, Apotheke, Versandapotheke, Online usw. |
| Form | Darreichungsform und Verbindungen laut Zutatenliste |
| Menge pro Tagesportion | Tagesmenge laut Produktseite |
| Faktor BfR (Zahl) | Vielfaches der BfR-Höchstmenge, wo eine Zahl angegeben werden kann |
| BfR-Status | über / auf / unter / keine BfR-Höchstmenge bzw. nicht bestimmbar / nicht prüfbar |
| Weitere Angabe | Zusatzinfo, z. B. Zahl der Werte über BfR bei Multivitaminen, Magnesiumstearat, Kapselhülle |
| Preis | Preis pro Tag in Euro (teilweise mit Erläuterung) |
| Befund | Kurzbefund aus der Stichprobe |
| Stichprobe | Abrufdatum |
| Quelle | Artikel, in dem die Stichprobe beschrieben ist |
| Eigenes Produkt | ja = NervaraLab-Produkt |

In 27 Zeilen wurde der BfR-Status aus dem Befund bzw. aus der angegebenen Tagesmenge abgeleitet, weil die ursprüngliche Spalte dort andere Angaben enthielt.

## Lizenz und Zitierweise

CC BY 4.0. Nutzung und Weitergabe mit Quellenangabe:

NervaraLab Etiketten-Datenbank, Stand 29.11.2026, https://nervaralab.com/pages/etiketten-datenbank

Korrekturen: https://nervaralab.com/pages/contact
