# Platzi Local

Visor para estudiar sin internet los cursos de tu propia cuenta de Platzi. Muestra tus rutas y cursos, guarda el avance y maneja la cola de descargas.

![Pantalla de inicio, con datos de demostración](docs/screenshots/inicio.png)

## Empezar de cero

Necesita Windows, Python 3.9 o superior, ffmpeg y una cuenta activa de Platzi.

```bat
pip install -U platzi
platzi login
setup.cmd
```

`setup.cmd` revisa que no falte nada y abre el visor en el navegador. Las próximas veces alcanza con `viewer\start.cmd`.

Desde **Descargas** agregás cursos o rutas a la cola. Cuando terminen, **Actualizar catálogo** los suma a la biblioteca.

## Con qué está hecho

El visor es HTML, CSS y JavaScript sin compilar, con un servidor en Python que solo escucha en tu máquina. Las descargas las hace [platzi-downloader](https://github.com/ivansaul/platzi-downloader), de ivansaul (MIT). El uso del visor está en [viewer/README.md](viewer/README.md).
