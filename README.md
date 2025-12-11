# FletPractica app

## Run the app

### uv

Run as a desktop app:

```
uv run flet run
```

Run as a web app:

```
uv run flet run --web
```

### Poetry

Install dependencies from `pyproject.toml`:

```
poetry install
```

Run as a desktop app:

```
poetry run flet run
```

Run as a web app:

```
poetry run flet run --web
```

For more details on running the app, refer to the [Getting Started Guide](https://flet.dev/docs/getting-started/).

## Build the app

### Android

```
flet build apk -v
```

For more details on building and signing `.apk` or `.aab`, refer to the [Android Packaging Guide](https://flet.dev/docs/publish/android/).

### iOS

```
flet build ipa -v
```

For more details on building and signing `.ipa`, refer to the [iOS Packaging Guide](https://flet.dev/docs/publish/ios/).

### macOS

```
flet build macos -v
```

For more details on building macOS package, refer to the [macOS Packaging Guide](https://flet.dev/docs/publish/macos/).

### Linux

```
flet build linux -v
```

For more details on building Linux package, refer to the [Linux Packaging Guide](https://flet.dev/docs/publish/linux/).


### Windows

```
flet build windows -v
```

For more details on building Windows package, refer to the [Windows Packaging Guide](https://flet.dev/docs/publish/windows/).


## Descripción de la práctica
En esta práctica desarrollamos un conversor de monedas utilizando la librería Flet en Python. El programa muestra una interfaz gráfica donde el usuario puede escribir una cantidad, elegir el tipo de conversión (por ejemplo, USD a MXN o EUR a USD) y obtener el resultado automáticamente. También incluye un menú desplegable, un botón para convertir y un área donde se muestra el resultado final.

## ¿Cómo lo hicimos?
Primero importamos la librería Flet y configuramos la ventana principal con su título y alineación. Después creamos un diccionario donde guardamos las tasas de conversión entre diferentes monedas.

Luego añadimos los elementos de la interfaz:

Un campo de texto para ingresar la cantidad.

Un menú desplegable para seleccionar el tipo de conversión.

Un botón que realiza el cálculo.

Un texto donde se muestra el resultado.

También programamos la función convertir_click, que toma la cantidad escrita por el usuario, identifica la conversión seleccionada, obtiene la tasa correspondiente, realiza el cálculo y actualiza el resultado en pantalla.

Por último, organizamos todos los elementos dentro de columnas y contenedores para que la aplicación se vea ordenada y funcione correctamente.

## ¿Qué aprendimos?
Aprendimos a hacer una pantallita con Flet usando botones, textos y un menú para elegir la conversión. También vimos cómo hacer que el botón haga algo cuando lo presionamos. Usamos un diccionario para guardar las tasas de cambio y aprendimos a revisar que el usuario escriba números válidos. En general, entendimos cómo juntar la parte visual con la lógica para que la app funcione bien y sea fácil de usar.


