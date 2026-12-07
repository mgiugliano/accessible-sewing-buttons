# [ACCESSIBLE VERSION FOR SCREEN READERS: OPEN README-accessible.md](README-accessible.md)

**English** · [Italiano](README.it.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# Tactile Sewing Buttons (3D Models)

A collection of sew-on buttons with distinct shapes, designed to help blind and low-vision people identify clothing items and colors by touch.

## How the Tactile System Works

Each shape stands for a convention that you choose, such as a color, a garment type, or an outfit pairing. The edges are chamfered and smoothed, so the buttons do not snag on fabric and feel comfortable against the skin. The outlines stay crisp and easy to tell apart under the fingertips.

## Shapes Included

All buttons are **2 mm thick** and have **two sewing holes, each 2 mm in diameter**. The size in each name is the overall width by height of the button, measured from the STL files. Because of the edge chamfer, the flat top face is about 2 mm smaller than the overall size.

| Shape | Folder and file name | Overall size (mm) | Description | Fusion 360 cloud model |
| --- | --- | --- | --- | --- |
| Cross | `cross-20x20mm` | 20.0 x 20.0 | Four equal arms. Easy to recognize even through thin fabric. | https://a360.co/3XoFpfg |
| Flower | `flower-24.1x23.5mm` | 24.1 x 23.5 | Rounded petals. The largest button in the set. | https://a360.co/3Xra4Zl |
| Circle | `circle-20mm` | 20.0 diameter | Plain round button. | https://a360.co/3VuYHPv |
| Square | `square-20x20mm` | 20.0 x 20.0 | Four straight sides with sharp corners and a chamfered edge. | https://a360.co/4jY0VQD |
| Star | `star-16.6x19.0mm` | 16.6 x 19.0 | Six-pointed star. | https://a360.co/4ApeWwA |
| Triangle | `triangle-15.9x14.0mm` | 15.9 x 14.0 | Equilateral triangle with three corners. | https://a360.co/3VuYJXD |
| Clover (trifoglio) | `clover-13.1x12.3mm` | 13.1 x 12.3 | Three rounded lobes. The smallest button in the set. | https://a360.co/4CLCDAT |
| Decagon | `decagon-19.0x19.9mm` | 19.0 x 19.9 | Ten straight sides, close to a circle but with a faceted edge. | https://a360.co/4tFPAI8 |
| Hexagon | `hexagon-22.8x20.0mm` | 22.8 x 20.0 | Six straight sides. 22.8 mm across the corners and 20.0 mm across the flat sides. | https://a360.co/4tEfrR3 |

## Folder Structure and File Formats

Each button has its own folder inside `/buttons`. The folder and its files share the same name, so the shape and size are visible in every file name.

```
buttons/
  cross-20x20mm/
    cross-20x20mm.f3d    parametric source for Autodesk Fusion
    cross-20x20mm.stl    ready-to-slice mesh
    cross-20x20mm.3mf    project file with print orientation and settings
  circle-20mm/
  ...
```

Direct links to the Fusion 360 cloud models are also listed in the table above. Each link opens the model for the shape named in the same row.

* `.f3d`: parametric source files for Autodesk Fusion. You can change the outline size, thickness, and hole size.
* `.stl`: ready-to-slice meshes.
* `.3mf`: project files with pre-configured print orientation and settings.

## 3D Printing Recommendations

* **Material**: PETG or ASA is better than standard PLA. These withstand machine washing (up to 60°C / 140°F) and dryer heat without warping.
* **Layer height**: 0.16 mm or 0.20 mm, for surfaces that feel smooth and show little stair-stepping on the chamfered edges.
* **Infill**: 100%, for maximum strength during sewing and daily wear.
* **Supports**: not required. All models print flat on the build plate.
* **Sewing holes**: the holes are 2 mm in diameter. Use a thread and needle that pass through easily. A hole this size is not suited to thick yarn.
