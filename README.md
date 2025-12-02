# 🎲 Juego de Dados (C++)

Este es un juego de dados simple implementado en C++. Es un juego de dos jugadores por turnos donde el objetivo es alcanzar un número objetivo utilizando una tirada de dados y ser el primero en quedarse sin dados o lograr el puntaje más alto después de un número determinado de rondas.

## ⚙️ Características

* **Juego por Turnos:** Dos jugadores compiten en cada partida.
* **Objetivo de Suma:** Cada turno se genera un número objetivo que el jugador debe intentar igualar sumando el valor de algunos de sus dados disponibles.
* **Dinámica de Stock de Dados:**
    * Si se iguala el número objetivo, el jugador anota puntos y transfiere los dados usados al stock del oponente.
    * Si no se alcanza el objetivo, el jugador recibe un dado del stock del oponente (si el oponente tiene más de uno).
* **Victoria Automática:** El jugador que se queda sin dados gana inmediatamente la partida y recibe puntos extra.
* **Sistema de Puntuación:** Los puntos se otorgan en base a la suma objetivo y la cantidad de dados usados.
* **Estadísticas:** El juego guarda y muestra el registro del jugador con el puntaje más alto (máximo histórico).
* **Interfaz de Consola:** Utiliza la librería `rlutil` para una presentación de texto mejorada, incluyendo colores, posicionamiento y efectos visuales como el "titilar" del ganador.

## 🎮 Reglas del Juego

1.  **Inicio:** Se solicitan los nombres de los dos jugadores.
2.  **Turno Inicial:** Se lanza un dado de 6 caras para cada jugador; el jugador con el número más alto comienza.
3.  **Rondas:** El juego se juega por un número predefinido de rondas (actualmente 3, determinado en `MainJuego`).
4.  **Desarrollo del Turno (`jugarTurno`):**
    * Se genera un **Número Objetivo** (la suma de dos dados de 12 caras).
    * El jugador realiza una **Tirada de Dados** con su stock actual (inicialmente 6 dados de 6 caras cada uno).
    * El jugador elige qué dados de su tirada sumar para intentar igualar el Número Objetivo.
    * **Resultado Exitoso:** Si la suma es igual al objetivo:
        * Gana `Número Objetivo * Dados Usados` puntos.
        * Transfiere los dados usados al stock del oponente.
    * **Resultado Fallido:** Si la suma no iguala el objetivo:
        * Recibe un dado del stock del oponente (si el oponente tiene al menos 2 dados).
5.  **Fin de Partida:** La partida termina si:
    * Un jugador se queda sin dados (`stockJugador == 0`), ganando automáticamente con 10000 puntos extra.
    * Se completan todas las rondas.
6.  **Ganador:** Al finalizar, el jugador con el mayor puntaje es el ganador. Si los puntajes son iguales, es un empate.

## 🛠️ Tecnologías Utilizadas

* **C++:** Lenguaje de programación principal.
* **`rlutil.h`:** Librería de utilidades de consola para manejo de colores, posicionamiento de cursor y efectos visuales.
* **`cstdlib`, `cstdio`, `ctime`:** Librerías estándar de C++ para manejo de tiempo (para `srand`) y utilidades de sistema.

## 📂 Estructura del Proyecto

El proyecto está organizado en varios archivos fuente y de cabecera:

| Archivo | Descripción |
| :--- | :--- |
| `main.cpp` | Contiene la función `main` y el ciclo principal del juego. |
| `menu.cpp` | Implementa el menú principal y la lógica de navegación entre opciones. |
| `juego.cpp` | Contiene la lógica central del juego, incluyendo `MainJuego` (gestión de la partida) y `jugarTurno` (gestión de un turno individual). |
| `estadisticas.cpp` | Gestiona y muestra la pantalla de estadísticas, que registra el mayor puntaje histórico. |
| `Funciones.cpp` | Colección de funciones auxiliares como: tirar dados (`tirarDado6Caras`, `tirarDado12Caras`), determinar el ganador (`jugadorGanador`), generar el número objetivo, y la función `SumarTirada`. |
| `dados.cpp` | Contiene funciones relacionadas con la representación gráfica de los dados en la consola (`dibujarDado`, `dibujarCuadrado`, `dibujarPuntos`). |
| `*.h` | Archivos de cabecera (no proporcionados, pero asumidos) que contienen las declaraciones de las funciones. |

## 🚀 Cómo Compilar y Ejecutar

Para compilar este proyecto, necesitarás un compilador de C++ (como g++). Asegúrate de tener la librería `rlutil.h` incluida o en la ruta de inclusión.

### Compilación (ejemplo con g++)

```bash
g++ main.cpp menu.cpp juego.cpp estadisticas.cpp Funciones.cpp dados.cpp -o juego_dados
