<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Flashcards Game</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; padding: 20px; }
    .card { 
      width: 250px; height: 150px; margin: 20px auto; 
      border: 2px solid #333; border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 20px; cursor: pointer;
      background: #f4f4f4; 
    }
  </style>
</head>
<body>
  <h1>Flashcards</h1>
  <div id="card" class="card"></div>
  <button onclick="nextCard()">Next</button>

  <script>
    const words = ["sunrise","rent","expensive","savory","buy","foreign","well","mistake","sunset",
    "behave","came to mind","came up","moan","hard","roommate","rooted","beginning","same","main",
    "train","amount","hold back","quick","screen","middle","replacement","improvement","busy","keep",
    "usual","staff","find","basically","brake up"];

    let index = 0;
    let flipped = false;

    const card = document.getElementById('card');

    function showCard() {
      card.innerText = flipped ? "Example: Use '" + words[index] + "' in a sentence." : words[index];
    }

    card.onclick = () => { flipped = !flipped; showCard(); }
    function nextCard() {
      index = (index + 1) % words.length;
      flipped = false;
      showCard();
    }
    showCard();
  </script>
</body>
</html>
