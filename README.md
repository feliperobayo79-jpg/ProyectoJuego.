# The Last Platform

Juego de plataformas por turnos con modo solitario y cooperativo, pensado para jugarse en red LAN con arquitectura cliente-servidor (Jugador 1 = servidor, Jugador 2 = cliente).

**Proyecto integrador · Lógica de Programación · UIDE**
**Equipo:** ROR · **Paralelo:** B

## Integrantes

| Integrante | Rol |
|---|---|
| Adrián Reyes | _(completar)_ |
| Samantha Mendez | _(completar)_ |
| Felipe Robayo | _(completar)_ |

## Estructura del repositorio

```
ProyectoJuego/
├── juego.py        ← punto de entrada: menú que se repite hasta «Salir» (parte de DF1)
├── game_logic.py   ← validación de la jugada (DF2) y fin de la partida (DF3)
├── server.py       ← servidor, Jugador 1 (por ahora, un comentario)
├── client.py       ← cliente, Jugador 2 (por ahora, un comentario)
├── diseno/         ← diagramas .rap de la Fase 2
├── LICENSE
└── README.md
```

## Cómo ejecutarlo

Requisitos: Python 3.10 o superior. No se necesitan librerías externas.

```bash
git clone <URL-DEL-REPOSITORIO>
cd ProyectoJuego
python juego.py        # menú principal (1 Solitario | 2 Cooperativo | 3 Salir)
python game_logic.py   # validación de la jugada (DF2) y fin de la partida (DF3)
```

En esta fase, la opción «Jugar» del menú solo muestra un mensaje. La partida completa y los sockets se programan en la Fase 4.

## Tabla Diagrama de la Fase 2 → Código

| Diagrama de la Fase 2 | Archivo y líneas | Qué cambió |
|---|---|---|
| DF1 · Menú (`DF1_partida.rap`) | `juego.py`, líneas _X–Y_ | Los Loop del menú y de la opción pasaron a `while`; la Selection `opcion = 3` pasó a `if`; Input/Output pasaron a `input()` y `print()`. |
| DF2 · Validación de la jugada (`DF2_validacion.rap`) | `game_logic.py`, líneas _X–Y_ | El Loop VALIDACIÓN pasó a `while valida != "si"`; las Selections de formato y de reglas pasaron a `if`. |
| DF3 · Fin de la partida (`DF3_fin.rap`) | `game_logic.py`, líneas _X–Y_ | Las Selections de victoria, derrota y continuar pasaron a `if / elif / else` con un estado de ejemplo asignado al inicio. |

> Completar las líneas y ajustar la columna «Qué cambió» cuando el código final esté en el repositorio.

## Video explicativo

[Ver video (máx. 5 min)]((https://drive.google.com/file/d/1WOQP0rOALb9Jrgjky9W7Lhd1xEhLBw_3/view?usp=sharing))

Muestra el menú, la validación con una jugada inválida, el fin de la partida y cómo se tradujo un diagrama de la Fase 2 a código.

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Ver el archivo [LICENSE](LICENSE).

## Créditos

- **Código de terceros:** ninguno. _(actualizar si se usa alguno)_
- **Librerías:** solo la biblioteca estándar de Python.
- **Recursos visuales:** ninguno. _(actualizar si se usan)_
- **Herramientas de IA:**
  - ChatGPT: organización y división del trabajo del equipo.
  - Claude: investigación sobre el diagrama de arquitectura, comprensión de conceptos y apoyo con la documentación del repositorio. El equipo revisó y adaptó todo el contenido a su proyecto.
