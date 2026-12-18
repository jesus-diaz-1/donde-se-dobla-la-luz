# Donde se dobla la luz

Arrastra hacia la derecha o usa las flechas para juntar los arcos. Pulsa Señal perdida para abrir la dedicatoria. También puedes abrirla directamente y elegir Volver a orbitar.

La ilustración es una interpretación artística. Para generar plasma.webp se calcularon trayectorias de luz inspiradas en la geometría de Schwarzschild y sus intersecciones con un disco de gas turbulento. La exposición y el brillo asimétrico se ajustaron con fines visuales. El shader WebGL desplaza filamentos de gas a distintas velocidades sobre el disco y su imagen curvada. Usa una textura procedural pequeña incrustada en index.html. El gesto mueve la escena con una breve inercia al soltar. La resolución se ajusta al tiempo de dibujo y la animación se pausa fuera de vista. Sin WebGL se conserva la imagen original con movimiento manual y el mismo recorrido. Con movimiento reducido se desactivan los bucles y la transición de la dedicatoria.

Para cambiar el texto edita el blockquote de index.html. Mantén ambos archivos en la misma carpeta y sirve la raíz de main con GitHub Pages. No necesita claves ni dependencias externas.
