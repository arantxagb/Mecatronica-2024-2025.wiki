
- Algo muy interesante que hemos aprendido y que yo no sabía es que se podía visualizar ficheros desde el navegador:

![image](https://github.com/user-attachments/assets/af8ef8cc-f1fe-4ec0-a7a1-e7a22b96e7ce)

# Explorando el diseño 2D con Inkscape y gráficos SVG

Hoy me sumergí en el mundo del diseño 2D y los gráficos generados por ordenador, aprendiendo conceptos clave que abren nuevas puertas para la creatividad digital. Usar programas como **Inkscape** permite practicar con gráficos vectoriales y entender sus diferencias respecto a los tradicionales mapas de bits. Aquí comparto mis reflexiones y aprendizajes más destacados.

## Mapas de bits vs. gráficos vectoriales

Un mapa de bits está compuesto por píxeles individuales organizados en una cuadrícula. Estas imágenes, también conocidas como ráster, son geniales para capturar detalles fotográficos, pero tienen un inconveniente: al hacer zoom, los píxeles se notan y la calidad de la imagen se deteriora.

Por otro lado, los gráficos vectoriales están formados por figuras geométricas como líneas, curvas y polígonos. ¿La magia? Puedes ampliar la imagen todo lo que quieras sin perder nitidez. Todo se recalcula automáticamente según el nivel de zoom. Este enfoque es ideal para logotipos, ilustraciones y cualquier diseño que necesite escalabilidad perfecta.

## SVG: El lenguaje del diseño vectorial

El formato **SVG (Scalable Vector Graphics)** es un estándar internacional basado en XML, lo que significa que los diseños se pueden editar tanto visualmente como en código. Este nivel de control permite ajustar detalles, reutilizar elementos y generar gráficos programáticamente.

### Ejemplos prácticos en SVG

1. **Rectángulo básico:**  
   Un rectángulo azul se define con etiquetas `<rect>` y atributos como posición `(x, y)`, ancho (`width`) y alto (`height`).

   ```xml
   <svg width="300" height="130" xmlns="http://www.w3.org/2000/svg">
       <rect width="200" height="100" x="10" y="10" fill="blue" />
   </svg>

2. **Rectángulo con esquinas redondeadas:**
    Usando rx, se añaden esquinas redondeadas, lo que da un toque más suave al diseño.

```xml
<svg width="300" height="200" xmlns="http://www.w3.org/2000/svg">
    <rect x="50" y="50" width="200" height="100" rx="20" ry="20" fill="orange" />
</svg>
```

3. **Círculo y elipse:**
    Dibujar un círculo o una elipse requiere especificar el centro (cx, cy) y el radio (r o rx/ry). Es sorprendente cómo algo tan básico puede ser el inicio de un diseño complejo.

- Círculo:
```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
    <circle cx="100" cy="100" r="50" fill="blue" />
</svg>
```

- Elipse:
```xml
<svg width="300" height="200" xmlns="http://www.w3.org/2000/svg">
    <ellipse cx="150" cy="100" rx="100" ry="50" fill="green" />
</svg>
```

4. **Línea recta y triángulo:**
    Las líneas (<line>) y los polígonos (<polygon>) permiten crear formas simples y también combinaciones más sofisticadas.
- Linea:
```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
    <line x1="20" y1="20" x2="180" y2="180" stroke="red" stroke-width="2" />
</svg>
```

- Triángulo:
```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
    <polygon points="100,20 20,180 180,180" fill="purple" />
</svg>
```


5. **Multilíneas y formas libres:**
    La etiqueta <polyline> es perfecta para unir múltiples puntos en una misma figura.
- Polilínea:
```xml
<svg width="300" height="200" xmlns="http://www.w3.org/2000/svg">
    <polyline points="10,50 50,150 150,50 200,150" fill="none" stroke="black" stroke-width="2" />
</svg>
```


### La importancia de practicar con SVG

Editar y experimentar con SVG en editores de texto como VSCode, junto con la visualización en un navegador, es una forma rápida de entender cómo funcionan los parámetros. Además, los archivos SVG son ligeros, escalables y ampliamente compatibles, haciéndolos ideales para diseño web y aplicaciones.
Conclusión

Este viaje al diseño 2D y gráficos vectoriales me recordó que la tecnología no solo es funcional, sino también un lienzo para la creatividad. SVG es una herramienta poderosa y flexible, perfecta para cualquier diseñador o programador que quiera explorar el mundo del arte digital. Estoy emocionada por seguir practicando con Inkscape y crear diseños que sean tan funcionales como hermosos. ¡A seguir aprendiendo! 🌟

- Para el primer ejercicio hemos tenido que hacer otro svg:

![image](https://github.com/user-attachments/assets/457b67ce-1ba4-4eaf-a8d2-d19f6113f089)

- Lo mismo pasa para hacer las esquinass redondeadas:

![image](https://github.com/user-attachments/assets/b68380fe-9a56-44c0-aa99-877370a5b092)

- Tras probar el resto de ejemplos, voy a poner aquí el último que es el que más llama la atención:

[Screencast from 09-18-2024 01:59:33 PM.webm](https://github.com/user-attachments/assets/d74ee3b4-2ff9-423a-b812-450d4868c1f2)

# InkScape

Tras descargarnos InkScape lo abrimos:

![image](https://github.com/user-attachments/assets/e0e687e2-89be-4478-b83a-5bf034ded615)

Este ha sido mi primer diseño:

![image](https://github.com/user-attachments/assets/ce9f8a2d-e11a-4abe-a761-6f29b60b51f4)

Esto ha sido mi intento de robot:

![image](https://github.com/user-attachments/assets/5eeb2034-f9e2-4067-836a-aa2984ed83a2)

Aquí he estado probando más cosas de inkscape:

[Screencast from 09-18-2024 06:08:07 PM.webm](https://github.com/user-attachments/assets/29895dd8-d31e-420d-80d4-6010f37adef3)


Ahora hemos encadenado rectangulos copiando el original varias veces:

![image](https://github.com/user-attachments/assets/fb1c499d-f713-4fc7-affb-f60d972af9a3)

Ahora hacemos que todo sea circular:

![image](https://github.com/user-attachments/assets/a4102d8c-2569-4556-9f38-a158c0d77cf1)

Ahora le pongo relleno:

![image](https://github.com/user-attachments/assets/155d4f2d-db92-4ce1-8dff-678be121efb5)

Y ahora le quitamos el relleno:

![image](https://github.com/user-attachments/assets/091f7cf4-bf89-4d51-85b9-66a80219e9c6)

