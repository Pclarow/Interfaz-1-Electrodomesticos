# Análisis de Interfaz — Freidora de Aire Oster

**Entrega N°1 · Unidad 1: Interfaces Sonoras**  
Taller de Diseño de Interfaces · Universidad Adolfo Ibáñez · 2026 · Prof. Jorge Forero  
**Autor:** Pedro Claro

▶️ **Ver proyecto:** https://pclarow.github.io/Interfaz-1-Electrodomesticos/  
🎬 **Video demostrativo:** https://pclarow.github.io/videos-proyectos/videos-livianos/analisis-freidora.mp4  
📁 **Portafolio:** https://pclarow.github.io/Portafolio-Pedro-Claro/

![Lámina de análisis](lamina_freidora_oster.png)

## Descripción

Análisis de la interfaz de un electrodoméstico cotidiano: una **freidora de aire digital Oster**. La lámina identifica cada entrada (input) y salida (output) del aparato y las clasifica según su canal: **física**, **gráfica/visual** o **acústica/audio**.

- **Experiencia abordada:** cómo una persona cocina con la freidora: elige un programa en el panel táctil, mira el alimento por la ventana y escucha el aviso de término.
- **Problema:** las interfaces cotidianas mezclan canales sin que lo notemos; ordenarlas ayuda a ver qué informa bien y qué no.
- **Público / contexto:** estudiantes del taller; es el punto de partida para diseñar interfaces sonoras en el resto de la unidad.

## Objetivos

- Reconocer las entradas y salidas de un objeto real.
- Clasificarlas por canal de interacción (física, visual, acústica).
- Detectar el rol del sonido en una interfaz cotidiana (el *beep* de fin de ciclo).

## Tecnologías y herramientas

- Fotografía del producto y lámina gráfica (PNG).
- Página de presentación en HTML y CSS, publicada en GitHub Pages.

## Cómo verlo

Abrir https://pclarow.github.io/Interfaz-1-Electrodomesticos/ o el archivo `lamina_freidora_oster.png`. No necesita instalación.

## Resultado del análisis

| Elemento | Tipo | Canal |
|---|---|---|
| Botones e íconos táctiles (papas, pollo, pescado, etc.) | Entrada | Física |
| Asa de la cesta (con sensor de inserción) | Entrada | Física |
| Cable de alimentación | Entrada | Física |
| Íconos que se iluminan al elegirlos | Salida | Visual |
| Ventana doble para ver el alimento | Salida | Visual |
| Ícono impreso de riesgo de quemadura | Salida | Visual |
| Señal sonora (*beep*) al terminar el ciclo | Salida | Acústica |
| Aire caliente que cocina el alimento | Salida | Física |

```mermaid
flowchart LR
  U["Usuario"] -->|"toca un ícono"| P["Panel táctil"]
  P --> L["Ícono iluminado: visual"]
  P --> C["Ciclo de cocción: aire caliente"]
  C --> V["Ventana: ver el alimento"]
  C --> B["Beep de término: acústica"]
  B --> U
```

## Proceso

1. **Elección del objeto:** un electrodoméstico de uso diario con varios tipos de salida.
2. **Registro:** fotografía frontal del equipo (los controles superiores no se ven en la foto, pero se documentan en la tabla).
3. **Clasificación:** listado de entradas y salidas y tipificación por canal.
4. **Lámina final:** diagramación de la foto, las flechas de cada elemento y la tabla.

Historial de cambios: https://github.com/Pclarow/Interfaz-1-Electrodomesticos/commits/main

## Archivos

```
Interfaz-1-Electrodomesticos/
├── README.md
├── index.html                 página del proyecto
└── lamina_freidora_oster.png  lámina de análisis
```
