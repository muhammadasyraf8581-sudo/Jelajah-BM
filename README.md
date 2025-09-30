<!DOCTYPE html>
<html lang="ms">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>BM Explorer</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f8f9fa;
    }
    header {
      background: #0077b6;
      color: white;
      padding: 1rem;
      text-align: center;
    }
    nav {
      background: #0096c7;
      padding: 0.5rem;
      text-align: center;
    }
    nav a {
      color: white;
      margin: 0 1rem;
      text-decoration: none;
      font-weight: bold;
    }
    .container {
      padding: 2rem;
    }
    .card {
      background: white;
      border-radius: 12px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      padding: 1.5rem;
      margin-bottom: 1.5rem;
    }
    .btn {
      display: inline-block;
      background: #00b4d8;
      color: white;
      padding: 0.5rem 1rem;
      border-radius: 8px;
      text-decoration: none;
      transition: background 0.3s;
    }
    .btn:hover {
      background: #0077b6;
    }
    /* Chatbox */
    #chatbox {
      border: 1px solid #ccc;
      border-radius: 8px;
      padding: 10px;
      width: 100%;
      max-width: 400px;
      height: 300px;
      overflow-y: auto;
      background: #ffffff;
      margin-bottom: 10px;
    }
    #userInput {
      width: 70%;
      padding: 8px;
    }
    #sendBtn {
      padding: 8px 12px;
      background: #00b4d8;
      color: #fff;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }
    #sendBtn:hover {
      background: #0077b6;
    }
  </style>
</head>
<body>
  <header>
    <h1>BM Explorer</h1>
    <p>Laman Web Interaktif Pembelajaran Bahasa Melayu</p>
  </header>

  <nav>
    <a href="#latihan">Latihan Menulis</a>
    <a href="#perpustakaan">Perpustakaan Digital</a>
    <a href="#permainan">Permainan</a>
    <a href="#kolaborasi">Kolaborasi</a>
    <a href="#chat">Chatbox</a>
  </nav>

  <div class="container">
    <div class="card" id="latihan">
      <h2>Latihan Menulis Ayat</h2>
      <p>Taip ayat anda dan semak kesalahan ejaan atau tatabahasa.</p>
      <textarea rows="3" style="width:100%;"></textarea><br><br>
      <a href="#" class="btn">Semak Ayat</a>
    </div>

    <div class="card" id="perpustakaan">
      <h2>Perpustakaan Digital Mini</h2>
      <p>Baca cerpen, pantun, atau sajak ringkas. Tekan butang dengar untuk mendengar bacaan.</p>
      <a href="#" class="btn">📖 Mula Membaca</a>
    </div>

    <div class="card" id="permainan">
      <h2>Permainan Tatabahasa</h2>
      <p>Main permainan interaktif seperti "Padankan imbuhan" atau "Lengkapkan ayat".</p>
      <a href="#" class="btn">🎮 Mula Bermain</a>
    </div>

    <div class="card" id="kolaborasi">
      <h2>Ruang Kolaborasi</h2>
      <p>Tulis karangan pendek anda dan kongsikan bersama guru dan rakan.</p>
      <a href="#" class="btn">✍️ Hantar Karangan</a>
    </div>

    <div class="card" id="chat">
      <h2>Chatbox Latihan</h2>
      <div id="chatbox">
        <p><b>Bot:</b> Hai! Saya pembantu BM Explorer. Tulis mesej untuk mula berbual.</p>
      </div>
      <input type="text" id="userInput" placeholder="Tulis mesej...">
      <button id="sendBtn" onclick="sendMessage()">Hantar</button>
    </div>
  </div>

  <script>
    function sendMessage() {
      let input = document.getElementById("userInput").value;
      let chatbox = document.getElementById("chatbox");

      if (input.trim() === "") return;

      // Papar mesej user
      chatbox.innerHTML += "<p><b>Anda:</b> " + input + "</p>";

      // Respon ringkas bot
      let response = "Saya belum faham mesej ini 😅";
      if (input.toLowerCase().includes("hai")) {
        response = "Hai juga! Apa khabar?";
      } else if (input.toLowerCase().includes("baik")) {
        response = "Alhamdulillah, bagus! Mari terus belajar BM.";
      } else if (input.toLowerCase().includes("terima kasih")) {
        response = "Sama-sama! Jangan lupa berlatih ya.";
      }

      chatbox.innerHTML += "<p><b>Bot:</b> " + response + "</p>";

      // Kosongkan input
      document.getElementById("userInput").value = "";
      chatbox.scrollTop = chatbox.scrollHeight;
    }
  </script>
</body>
</html>
# Jelajah-BM
