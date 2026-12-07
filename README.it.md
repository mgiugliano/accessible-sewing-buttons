# [VERSIONE ACCESSIBILE PER LETTORI DI SCHERMO (in inglese): APRI README-accessible.md](README-accessible.md)

[English](README.md) · **Italiano** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# Bottoni tattili da cucire (modelli 3D)

Una raccolta di bottoni da cucire con forme ben distinte, pensati per aiutare le persone cieche e ipovedenti a riconoscere al tatto i capi di abbigliamento e i colori.

## Come funziona il sistema tattile

Ogni forma rappresenta una convenzione a scelta, come un colore, un tipo di capo o un abbinamento tra capi. I bordi sono smussati e levigati, quindi i bottoni non si impigliano nei tessuti e sono comodi sulla pelle. I contorni restano netti e facili da distinguere con i polpastrelli.

## Forme incluse

Tutti i bottoni sono spessi **2 mm** e hanno **due fori per il cucito, ciascuno di 2 mm di diametro**. La misura nel nome è larghezza per altezza totale del bottone, ricavata dai file STL. A causa dello smusso del bordo, la faccia superiore piatta è circa 2 mm più piccola della misura totale.

| Forma | Cartella e nome file | Dimensioni totali (mm) | Descrizione | Modello nel cloud di Fusion 360 |
| --- | --- | --- | --- | --- |
| Croce | `cross-20x20mm` | 20.0 x 20.0 | Quattro bracci uguali. Facile da riconoscere anche attraverso tessuti sottili. | https://a360.co/3XoFpfg |
| Fiore | `flower-24.1x23.5mm` | 24.1 x 23.5 | Petali arrotondati. Il bottone più grande della serie. | https://a360.co/3Xra4Zl |
| Cerchio | `circle-20mm` | Ø 20.0 | Bottone rotondo semplice. | https://a360.co/3VuYHPv |
| Quadrato | `square-20x20mm` | 20.0 x 20.0 | Quattro lati dritti con angoli netti e bordo smussato. | https://a360.co/4jY0VQD |
| Stella | `star-16.6x19.0mm` | 16.6 x 19.0 | Stella a sei punte. | https://a360.co/4ApeWwA |
| Triangolo | `triangle-15.9x14.0mm` | 15.9 x 14.0 | Triangolo equilatero con tre angoli. | https://a360.co/3VuYJXD |
| Trifoglio | `clover-13.1x12.3mm` | 13.1 x 12.3 | Tre lobi arrotondati. Il bottone più piccolo della serie. | https://a360.co/4CLCDAT |
| Decagono | `decagon-19.0x19.9mm` | 19.0 x 19.9 | Dieci lati dritti, simile a un cerchio ma con il bordo sfaccettato. | https://a360.co/4tFPAI8 |
| Esagono | `hexagon-22.8x20.0mm` | 22.8 x 20.0 | Sei lati dritti. 22,8 mm tra gli angoli opposti e 20,0 mm tra i lati piatti opposti. | https://a360.co/4tEfrR3 |

## Struttura delle cartelle e formati dei file

Ogni bottone ha la sua cartella dentro `/buttons`. La cartella e i suoi file hanno lo stesso nome, così forma e dimensioni sono visibili in ogni nome di file.

```
buttons/
  cross-20x20mm/
    cross-20x20mm.f3d    sorgente parametrico per Autodesk Fusion
    cross-20x20mm.stl    mesh pronta per lo slicing
    cross-20x20mm.3mf    file di progetto con orientamento di stampa e impostazioni
  circle-20mm/
  ...
```

I link diretti ai modelli nel cloud di Fusion 360 sono nella tabella qui sopra. Ogni link apre il modello della forma indicata nella stessa riga.

* `.f3d`: file sorgente parametrici per Autodesk Fusion. Puoi cambiare dimensioni del contorno, spessore e dimensione dei fori.
* `.stl`: mesh pronte per lo slicing.
* `.3mf`: file di progetto con orientamento di stampa e impostazioni già configurati.

## Consigli per la stampa 3D

* **Materiale**: meglio PETG o ASA rispetto al PLA standard. Resistono al lavaggio in lavatrice (fino a 60°C) e al calore dell'asciugatrice senza deformarsi.
* **Altezza dello strato**: 0,16 mm o 0,20 mm, per superfici lisce al tatto e con pochi gradini sui bordi smussati.
* **Riempimento**: 100%, per la massima resistenza durante il cucito e l'uso quotidiano.
* **Supporti**: non servono. Tutti i modelli si stampano in piano sul piatto.
* **Fori per il cucito**: i fori sono larghi 2 mm. Usa un ago e un filo che passino senza sforzo. Un foro di questa misura non è adatto a lana spessa.
