# Fundamentos de UX/UI

## Ejercicio 1 - Crear el Proyecto

### Crear archivo de Index
Revisar en [index.html](index.html)
```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <title>pagina1</title>
    <link rel="stylesheet" href="estilos.css">
</head>

<body>
    <h4>FORMULARIO DE REGISTRO DE PARTICIPANTES DEL TALLER</h4>
    <img src="img/banner.png">
    <p>Ingrese los datos solicitados y presione el boton para procesar la solicitud.</p>
    <input id="nombre" placeholder="Nombre">
    <input id="correo" placeholder="Correo">
    <input id="telefono" placeholder="Telefono">
    <select id="taller">
        <option>Node.js</option>
        <option>Figma</option>
        <option>Git</option>
        <option>Testing</option>
        <option>CSS</option>
        <option>APIs</option>
        <option>React</option>
        <option>GitHub</option>
        <option>HTML</option>
        <option>Accesibilidad</option>
        <option>JavaScript</option>
        <option>Markdown</option>
    </select>
    <a href="#" id="borrar">BORRAR TODO</a>
    <button id="enviar">ok</button>
    <script src="app.js"></script>
</body>

</html>
```

### Crear archivo de estilos
Revisar en [estilos.css](estilos.css)
```css
body {
  font-family: "Times New Roman";
  text-align: center;
  color: #b5b5b5;
  margin: 0;
}
h4 {
  font-size: 12px;
}
p {
  font-size: 11px;
  margin: 0;
}
input,
select {
  border: none;
  border-bottom: 1px solid #eeeeee;
  margin: 0;
}
button {
  font-size: 9px;
  padding: 1px 3px;
  background: #ddd;
  color: #fff;
  border: none;
}
a {
  color: red;
  font-size: 20px;
  font-weight: bold;
}
*:focus {
  outline: none;
}

```
### Crear archivo de aplicacion
Revisar en [app.js](app.js)
```js
document.getElementById("enviar").addEventListener("click", function () {
  console.log("enviado");
});
document.getElementById("borrar").addEventListener("click", function () {
  document.querySelectorAll("input").forEach(function (campo) {
    campo.value = "";
  });
});

```

### Abrir pagina

![Screenshot_Pagina](src/screenshots/Ejercicio1_Pagina.PNG)


## Ejercicio 2 - Auditar la interfaz con las heurísticas de Nielsen

> La heurística es una técnica o regla práctica para resolver problemas, tomar decisiones o hacer descubrimientos de forma rápida, usando atajos mentales o métodos aproximados en lugar de un análisis exhaustivo

### Heurísticas de Nielsen

**Usar la página como usuario**. Haz estas cinco pruebas y fíjate en lo que pasa:

- Escribe tu nombre y pasa al siguiente campo. ¿Sigues viendo qué dato iba en el primero?
- En el correo escribe correo-sin-arroba y pulsa ok. ¿Te avisa algo la página?
- Llena todo y pulsa ok. ¿Sabes si te inscribiste?
- Pulsa la tecla Tab varias veces. ¿Ves en qué elemento estás?
- Busca «Figma» en la lista de talleres y luego haz clic en BORRAR TODO. ¿Te pidió confirmar? ¿Puedes deshacer?

| Heurstica | Problema que encontraste | Gravedad
| ---- | ---- | ---- |
| Visibilidad del estado | Al pulsar <<ok>> no aparece ningún mensaje: no sé si me inscribí | Alta |
| Coincidencia con el mundo real | No se avisa que un correo sin arroba no es posible o un mensaje de error. | Alta |
| Control y libertad | El botón BORRAR TODO  | Medio|
| Prevención de errores | El botón de BORRAR TODO no ofrece una ventana de confirmación o deshacer el cambio.| Baja |
| Reconocer, no recordar | No se le facilita al usuario qué información falta para registrarse. | Alta |
| Accesibilidad | Los textos son pequeños y los botones no son cómodos de interactuar. | Medio |
| Principios visuales | El botón BORRAR TODO es lo más resaltante de la jerarquía visual. | Medio |

## Ejercicio 3 - Reestructurar el HTML pensando en la persona

### Actualizar el html

