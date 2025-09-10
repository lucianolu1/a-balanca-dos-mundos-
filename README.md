<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>A Balança dos Mundos</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #fff;
      text-align: center;
    }
    h1 {
      color: #0074D9;
      margin-top: 50px;
      font-size: 3em;
    }
    .maps {
      display: flex;
      justify-content: center;
      margin: 50px 0;
      gap: 50px;
    }
    .map {
      width: 200px;
      height: 150px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-weight: bold;
      font-size: 1em;
      background-size: cover;
      border-radius: 10px;
    }
    .usa {
      background-image: url('https://upload.wikimedia.org/wikipedia/en/a/a4/Flag_of_the_United_States.svg');
    }
    .eu {
      background-image: url('https://upload.wikimedia.org/wikipedia/commons/b/b7/Flag_of_Europe.svg');
    }
    .downloads {
      margin: 50px auto;
      max-width: 800px;
      text-align: left;
    }
    .downloads h2 {
      font-size: 2em;
      margin-bottom: 20px;
      color: #0074D9;
    }
    .downloads ul {
      list-style: none;
      padding: 0;
    }
    .downloads li {
      margin: 5px 0;
    }
    .downloads a {
      text-decoration: none;
      color: #0074D9;
    }
    .downloads a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <h1>A Balança dos Mundos</h1>

  <div class="maps">
    <div class="map usa">Estados Unidos</div>
    <div class="map eu">Europa</div>
  </div>

  <div class="downloads">
    <h2>Videoaulas Disponíveis (simuladas)</h2>
    <ul id="videoaulas"></ul>
  </div>

  <script>
    // Lista de filósofos/intelectuais simulada
    const filosofos = [
      "Filósofo A","Filósofo B","Filósofo C","Filósofo D","Filósofo E",
      "Filósofo F","Filósofo G","Filósofo H","Filósofo I","Filósofo J",
      "Filósofo K","Filósofo L","Filósofo M","Filósofo N","Filósofo O",
      "Filósofo P","Filósofo Q","Filósofo R","Filósofo S","Filósofo T",
      "Filósofo U","Filósofo V","Filósofo W","Filósofo X","Filósofo Y",
      "Filósofo Z"
    ];

    const ul = document.getElementById("videoaulas");

    // Gerar 130 videoaulas simuladas
    for (let i = 1; i <= 130; i++) {
      // Seleciona um filósofo da lista de exemplo (apenas para variação)
      const filosofo = filosofos[i % filosofos.length];
      const li = document.createElement("li");
      const a = document.createElement("a");
      a.href = "#"; // Aqui você pode colocar o link real do download
      a.download = `Videoaula ${i} - ${filosofo}`;
      a.textContent = `Videoaula ${i} – ${filosofo}`;
      li.appendChild(a);
      ul.appendChild(li);
    }

    console.log("Lista de 130 videoaulas simuladas carregada!");
  </script>

</body>
</html>
