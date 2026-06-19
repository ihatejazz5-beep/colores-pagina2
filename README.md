<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cambiar Color de Fondo</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            transition: background-color 0.5s;
            margin-top: 100px;
        }

        h1 {
            color: #333;
        }

        .boton {
            width: 80px;
            height: 40px;
            border: none;
            margin: 10px;
            cursor: pointer;
            border-radius: 8px;
        }

        #rojo { background-color: red; }
        #azul { background-color: blue; }
        #verde { background-color: green; }
        #amarillo { background-color: yellow; }
        #morado { background-color: purple; }
        #naranja { background-color: orange; }
    </style>
</head>
<body>

    <h1>Selecciona un color de fondo</h1>

    <button id="rojo" class="boton" onclick="cambiarColor('red')"></button>
    <button id="azul" class="boton" onclick="cambiarColor('blue')"></button>
    <button id="verde" class="boton" onclick="cambiarColor('green')"></button>
    <button id="amarillo" class="boton" onclick="cambiarColor('yellow')"></button>
    <button id="morado" class="boton" onclick="cambiarColor('purple')"></button>
    <button id="naranja" class="boton" onclick="cambiarColor('orange')"></button>

    <script>
        function cambiarColor(color) {
            document.body.style.backgroundColor = color;
        }
    </script>

</body>
</html>