```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inscripción al taller</title>
    <link rel="stylesheet" href="estilos.css">
</head>

<body>
    <main class="tarjeta">
        <img src="img/banner.png" alt="Estudiantes programando en el laboratorio">
        <h1>Inscríbete al taller</h1>
        <p class="ayuda">Completa tus datos. Todos los campos son obligatorios.</p>
        <form id="formulario" novalidate>
            <fieldset>
                <legend>1. Tus datos</legend>
                <label for="nombre">Nombre completo</label>
                <input id="nombre" type="text" autocomplete="name" required>
                <label for="correo">Correo electrónico</label>
                <input id="correo" type="email" autocomplete="email" placeholder="nombre@tecsup.edu.pe" required>
                <label for="telefono">Celular</label>
                <input id="telefono" type="tel" placeholder="999 888 777" required>
            </fieldset>
            <fieldset>
                <legend>2. Tu taller</legend>
                <label for="taller">Elige un taller</label>
                <select id="taller" required>
                    <option value="">Selecciona una opción</option>
                    <optgroup label="Control de versiones">
                        <option>Git</option>
                        <option>GitHub</option>
                        <option>Markdown</option>
                    </optgroup>
                    <optgroup label="Desarrollo web">
                        <option>HTML</option>
                        <option>CSS</option>
                        <option>JavaScript</option>
                        <option>React</option>
                        <option>Node.js</option>
                        <option>APIs</option>
                    </optgroup>
                    <optgroup label="Diseño y calidad">
                        <option>Figma</option>
                        <option>Accesibilidad</option>
                        <option>Testing</option>
                    </optgroup>
                </select>
            </fieldset>
            <p id="mensaje" class="mensaje" role="status"></p>
            <div class="acciones">
                <button type="submit" class="boton-principal">Inscribirme</button>
                <button type="reset" class="boton-secundario">Limpiar formulario</button>
            </div>
        </form>
    </main>
    <script src="app.js"></script>
</body>

</html>
```

| Cambio | Principio | Por qué ayuda |
| --- | --- | --- |
| `<label>` en lugar de `placeholder` | Reconocer, no recordar | La etiqueta no desaparece al escribir; la persona no tiene que recordar qué iba en cada campo. |
| «Inscribirme» en lugar de «ok» y un título que habla de tú | Coincidencia con el mundo real | Se usa el lenguaje de quien se inscribe, no el del sistema («procesar la solicitud»). |
| `<optgroup>` con 3 categorías | Ley de Hick | Más opciones a la vez significan más tiempo para decidir. Agrupadas, primero eliges la categoría y después el taller. |
| Dos `<fieldset>` numerados | Ley de Miller | Recordamos unos 7 elementos a la vez. Dividir el formulario en bloques cortos reduce la carga de memoria. |
| `type="email"`, `required` y ejemplo de formato | Prevención de errores | El navegador ya sabe qué es un correo válido y la persona ve el formato esperado antes de escribir. |
| `alt` en la imagen | Accesibilidad | Un lector de pantalla lee el texto alternativo a quien no puede ver la imagen. |

## Ejercicio 4 - Visibilidad del estado, prevención de errores y control

### Acualizar el app.js
```js
const formulario = document.getElementById("formulario");
const mensaje = document.getElementById("mensaje");
const boton = formulario.querySelector(".boton-principal");
function mostrarMensaje(texto, tipo) {
  mensaje.textContent = texto;
  mensaje.className = "mensaje " + tipo;
}
formulario.addEventListener("submit", function (evento) {
  evento.preventDefault();
  formulario.classList.add("validado");
  if (!formulario.checkValidity()) {
    mostrarMensaje("Revisa los campos marcados en rojo.", "error");
    formulario.querySelector("input:invalid, select:invalid").focus();
    return;
  }
  boton.disabled = true;
  boton.textContent = "Enviando...";
  mostrarMensaje("Enviando tu inscripción...", "info");
  setTimeout(function () {
    boton.disabled = false;
    boton.textContent = "Inscribirme";
    const taller = document.getElementById("taller").value;
    mostrarMensaje(
      "¡Listo! Quedaste inscrito en el taller de " + taller + ".",
      "exito",
    );
  }, 1500);
});
formulario.addEventListener("reset", function (evento) {
  if (!confirm("¿Seguro que quieres borrar todos los datos del formulario?")) {
    evento.preventDefault();
    return;
  }
  formulario.classList.remove("validado");
  mostrarMensaje("Formulario limpio. Puedes empezar de nuevo.", "info");
});

```

## Ejercicio 5 -  Principios visuales, ley de Fitts y accesibilidad en el CSS

