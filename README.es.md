# [VERSIÓN ACCESIBLE PARA LECTORES DE PANTALLA (en inglés): ABRIR README-accessible.md](README-accessible.md)

[English](README.md) · [Italiano](README.it.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# Botones táctiles para coser (modelos 3D)

Una colección de botones para coser con formas bien distintas, pensados para ayudar a las personas ciegas y con baja visión a identificar prendas y colores al tacto.

## Cómo funciona el sistema táctil

Cada forma representa una convención que tú eliges, como un color, un tipo de prenda o una combinación de prendas. Los bordes son biselados y suaves, así que los botones no se enganchan en la tela y resultan cómodos sobre la piel. Los contornos se mantienen nítidos y fáciles de distinguir con las yemas de los dedos.

## Formas incluidas

Todos los botones tienen **2 mm de grosor** y **dos agujeros para coser, cada uno de 2 mm de diámetro**. La medida del nombre es el ancho por el alto total del botón, obtenido de los archivos STL. Por el bisel del borde, la cara superior plana es unos 2 mm más pequeña que la medida total.

| Forma | Carpeta y nombre de archivo | Tamaño total (mm) | Descripción | Modelo en la nube de Fusion 360 |
| --- | --- | --- | --- | --- |
| Cruz | `cross-20x20mm` | 20.0 x 20.0 | Cuatro brazos iguales. Fácil de reconocer incluso a través de telas finas. | https://a360.co/3XoFpfg |
| Flor | `flower-24.1x23.5mm` | 24.1 x 23.5 | Pétalos redondeados. El botón más grande de la serie. | https://a360.co/3Xra4Zl |
| Círculo | `circle-20mm` | Ø 20.0 | Botón redondo liso. | https://a360.co/3VuYHPv |
| Cuadrado | `square-20x20mm` | 20.0 x 20.0 | Cuatro lados rectos con esquinas marcadas y borde biselado. | https://a360.co/4jY0VQD |
| Estrella | `star-16.6x19.0mm` | 16.6 x 19.0 | Estrella de seis puntas. | https://a360.co/4ApeWwA |
| Triángulo | `triangle-15.9x14.0mm` | 15.9 x 14.0 | Triángulo equilátero con tres esquinas. | https://a360.co/3VuYJXD |
| Trébol | `clover-13.1x12.3mm` | 13.1 x 12.3 | Tres lóbulos redondeados. El botón más pequeño de la serie. | https://a360.co/4CLCDAT |
| Decágono | `decagon-19.0x19.9mm` | 19.0 x 19.9 | Diez lados rectos, parecido a un círculo pero con el borde facetado. | https://a360.co/4tFPAI8 |
| Hexágono | `hexagon-22.8x20.0mm` | 22.8 x 20.0 | Seis lados rectos. 22,8 mm entre esquinas opuestas y 20,0 mm entre lados planos opuestos. | https://a360.co/4tEfrR3 |

## Estructura de carpetas y formatos de archivo

Cada botón tiene su propia carpeta dentro de `/buttons`. La carpeta y sus archivos tienen el mismo nombre, así que la forma y el tamaño se ven en cada nombre de archivo.

```
buttons/
  cross-20x20mm/
    cross-20x20mm.f3d    fuente paramétrica para Autodesk Fusion
    cross-20x20mm.stl    malla lista para laminar
    cross-20x20mm.3mf    archivo de proyecto con orientación de impresión y ajustes
  circle-20mm/
  ...
```

Los enlaces directos a los modelos en la nube de Fusion 360 están en la tabla de arriba. Cada enlace abre el modelo de la forma indicada en la misma fila.

* `.f3d`: archivos fuente paramétricos para Autodesk Fusion. Puedes cambiar el tamaño del contorno, el grosor y el tamaño de los agujeros.
* `.stl`: mallas listas para laminar.
* `.3mf`: archivos de proyecto con la orientación de impresión y los ajustes ya configurados.

## Recomendaciones de impresión 3D

* **Material**: es mejor PETG o ASA que PLA estándar. Resisten el lavado a máquina (hasta 60°C) y el calor de la secadora sin deformarse.
* **Altura de capa**: 0,16 mm o 0,20 mm, para superficies suaves al tacto y con pocos escalones en los bordes biselados.
* **Relleno**: 100%, para la máxima resistencia al coser y en el uso diario.
* **Soportes**: no hacen falta. Todos los modelos se imprimen planos sobre la cama.
* **Agujeros para coser**: los agujeros miden 2 mm. Usa una aguja y un hilo que pasen con facilidad. Un agujero de este tamaño no sirve para lana gruesa.
