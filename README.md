# Pufferspeicher Heizstab Rechner

Energiefluss-Rechner für PV-gespeiste Heizstäbe in Pufferspeichern. Berechnet Aufheizzeiten, Wärmeertrag und Pellet-Ersparnis im Parallelbetrieb (PV + Batterie + Heizstab).

**[Live Demo](https://achildrenmile.github.io/pufferspeicher-rechner/)**

## Features

**Aufladung (Tab 1)** — Korrektes Parallelbetrieb-Modell in zwei Phasen:
- Phase 1 (Sonnenstunden): PV versorgt Heizstab direkt, Überschuss lädt Batterie
- Phase 2 (nach Sonnenuntergang): Batterie versorgt Heizstab bis SOC-Minimum
- Konfigurierbar: PV-Leistung, Batteriekapazität, SOC-Start/Minimum, Heizstab-Leistung, Puffervolumen, Temperaturen
- Wirtschaftlichkeit: Pellet-Ersparnis in kWh, kg und EUR

**Entladung Sommer (Tab 2)** — Wie lange hält der volle Puffer ohne Kessel:
- WW-Zapfung pro Haushalt (Personen × Verbrauch)
- Standby-Verluste, Temperaturverlauf-Timeline
- Legionellenschutz-Hinweis

**Übergangszeit (Tab 3)** — Puffer-Entladung mit aktivem Heizkreis:
- Heizlast + WW + Standby kombiniert
- Berechnet wie lange der Pelletkessel aus bleiben kann

## Physik

- Wärmebedarf: `Q = m × c × ΔT` mit 1,163 Wh/L/K (spez. Wärme Wasser)
- Pellet-Nettowärme: ~4,3 kWh/kg (4,8 kWh/kg Heizwert × 90% Kesselwirkungsgrad)
- Lineares Temperaturabfall-Modell (vereinfacht, konstante Standby-Verluste)

## Techstack

Einzelnes HTML-File, keine Dependencies. Vanilla JS, CSS, gehostet via GitHub Pages.

## Kontext

Gebaut für ein konkretes Setup: ~3 kWp PV (dediziert), ~8 kWh LiFePO4-Batterie, 1,3 kW Heizstab in 800L Hygiene-Pufferspeicher. Ziel: Pelletkessel im Sommer komplett ersetzen, in der Übergangszeit entlasten.

## Lizenz

MIT — siehe [LICENSE](LICENSE)
