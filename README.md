<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Iel 💙</title>

<style>
* {
  box-sizing: border-box;
  font-family: 'Poppins', sans-serif;
}

body {
  margin: 0;
  height: 100vh;
  background: linear-gradient(180deg, #eaf4ff, #ffffff);
  display: flex;
  justify-content: center;
  align-items: center;
}

.phone {
  width: 360px;
  max-width: 95%;
  background: white;
  border-radius: 26px;
  padding: 22px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.18);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  animation: fade 0.8s ease;
}

@keyframes fade {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  text-align: center;
  color: #2b6cb0;
  margin-bottom: 12px;
}

#text {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  font-size: 14.5px;
  line-height: 1.7;
  color: #2a4365;
  padding: 8px;
  transition: opacity 0.4s ease;
}

img {
  width: 100%;
  border-radius: 18px;
  margin-top: 14px;
  display: none;
  box-shadow: 0 12px 25px rgba(0,0,0,0.2);
}

.photo-text {
  text-align: center;
  font-size: 13px;
  color: #4a6fa5;
  margin-top: 6px;
  display: none;
}

button {
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 14px;
  font-size: 15px;
  margin-top: 10px;
  cursor: pointer;
}

#next {
  background: #3182ce;
  color: white;
}

#dm {
  display: none;
  background: linear-gradient(45deg, #2b6cb0, #63b3ed);
  color: white;
}
</style>
</head>

<body>

<!-- 🎧 MUSIK ROMANTIS / TENANG -->
<audio autoplay loop>
  <source src="https://www.bensound.com/bensound-music/bensound-slowmotion.mp3">
</audio>

<div class="phone">
  <div>
    <h1>💙 For Iel 💙</h1>
    <div id="text"></div>

    <!-- FOTO MUNCUL DI AKHIR -->
    <img id="photo" src="https://i.pinimg.com/originals/bf/38/56/bf3856865137fb85b7065c7524ca58a7.gif" alt="foto kenangan">
    <div id="photoText" class="photo-text">teman baik, kenangan baik 🤍</div>
  </div>

  <div>
    <button id="next">Lanjut ➜</button>
    <button id="dm" onclick="goDM()">Balas ya 💙</button>
  </div>
</div>

<script>
const texts = [
  "Hai Iel 💙",
  "Ini cuma pesan kecil.",
  "Tapi dibuat dengan tulus.",
  "Makasih ya, udah jadi temanku.",
  "Awalnya kamu cuek banget.",
  "Tapi ternyata kamu sweet.",
  "Aku nyaman punya teman kayak kamu.",
  "Dan jujur aja…",
  "aku sayang kamu, sebagai teman 🤍"
];

let index = 0;
const textEl = document.getElementById("text");
const nextBtn = document.getElementById("next");
const photo = document.getElementById("photo");
const photoText = document.getElementById("photoText");
const dmBtn = document.getElementById("dm");

textEl.innerHTML = texts[0];

nextBtn.onclick = () => {
  index++;
  textEl.style.opacity = 0;

  setTimeout(() => {
    if (index < texts.length) {
      textEl.innerHTML = texts[index];
      textEl.style.opacity = 1;
    } else {
      nextBtn.style.display = "none";
      photo.style.display = "block";
      photoText.style.display = "block";
      dmBtn.style.display = "block";
      textEl.innerHTML = "Kalau kamu udah baca semuanya,<br>boleh balas DM ya 🤍";
      textEl.style.opacity = 1;
    }
  }, 300);
};

function goDM() {
  const message = encodeURIComponent(
    "aku udah baca semuanya 🤍\n" +
    "makasih ya, aku senyum bacanya.\n\n" +
    "SAYANG EJAAA IJAHH 💙"
  );

  window.open(
    "https://www.instagram.com/direct/new/?username=drugstprn&text=" + message,
    "_blank"
  );
}
</script>

</body>
</html>
