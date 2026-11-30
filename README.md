# Taller de muebles 3D

App web para diseñar muebles, estantes y repisas en 3D. Funciona en el celular, en tablet y en computadora, sin instalar nada.

## Funciones

- **Barra inferior al seleccionar una pieza:** Parar, Acostar e Inclinar (pregunta los grados y la dirección), además de Medidas y Listo.

- **Botón rojo +:** pide largo, ancho y grosor y agrega la tabla junto al mueble.
- **Gestos sobre la pieza seleccionada:** un dedo la mueve; mantener presionado y arrastrar la sube o baja; dos dedos la giran, la paran o la ladean; doble toque la alterna entre acostada y parada. Mantener presionada cualquier pieza la agarra.

- **Pantalla libre:** el modelo ocupa toda la pantalla. Las herramientas van en rieles a los lados que se pueden ocultar, y el menú se abre como panel deslizable.
- **Posición de cada tabla:** acostar, parar de frente, parar de lado, girar 90° e inclinar, ladear o girar en cualquier ángulo de −180° a 180°.

- **Plantillas:** rectangular, 2 módulos, escalonado, librero abierto, gabinete, cajonera, mesa, banco y repisas flotantes.
- **Medidas en cm:** ancho, alto y fondo; grosor de tabla de 6 a 30 mm.
- **Estructura con botones + / −:** de 2 a 12 escalones, de 1 a 8 módulos, entrepaños, y hasta 8 cajones por módulo o escalón (con frente, costados, trasera y piso). También zoclo, fondo, puertas y jaladeras.
- **Materiales:** pino, encino, nogal, cedro, triplay, MDF y melaminas, o un color propio por pieza.
- **Paleta de dibujo:**
  - Lápiz a mano alzada sobre el frente, el lado o arriba.
  - Herramienta Tabla: una línea horizontal crea un entrepaño, una vertical una división y un rectángulo un frente o puerta.
  - Borrador para quitar trazos y piezas.
- **Insertar y clavar:** eliges largo, ancho, grosor y orientación de una tabla y tocas la cara del mueble donde va; queda pegada a esa cara.
- **Proyecto desde cero:** el botón + de la esquina abre un diseño en blanco y guarda el anterior en Proyectos.
- **Al tocar una pieza:** botón + para duplicarla y bote de basura para eliminarla. Puntos azules en su contorno para estirarla o achicarla, y arrastre para moverla, con ajuste a las orillas cercanas.
- **Edición de piezas:** tamaño, posición, color, mover en pasos de 0.5 a 10 cm, duplicar y quitar.
- **Girar con la mano** en todas direcciones (también por debajo), con un dedo o con el mouse, y botón de giro 360°.
- **Vistas** 3D, frente, atrás, izquierda, derecha, arriba y abajo, con cotas sobre el modelo. Zoom con botones, con la rueda del mouse o con dos dedos. Deshacer y rehacer en la paleta.
- **Lista de corte:** piezas agrupadas, m² de tablero, hojas de 122 × 244 cm (con 15% de merma) y peso aproximado.
- **Proyectos:** se guardan en el navegador. También se puede sacar una imagen del diseño y copiar o pegar su código.

## Publicar con GitHub Pages

1. Sube `index.html` y `README.md` a la raíz del repositorio.
2. Ve a **Settings → Pages**.
3. En **Source** elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. Guarda.
4. En uno o dos minutos la app estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Tecnología

Es un solo archivo HTML con [Three.js r128](https://threejs.org/) y OrbitControls, cargados desde CDN. No necesita compilación ni dependencias locales. Para probarla en tu computadora basta con abrir `index.html` en el navegador.