### Actualizar el estilos.css
```css
:root {
  --color-primario: #0b5cad;
  --color-texto: #1f2933;
  --color-suave: #52606d;
  --color-borde: #9aa5b1;
  --color-fondo: #f4f6f8;
  --color-error: #b42318;
  --color-exito: #067647;
  --espacio: 16px;
}
* {
  box-sizing: border-box;
}
body {
  margin: 0;
  padding: var(--espacio);
  font-family: Arial, Helvetica, sans-serif;
  font-size: 16px;
  line-height: 1.5;
  color: var(--color-texto);
  background: var(--color-fondo);
}
.tarjeta {
  max-width: 480px;
  margin: 32px auto;
  padding: 32px;
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}
.tarjeta img {
  width: 100%;
  border-radius: 8px;
}
h1 {
  font-size: 28px;
  margin: 16px 0 4px;
}
.ayuda {
  color: var(--color-suave);
  margin: 0 0 24px;
}
fieldset {
  border: none;
  padding: 0;
  margin: 0 0 24px;
}
legend {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 8px;
}
label {
  display: block;
  font-weight: bold;
  margin: 12px 0 4px;
}
input,
select {
  width: 100%;
  min-height: 44px;
  padding: 8px 12px;
  font-size: 16px;
  border: 1px solid var(--color-borde);
  border-radius: 8px;
}
.validado input:invalid,
.validado select:invalid {
  border: 2px solid var(--color-error);
}
.acciones {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}
button {
  min-height: 44px;
  padding: 10px 20px;
  font-size: 16px;
  border-radius: 8px;
  cursor: pointer;
}

.boton-principal {
  flex: 1;
  background: var(--color-primario);
  color: #ffffff;
  border: none;
  font-weight: bold;
}
.boton-principal:disabled {
  opacity: 0.6;
  cursor: wait;
}
.boton-secundario {
  background: transparent;
  color: var(--color-suave);
  border: 1px solid var(--color-borde);
}
:focus-visible {
  outline: 3px solid #f59e0b;
  outline-offset: 2px;
}
.mensaje {
  min-height: 24px;
  font-weight: bold;
}
.mensaje.error {
  color: var(--color-error);
}
.mensaje.exito {
  color: var(--color-exito);
}
.mensaje.info {
  color: var(--color-primario);
}
```

| Principio | Dónde está en el código |
| --- | --- |
| Jerarquía visual | `h1` de `28px` frente a texto de `16px`; el botón principal relleno y el secundario solo con borde. |
| Color | Variables en `:root`: un solo color primario para la acción, rojo solo para errores y verde solo para éxito. |
| Tipografía | Arial a `16px` con `line-height: 1.5`. Nada por debajo de `16px` en campos y botones. |
| Espaciado | Múltiplos de 8 (8, 16, 24, 32): más aire entre bloques que dentro de un bloque. |
| Ley de Fitts | El botón principal crece con `flex: 1` y queda separado `24px` de «Limpiar» para no pulsarlo por error. |
| Tamaño táctil | `min-height: 44px` en campos y botones: cómodos de tocar con el dedo. |
| Contraste | Texto `#1f2933` sobre blanco (más de 14:1) en lugar de `#b5b5b5` (menos de 2:1). |
| Foco visible | `:focus-visible` dibuja un borde naranja de `3px` al navegar con Tab, en lugar de `outline: none`. |

## Ejercicio 6 - Verificar la accesibilidad y publicar con GitHub Pages

> Que algo «se vea bien» en tu pantalla no prueba que sea accesible. Hoy lo compruebas con dos pruebas manuales y una herramienta automática, y luego lo publicas para que cualquiera lo use desde su celular.

1. Prueba de teclado. Recarga la página, deja el mouse a un lado y recorre todo el formulario solo con Tab, Shift + Tab, las flechas y Enter.

    ***Resultado esperado**: Siempre ves un borde naranja sobre el elemento activo y puedes inscribirte sin tocar el mouse.*

2. Prueba de contraste. Haz clic derecho sobre el texto gris de ayuda (debajo del título) › Inspeccionar. En el panel Styles, dentro de la regla .ayuda, haz clic en el cuadrito de color que aparece junto a color y despliega la flecha de Contrast ratio.
    
    ***Resultado esperado**: «Contrast ratio» de aproximadamente 6.4, con una marca verde en AA. La línea AAA aparece sin marca.*
    > AA es el nivel mínimo que exigen las pautas WCAG: 4.5:1 para texto normal. AAA es un nivel mejorado que pide 7:1. Este curso exige AA. Si inspeccionas el título o las etiquetas (texto #1f2933, unos 14.7:1) verás las dos marcas. Atajo: con Ctrl + Shift + C y el mouse sobre cualquier texto, el recuadro emergente muestra su contraste.
3. Auditoría con Lighthouse. Pulsa F12 y abre la pestaña Lighthouse (si no aparece, búscala en el botón »). Marca solo Accessibility, elige Desktop y pulsa Analyze page load.
    
    ***Resultado esperado**: Un puntaje de Accesibilidad de 90 o más, en verde.*
    > Lighthouse revisa de forma automática el contraste, los alt, las etiquetas de los campos y el idioma de la página, entre otras cosas. Un 100 no significa que la página sea perfecta: solo que pasó las reglas que una máquina puede comprobar. La prueba de teclado sigue siendo tuya.

![Ejercicio 6 Auditoria](src/screenshots/Ejercicio6_Auditoria.PNG)

