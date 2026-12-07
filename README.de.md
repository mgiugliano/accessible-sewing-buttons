# [BARRIEREFREIE VERSION FÜR SCREENREADER (auf Englisch): README-accessible.md ÖFFNEN](README-accessible.md)

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# Taktile Nähknöpfe (3D-Modelle)

Eine Sammlung von Nähknöpfen mit klar unterscheidbaren Formen. Sie helfen blinden und sehbehinderten Menschen, Kleidungsstücke und Farben durch Ertasten zu erkennen.

## So funktioniert das taktile System

Jede Form steht für eine Vereinbarung, die Sie selbst festlegen, etwa eine Farbe, eine Kleidungsart oder eine Kombination von Kleidungsstücken. Die Kanten sind abgeschrägt und geglättet, damit die Knöpfe nicht am Stoff hängen bleiben und sich auf der Haut angenehm anfühlen. Die Umrisse bleiben klar und lassen sich mit den Fingerspitzen gut unterscheiden.

## Enthaltene Formen

Alle Knöpfe sind **2 mm dick** und haben **zwei Nählöcher mit je 2 mm Durchmesser**. Die Größe im Namen ist die gesamte Breite mal Höhe des Knopfes, gemessen an den STL-Dateien. Wegen der abgeschrägten Kante ist die ebene Oberseite etwa 2 mm kleiner als die Gesamtgröße.

| Form | Ordner und Dateiname | Gesamtgröße (mm) | Beschreibung | Modell in der Fusion-360-Cloud |
| --- | --- | --- | --- | --- |
| Kreuz | `cross-20x20mm` | 20.0 x 20.0 | Vier gleich lange Arme. Auch durch dünnen Stoff gut zu erkennen. | https://a360.co/3XoFpfg |
| Blume | `flower-24.1x23.5mm` | 24.1 x 23.5 | Gerundete Blütenblätter. Der größte Knopf der Sammlung. | https://a360.co/3Xra4Zl |
| Kreis | `circle-20mm` | Ø 20.0 | Schlichter runder Knopf. | https://a360.co/3VuYHPv |
| Quadrat | `square-20x20mm` | 20.0 x 20.0 | Vier gerade Seiten mit scharfen Ecken und abgeschrägter Kante. | https://a360.co/4jY0VQD |
| Stern | `star-16.6x19.0mm` | 16.6 x 19.0 | Sechszackiger Stern. | https://a360.co/4ApeWwA |
| Dreieck | `triangle-15.9x14.0mm` | 15.9 x 14.0 | Gleichseitiges Dreieck mit drei Ecken. | https://a360.co/3VuYJXD |
| Kleeblatt | `clover-13.1x12.3mm` | 13.1 x 12.3 | Drei gerundete Lappen. Der kleinste Knopf der Sammlung. | https://a360.co/4CLCDAT |
| Zehneck | `decagon-19.0x19.9mm` | 19.0 x 19.9 | Zehn gerade Seiten, fast ein Kreis, aber mit facettierter Kante. | https://a360.co/4tFPAI8 |
| Sechseck | `hexagon-22.8x20.0mm` | 22.8 x 20.0 | Sechs gerade Seiten. 22,8 mm zwischen gegenüberliegenden Ecken und 20,0 mm zwischen gegenüberliegenden flachen Seiten. | https://a360.co/4tEfrR3 |

## Ordnerstruktur und Dateiformate

Jeder Knopf hat einen eigenen Ordner in `/buttons`. Ordner und Dateien haben denselben Namen, sodass Form und Größe in jedem Dateinamen stehen.

```
buttons/
  cross-20x20mm/
    cross-20x20mm.f3d    parametrische Quelle für Autodesk Fusion
    cross-20x20mm.stl    druckfertiges Netz für den Slicer
    cross-20x20mm.3mf    Projektdatei mit Druckausrichtung und Einstellungen
  circle-20mm/
  ...
```

Die direkten Links zu den Modellen in der Fusion-360-Cloud stehen in der Tabelle oben. Jeder Link öffnet das Modell der Form in derselben Zeile.

* `.f3d`: parametrische Quelldateien für Autodesk Fusion. Sie können Umrissgröße, Dicke und Lochgröße ändern.
* `.stl`: druckfertige Netze für den Slicer.
* `.3mf`: Projektdateien mit vorkonfigurierter Druckausrichtung und Einstellungen.

## Empfehlungen für den 3D-Druck

* **Material**: PETG oder ASA sind besser als normales PLA. Sie halten Maschinenwäsche (bis 60°C) und die Hitze des Trockners aus, ohne sich zu verformen.
* **Schichthöhe**: 0,16 mm oder 0,20 mm, für Oberflächen, die sich glatt anfühlen und an den abgeschrägten Kanten kaum Stufen zeigen.
* **Füllung**: 100 %, für maximale Festigkeit beim Nähen und im Alltag.
* **Stützstrukturen**: nicht nötig. Alle Modelle werden flach auf dem Druckbett gedruckt.
* **Nählöcher**: die Löcher sind 2 mm breit. Verwenden Sie Nadel und Faden, die leicht hindurchpassen. Für dicke Wolle ist ein Loch dieser Größe nicht geeignet.
