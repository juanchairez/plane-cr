# ✈️ Plane Crazy (`plane-cr`)

Videojuego arcade 2D desarrollado en **C (C17)** utilizando la biblioteca gráfica **Raylib**. El jugador controla una aeronave en un entorno con desplazamiento lateral (*parallax* de nubes, montañas y suelo) mientras esquiva bandadas de aves con dificultad progresiva.

> Proyecto desarrollado originalmente en colaboración en [adev-hash/SBALL](https://github.com/adev-hash/SBALL) como Producto Integrador de Aprendizaje (PIA).

---

## 🎮 Características implementadas

* **Interfaz de menú interactiva:** Pantallas de inicio (*Play*), opciones (*Options*) y salida (*Exit*) con gestión de estados (`pantalla == 0`) y navegación con teclado (`ESC`).
* **Fondo animado en capas:** Renderizado continuo de suelo, árboles, montañas, rotación del sol y 15 nubes con velocidades y posiciones aleatorias calculadas dinámicamente por frame (`GetFrameTime()`).
* **Sistema de enemigos con dificultad progresiva:** Animación por recorte de hoja de sprites (`birds.png`). Inicia con **10 aves** en pantalla y añade una nueva cada **10 segundos** (hasta un máximo de 30), incrementando su velocidad un **7%** por intervalo.
* **Audio integrado:** Música ambiental diferenciada entre el menú principal (`soundtrack.mp3`) y la pantalla de partida (`forest.mp3`), con liberación explícita de memoria y texturas al cerrar.

---

## 🛠️ Requisitos del entorno

* **Sistema operativo:** Windows con [MSYS2 UCRT64](https://www.msys2.org/)
* **Compilador:** GCC con soporte para **C17**
* **Biblioteca:** Raylib para UCRT64

Instala las dependencias desde la terminal **MSYS2 UCRT64**:

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-raylib
```

---

## 🚀 Compilación y ejecución

Las rutas de sprites y audio son relativas al directorio `src/`, por lo que el ejecutable debe compilarse y lanzarse desde esa carpeta.

### Desde PowerShell (en la raíz del repositorio)

```powershell
cd .\src
C:\msys64\ucrt64\bin\gcc.exe -std=c17 -Wall -Wextra principal.c assets\ui\menu.c assets\ui\fondo.c assets\ui\animaciones.c -o main.exe -lraylib -lopengl32 -lgdi32 -lwinmm
.\main.exe
```

### Desde Visual Studio Code

1. Abre la carpeta `src/` como espacio de trabajo.
2. Presiona `Ctrl + Shift + B` (**Terminal > Run Build Task**) para compilar mediante `.vscode/tasks.json` y generar `main.exe`.

---

## 📁 Arquitectura del proyecto

```text
plane-cr/
├── README.md
└── src/
    ├── principal.c              # Punto de entrada (main) e inicio de la interfaz
    ├── .vscode/                 # Configuración de compilación (tasks.json) e IntelliSense
    └── assets/
        ├── audio/               # Pistas de música para menú y partida (.mp3)
        ├── sprites/
        │   ├── background/      # Capas de paisaje, nubes, sol y logotipo
        │   ├── buttons/         # Recursos gráficos de botones del menú
        │   └── objects/         # Hojas de sprites de aves y aeronave
        └── ui/
            ├── menu.c / .h      # Ciclo principal de ventana, eventos y estados de pantalla
            ├── fondo.c / .h     # Carga, actualización y renderizado del entorno 2D
            └── animaciones.c/.h # Lógica de sprites, spawning y escalado de velocidad
```

---

## 🚧 Próximos pasos (Roadmap)

* [ ] Integrar controles de movimiento para el sprite de la aeronave (`planesprites.png`).
* [ ] Implementar detección de colisiones (*hitboxes*) entre el avión y las aves.
* [ ] Añadir sistema de puntuación y pantalla de *Game Over*.
* [ ] Completar el menú de configuración de volumen y controles en *Options*.

---

## 👥 Autores
* [@juanchairez](https://github.com/juanchairez)
* [@adrianhumberto](https://github.com/adrianhumberto)
* [@Leo-sbl](https://github.com/Leo-sbl)
* [@jisuscries428](https://github.com/jisuscries428)
* [@ICaballero07](https://github.com/ICaballero07)
