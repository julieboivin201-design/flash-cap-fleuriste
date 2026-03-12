# flash-cap-fleuriste
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Flashcards CAP Fleuriste</title>
  <link rel="manifest" href="manifest.json">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Flashcards CAP Fleuriste</h1>

  <div id="card">
    <img src="pivoine.jpg" alt="Pivoine" width="200">
    <p>Quel est le nom de cette fleur ?</p>
    <button onclick="showAnswer()">Voir réponse</button>
    <p id="answer" style="display:none">Pivoine</p>
    <button onclick="nextCard()">Je connais</button>
    <button onclick="nextCard()">Je ne connais pas</button>
  </div>

  <script src="script.js"></script>
</body>
</html>

function showAnswer() {
  document.getElementById('answer').style.display = 'block';
}

function nextCard() {
  alert("Ici tu pourrais charger la carte suivante !");
}

{
  "name": "Flashcards CAP Fleuriste",
  "short_name": "FlashCAP",
  "start_url": "/index.html",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#ff99cc",
  "icons": [
    {
      "src": "icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}
