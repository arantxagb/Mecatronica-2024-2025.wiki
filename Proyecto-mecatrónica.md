# Proyecto de Mecatrónica

En este blog voy a compartir mi experiencia sobre las partes más desafiantes del proyecto de mecatrónica que realizamos en equipo. Mi responsabilidad principal fue programar la FPGA, establecer una comunicación entre la FPGA y un Arduino para compartir información entre ambas placas, y finalmente montar el proyecto completo.

## FPGA

Para la programación de la FPGA, comencé revisando todas las clases que habíamos tenido y el código visto en ellas. De esos recursos, seleccioné las partes más útiles y las integré en un conjunto que resolviera las necesidades del proyecto. Mi código final quedó de la siguiente forma:

![WhatsApp Image 2024-12-09 at 11 24 49](https://github.com/user-attachments/assets/d00fd97a-61da-4875-9748-dae4e28d506e)

Podemos separar este código en tres secciones principales:

### Música

La música en la FPGA se divide a su vez en dos partes:

1. **Frecuencia de las notas:**

    Aquí definí la frecuencia a la que debe vibrar el zumbador para reproducir cada nota, logrando el efecto deseado.

    ![WhatsApp Image 2024-12-08 at 19 36 53](https://github.com/user-attachments/assets/a837ba30-c088-4b88-b173-0a16e0611e23)

2. **Secuencia de las notas:**

    Esta parte establece la secuencia en que deben sonar las notas. Tuve un problema al intentar repetir una nota sin usar etiquetas duplicadas, así que opté por manejarlo separadamente.

    ![WhatsApp Image 2024-12-08 at 19 37 10](https://github.com/user-attachments/assets/6e07adbd-33b1-40de-879d-53534b9ff157)

Ambas partes están controladas por un temporizador que indica cuándo pasar a la siguiente etiqueta:

![WhatsApp Image 2024-12-09 at 11 26 08](https://github.com/user-attachments/assets/d1215e07-4887-478b-ad59-1080b9942912)

Para implementar la comunicación con el Arduino, usé un mecanismo que permitía cambiar una pantalla al reiniciarse la canción:

![WhatsApp Image 2024-12-08 at 19 37 20(1)](https://github.com/user-attachments/assets/f2e8e644-68d6-4d10-9995-aaab3da49864)

### Motor

Diseñamos un motor que alterna entre tres posibles posiciones. Para lograrlo, utilicé un autómata de estados que controla el cambio de estado mediante tres variables:

![WhatsApp Image 2024-12-08 at 19 37 33](https://github.com/user-attachments/assets/acfd19e5-0de1-47c8-82fe-b5bcdecf450e)

### LED

Finalmente, programé una sección para encender y apagar un LED, lo que servía para verificar que todo se cargaba y funcionaba correctamente:

![WhatsApp Image 2024-12-09 at 11 25 19](https://github.com/user-attachments/assets/703685c6-bfb6-4b30-8765-1230eeb2f680)

---

## Montaje

Esta etapa fue mucho más desafiante de lo que esperaba. Comencé lijando todas las piezas para asegurar que el robot pudiera moverse libremente. Este proceso resultó agotador y me tomó prácticamente un día completo. Al final del día, estaba completamente exhausta.

![image](https://github.com/user-attachments/assets/9e93230c-2210-47ee-aadb-521338e07324)

Al unir las partes, me encontré con dos problemas importantes:
1. Las bases no estaban bien impresas y no encajaban correctamente.
2. No había soporte diseñado para el servo, lo que hacía imposible su funcionamiento tal como estaba planeado.

Decidí resolver ambos problemas utilizando papel como material de soporte:

![image](https://github.com/user-attachments/assets/502f6a37-407c-45cd-92bb-55b16a60142f)

Otro obstáculo fue que una de las placas que planeábamos usar, un Arduino Nano, no funcionó. Tuve que reemplazarla por un Arduino Uno que tenía en casa, pero esto planteó un nuevo problema: la base ahora era demasiado pequeña para dos placas de tamaño completo.

![image](https://github.com/user-attachments/assets/9cf275f1-f772-4d4c-baa3-446d25898e71)

A la mañana siguiente, mientras desayunaba con mi padre, nos dimos cuenta de que el bote de Colacao era del tamaño perfecto para la base. Así que hicimos algunas pruebas:

![image](https://github.com/user-attachments/assets/eb0816ad-c763-45d1-9e35-4b3bb5321b35)

Pensando en la necesidad de acceder a las placas en cualquier momento, decidimos usar velcro para crear una base que se pudiera abrir:



https://github.com/user-attachments/assets/6c3ba01a-e5cf-4c89-8ecc-5b36c0e90796





Finalmente, pintamos la base de negro para que tuviera un acabado más limpio y profesional. Subí todo el código a las placas, conecté una batería portátil y realicé pruebas para confirmar que todo funcionaba correctamente:


https://github.com/user-attachments/assets/6ec9e89e-9761-46db-a3c0-33165f4d0504



---

Trabajar en este proyecto fue una experiencia desafiante pero muy gratificante. Me llevó a resolver problemas de forma creativa y a enfrentar dificultades tanto en la programación como en el montaje físico del robot. Sin duda, aprendí mucho en el proceso y estoy orgullosa del resultado final.
