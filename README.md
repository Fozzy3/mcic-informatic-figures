<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Geometric Figures: A Java class hierarchy for 2D shapes, with UML"></p>

An object-oriented programming exercise in Java: a class hierarchy for 2D geometric figures, with its UML class diagram. Made in May 2026 as coursework for the MSc in Information and Communication Sciences (MCIC) at Universidad Distrital Francisco José de Caldas.

> **Status:** finished in 2026. Kept as an archive; not maintained.

## What it does

| Class | Kind | What it does |
|---|---|---|
| `Punto` | class | 2D point (x, y); distance to another point |
| `Linea` | class | polyline of two or more points; total length |
| `Poligono` | abstract | base for closed figures; declares `getArea()` and `getPerimetro()` |
| `Circulo` | extends `Poligono` | centre point and radius |
| `Triangulo` | extends `Poligono` | three vertices; area by Heron's formula; built from 3 points or 3 connected lines |
| `PoligonoConvexo` | extends `Poligono` | three or more vertices; area by triangulation from vertex 0 |

`Main` prints each figure and its measures, building them first from points and then a triangle from three connected lines.

## Stack

Java (Maven, `maven.compiler.release` 25) · draw.io for the UML diagram

## Run it

Untested since 2026. The original README runs it from NetBeans with **Run Project**. With Maven alone:

```bash
mvn compile exec:java
```

The class diagram is in `clases.drawio` (open it at [app.diagrams.net](https://app.diagrams.net)) and exported in `clases.pdf`.

## Structure

```
src/main/java/com/mycompany/figuras/   the seven classes, Main is the entry point
clases.drawio                          UML class diagram
clases.pdf                             diagram exported to PDF
pom.xml                                Maven build
target/                                compiled classes, committed by mistake
```

## Credits

Carlos Mora.
