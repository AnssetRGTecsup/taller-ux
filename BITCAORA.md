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