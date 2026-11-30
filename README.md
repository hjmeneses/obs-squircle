# Squircle

*English below.*

Fuente para OBS Studio que dibuja un **squircle**: un rectángulo con esquinas de superelipse (|x|ⁿ + |y|ⁿ = 1), la forma de los íconos de iOS. Se dibuja en la GPU con una función de distancia, así que las orillas salen suavizadas a cualquier tamaño y escala.

<img src="images/squircle.png" alt="Cuatro squircles: curvatura 5, curvatura 2 (círculo), un rectángulo y uno solo con borde" width="900">

<sub>Curvatura 5 · curvatura 2 (círculo) · rectángulo con redondez 70 % · solo borde. / Curvature 5 · curvature 2 (circle) · rectangle at 70 % roundness · outline only.</sub>

- **Ancho** y **Alto** en pixeles.
- **Redondez de las esquinas** (0–100 %): radio como porcentaje de la mitad del lado corto. 100 % en un cuadrado da el squircle clásico.
- **Curvatura de las esquinas** (2–12): 2 = esquinas circulares (rectángulo redondeado normal); 4 a 5 = squircle; valores más altos se acercan a una esquina recta.
- **Color de relleno** y **color del borde**, ambos con transparencia. Con el relleno transparente queda solo el contorno.
- **Grosor del borde** (px), hacia adentro de la forma.

Sirve como máscara o forma para otros filtros, por ejemplo como fuente de forma de un efecto de vidrio.

**Estado:** versión 0.1.0, compilada para OBS 33. Probada en Windows; los paquetes de macOS y Ubuntu salen del mismo código pero no se han probado.

## Descarga e instalación

Descarga el último [release](https://github.com/hjmeneses/obs-squircle/releases/latest) (compilado para OBS 33):

- **Windows:** con OBS cerrado, descomprime el `.zip` en `C:\ProgramData\obs-studio\plugins`.
- **Ubuntu:** `sudo apt install ./squircle-<versión>-x86_64-linux-gnu.deb`.
- **macOS:** instala el `.pkg`.

En una escena: **+ → Squircle**.

## Compilar

Requiere CMake 3.28+ y Visual Studio 2022 con C++.

```powershell
cmake --preset windows-x64
cmake --build --preset windows-x64
cmake --install build_x64 --config RelWithDebInfo --prefix release
```

## macOS y Linux

El plugin se compila en CI para macOS y Ubuntu con cada cambio. Además, su efecto de GPU (`data/effects/squircle.effect`) se revisó sin abrir OBS con la misma traducción a GLSL que hace OBS en macOS y Linux, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D: compila en los dos. También se probó en OBS 33 real. El efecto carga sin errores en OpenGL y en Direct3D en Windows, y en OpenGL con Mesa en Ubuntu 26.04 (WSL). En ese Ubuntu el plugin se instaló con el `.deb` de la release, OBS lo cargó y en las capturas se ve la forma. Falta probarlo en una Mac; si algo se ve distinto ahí, abre un issue.

En Linux, el `.deb` instala en `/usr`, donde busca plugins el OBS del PPA de Ubuntu (`ppa:obsproject/obs-studio`). El `.deb` de OBS que se publica en GitHub instala en `/usr/local` y no busca en `/usr`. Con ese OBS, enlaza `/usr/lib/x86_64-linux-gnu/obs-plugins/squircle.so` en `/usr/local/lib/x86_64-linux-gnu/obs-plugins/` y `/usr/share/obs/obs-plugins/squircle` en `/usr/local/share/obs/obs-plugins/`.

## Transparencia y uso de IA

Siguiendo las [directrices de recursos de OBS](https://obsproject.com/forum/resources/) y la [política de IA de OBS Studio](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **Asistencia de IA:** Este plugin se desarrolló con apoyo de asistentes de programación de IA para la implementación en C, el shader GPU de función de distancia, el CI multiplataforma y la documentación, bajo dirección, revisión y pruebas del autor.
- **Verificación y pruebas:** Compilado en CI para Windows, macOS y Ubuntu, y probado en vivo en OBS Studio 33 en Windows (los paquetes de macOS y Ubuntu salen del mismo código sin pruebas en hardware).

---

## English

An OBS Studio source that draws a **squircle**: a rectangle with superellipse corners (|x|ⁿ + |y|ⁿ = 1), the iOS icon shape. It is drawn on the GPU from a signed distance function, so edges stay anti-aliased at any size and scale.

- **Width** and **Height** in pixels.
- **Corner roundness** (0–100 %): radius as a percentage of half the shorter side; 100 % on a square gives the classic squircle.
- **Corner curvature** (2–12): 2 = circular corners (a regular rounded rectangle); 4–5 = squircle; higher values approach a sharp corner.
- **Fill color** and **border color**, both with alpha. A transparent fill leaves just the outline.
- **Border width** (px), drawn inward.

**Download:** [latest release](https://github.com/hjmeneses/obs-squircle/releases/latest) (built for OBS 33; tested on Windows, macOS and Ubuntu packages untested). Windows: with OBS closed, extract the zip into `C:\ProgramData\obs-studio\plugins`. Ubuntu: `sudo apt install ./squircle-<version>-x86_64-linux-gnu.deb`. macOS: install the `.pkg`. Then **+ → Squircle** in a scene. Build with the commands above.

### macOS and Linux

The plugin is built in CI for macOS and Ubuntu on every change. Its GPU effect (`data/effects/squircle.effect`) was also checked without opening OBS, using the same GLSL translation OBS performs on macOS and Linux and compiling the result with glslang (the OpenGL reference compiler), as well as with the Direct3D compiler: it compiles on both. It was also tried in real OBS 33. The effect loads without errors on OpenGL and Direct3D on Windows, and on OpenGL with Mesa on Ubuntu 26.04 (WSL). On that Ubuntu the plugin was installed from the release `.deb`, OBS loaded it, and the screenshots show the shape. It still needs a try on a Mac; if something looks different there, please open an issue.

On Linux, the `.deb` installs to `/usr`, where the OBS from the Ubuntu PPA (`ppa:obsproject/obs-studio`) looks for plugins. The OBS `.deb` published on GitHub installs to `/usr/local` and doesn't look in `/usr`. With that OBS, link `/usr/lib/x86_64-linux-gnu/obs-plugins/squircle.so` into `/usr/local/lib/x86_64-linux-gnu/obs-plugins/` and `/usr/share/obs/obs-plugins/squircle` into `/usr/local/share/obs/obs-plugins/`.

### Development Transparency & AI Disclosure

In compliance with the [OBS Project Resource Guidelines](https://obsproject.com/forum/resources/) and the [OBS AI/Machine Learning Policy](https://github.com/obsproject/obs-studio/blob/master/CONTRIBUTING.md#aimachine-learning-policy):

- **AI Assistance:** This plugin was developed with the assistance of AI coding tools for C implementation, the GPU signed-distance shader, cross-platform CI, and documentation, under the author's direction, review, and testing.
- **Verification & Testing:** Built in CI for Windows, macOS, and Ubuntu, and tested live in OBS Studio 33 on Windows (macOS and Ubuntu packages are built from the same code and untested on hardware).

## License

GPL-2.0, like the OBS plugin template it is based on.
