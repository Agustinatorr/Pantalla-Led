<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=412, height=936, initial-scale=1.0">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      width: 412px;
      height: 936px;
      background-color: #000000;
      color: #ffffff;
      font-family: Arial, Helvetica, sans-serif;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      padding: 35px;
      overflow: hidden;
    }
    #reloj {
      font-size: 76px;
      font-weight: bold;
      color: #00e5ff;
      margin-bottom: 60px;
      letter-spacing: 2px;
    }
    #mensaje {
      font-size: 46px;
      font-weight: bold;
      line-height: 1.35;
      color: #ffffff;
    }
  </style>
</head>
<body>
  <div id="reloj">00:00:00</div>
  <div id="mensaje">Probando Url en pantalla completa y a tiempo real</div>

  <script>
    function actualizarReloj() {
      const ahora = new Date();
      const horas = String(ahora.getHours()).padStart(2, '0');
      const minutos = String(ahora.getMinutes()).padStart(2, '0');
      const segundos = String(ahora.getSeconds()).padStart(2, '0');
      document.getElementById('reloj').textContent = ${horas}:${minutos}:${segundos};
    }
    actualizarReloj();
    setInterval(actualizarReloj, 1000);
  </script>
</body>
</html>
