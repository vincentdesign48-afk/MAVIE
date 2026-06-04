# MAVIE[index.html.txt](https://github.com/user-attachments/files/28577274/index.html.txt)
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mes vidéos</title>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0b1220;
  color: white;
}

header {
  padding: 30px;
  text-align: center;
  background: #111a2e;
}

h1 {
  margin: 0;
}

.search-bar {
  margin-top: 15px;
  text-align: center;
}

input {
  width: 60%;
  padding: 10px;
  border-radius: 8px;
  border: none;
  outline: none;
}

.container {
  max-width: 1000px;
  margin: auto;
  padding: 20px;
}

.video {
  background: #16233d;
  margin: 20px 0;
  border-radius: 12px;
  overflow: hidden;
  transition: 0.2s;
}

.video:hover {
  transform: scale(1.01);
}

.video iframe {
  width: 100%;
  height: 400px;
}

.video-info {
  padding: 10px;
}

button {
  display: block;
  margin: 20px auto;
  padding: 12px 20px;
  border: none;
  border-radius: 10px;
  background: #2563eb;
  color: white;
  cursor: pointer;
}

button:hover {
  background: #1d4ed8;
}
</style>
</head>

<body>

<header>
  <h1>📺 Mes vidéos</h1>
  <p>Triées automatiquement (récentes → anciennes)</p>

  <div class="search-bar">
    <input type="text" id="search" placeholder="Rechercher une vidéo...">
  </div>
</header>

<div class="container" id="videos"></div>

<button onclick="loadMore()">Charger plus</button>

<script>
const API_KEY = "YOUR_API_KEY";
const CHANNEL_ID = "YOUR_CHANNEL_ID";

let nextPageToken = "";
let allVideos = [];

async function loadVideos() {
  const url = https://www.googleapis.com/youtube/v3/search?key=${API_KEY}&channelId=${CHANNEL_ID}&part=snippet,id&order=date&maxResults=6&pageToken=${nextPageToken || ""};

  const res = await fetch(url);
  const data = await res.json();

  nextPageToken = data.nextPageToken || "";

  const videos = data.items
    .filter(item => item.id.videoId)
    .map(item => ({
      id: item.id.videoId,
      title: item.snippet.title,
      date: item.snippet.publishedAt
    }));

  allVideos = allVideos.concat(videos);

  renderVideos(allVideos);
}

function renderVideos(videos) {
  const container = document.getElementById("videos");
  container.innerHTML = "";

  videos
    .sort((a,b) => new Date(b.date) - new Date(a.date))
    .forEach(video => {
      container.innerHTML += `
        <div class="video">
          <iframe src="https://www.youtube.com/embed/${video.id}" allowfullscreen></iframe>
          <div class="video-info">
            <h3>${video.title}</h3>
            <small>${new Date(video.date).toLocaleDateString()}</small>
          </div>
        </div>
      `;
    });
}

// 🔎 Recherche
document.getElementById("search").addEventListener("input", (e) => {
  const value = e.target.value.toLowerCase();
  const filtered = allVideos.filter(v => v.title.toLowerCase().includes(value));
  renderVideos(filtered);
});

// ➕ Charger plus
function loadMore() {
  if (nextPageToken) loadVideos();
}

// init
loadVideos();
</script>

</body>
</html>
