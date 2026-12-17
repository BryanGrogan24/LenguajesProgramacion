# Lenguajes de Programación en Unity

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

Práctica de configuración del editor y exploración de una escena 2D.

## Equipo de trabajo

- [Bryan Grogan](https://github.com/BryanGrogan24)

## Capturas / Demo

![Lenguajes de Programación en Unity · vista principal](docs/screenshots/main.jpg)

**Demostración propuesta.** Comprobar que la escena abre en el editor y revisar la consola al entrar y salir de Play.

## Funcionalidad

- [x] Preparar el proyecto y la escena de ejemplo con su configuración. [Commit 33a51c1](https://github.com/BryanGrogan24/LenguajesProgramacion/commit/33a51c15ca9205291a16be50dc9ff2d5248a3a2b)

## Tecnologías

`Unity 6000.6.8f1` | `C#`

## Ejecución

Con Git instalado y acceso al repositorio, partir de un directorio nuevo.

```bash
git clone https://github.com/BryanGrogan24/LenguajesProgramacion.git proyecto
cd proyecto
```

Instalar Unity 6000.6.8f1, añadir el directorio del proyecto a Unity Hub y abrir `Assets/Scenes/SampleScene.unity`. Esperar a que termine la carga de paquetes y pulsar Play.

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 1 |
| Issues / PRs fusionados | 0 / 0 |
| Cobertura de pruebas | Sin porcentaje verificado |
| Última actualización | 2026-11-24 |

Corte del 17 de diciembre de 2026 sobre [`main` · 33a51c1](https://github.com/BryanGrogan24/LenguajesProgramacion/commit/33a51c15ca9205291a16be50dc9ff2d5248a3a2b). El recuento incluye los commits alcanzables desde esa revisión, incluidos los del equipo. Las incidencias y los PR corresponden al repositorio completo.

## Reflexión y Aprendizajes

**Habilidad y conceptos aplicados.** La escena describe la disposición de objetos y ProjectSettings conserva los ajustes del proyecto. Abrir solo la escena en otro entorno puede romper las referencias a paquetes o recursos.

**Qué funcionó bien.** La escena inicial permite aislar problemas de configuración antes de incorporar mecánicas.

**Qué se podría mejorar.** Probar la apertura en una copia limpia y registrar cualquier dependencia adicional.
