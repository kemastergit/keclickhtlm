# Sistema de Imagenes - FastPOS

## Estructura de carpetas

```
img/
├── productos/     # Fotos de productos
├── categorias/    # Iconos de categorias (opcional)
└── ui/            # Iconos de interfaz (opcional)
```

## Como subir fotos de productos

### Opcion 1: Desde la aplicacion (recomendado)
1. Ve a la pantalla "Menu"
2. Toca el boton "+" para agregar un producto
3. En el campo "Imagen", toca para seleccionar una foto
4. La imagen se guarda automaticamente en el sistema

### Opcion 2: Archivos locales
Las imagenes se guardan como **base64** dentro del navegador.
No es necesario colocar archivos en esta carpeta para que funcionen.

## Formatos soportados
- JPG / JPEG
- PNG
- GIF
- WebP

## Tamanos recomendados
- **Productos**: 200x200 px minimo (cuadrado)
- **Categorias**: 100x100 px

## Notas importantes
- Las imagenes se almacenan en el navegador (localStorage)
- Si limpias los datos del navegador, las imagenes se perderan
- Para backup, exporta los datos desde Config