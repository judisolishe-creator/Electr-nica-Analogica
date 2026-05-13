<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Portafolio Escolar</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f4f4f4;
    }

    header {
      background: #222;
      color: white;
      text-align: center;
      padding: 20px;
    }

    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 30px;
    }

    .folder {
      background: white;
      border-radius: 12px;
      padding: 20px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      text-align: center;
    }

    .folder h2 {
      margin-bottom: 15px;
    }

    input {
      margin-top: 10px;
      width: 100%;
    }

    .files {
      margin-top: 15px;
      text-align: left;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Portafolio Escolar</h1>
    <p>Organizado por unidades</p>
  </header>

  <div class="container">

    <div class="folder">
      <h2>Unidad 1</h2>
      <input type="file" multiple onchange="mostrarArchivos(event, 'u1')">
      <div class="files" id="u1"></div>
    </div>

    <div class="folder">
      <h2>Unidad 2</h2>
      <input type="file" multiple onchange="mostrarArchivos(event, 'u2')">
      <div class="files" id="u2"></div>
    </div>

    <div class="folder">
      <h2>Unidad 3</h2>
      <input type="file" multiple onchange="mostrarArchivos(event, 'u3')">
      <div class="files" id="u3"></div>
    </div>

    <div class="folder">
      <h2>Unidad 4</h2>
      <input type="file" multiple onchange="mostrarArchivos(event, 'u4')">
      <div class="files" id="u4"></div>
    </div>

  </div>

  <script>
    function mostrarArchivos(event, id) {
      const lista = document.getElementById(id);
      lista.innerHTML = "";

      for (let archivo of event.target.files) {
        const item = document.createElement('p');
        item.textContent = archivo.name;
        lista.appendChild(item);
      }
    }
  </script>

</body>
</html>
