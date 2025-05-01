Welcome to the http-abc-123.github.io wiki!
<!DOCTYPE html>
 <html lang="en">
 <head>
   <meta charset="UTF-8" />
   <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
   <title>YouTube Lite</title>
   <style>
     * { box-sizing: border-box; }
 
     body {
       margin: 0;
       font-family: 'Segoe UI', sans-serif;
       background: linear-gradient(to right, #dfe9f3, #ffffff);
       color: #000;
       display: flex;
       flex-direction: column;
       transition: background 0.3s, color 0.3s;
     }
 
     .dark-mode {
       background: #181818;
       color: #fff;
     }
 
     header {
       background: #ff0000;
       color: #fff;
       padding: 15px 20px;
       display: flex;
       flex-wrap: wrap;
       justify-content: space-between;
       align-items: center;
     }
 
     .logo {
       font-size: 1.8rem;
       font-weight: bold;
     }
 
     .search-bar {
       flex: 1;
       max-width: 400px;
       margin: 10px;
     }
 
     .search-bar input {
       width: 100%;
       padding: 8px;
       border-radius: 4px;
       border: none;
       font-size: 16px;
     }
 
     .toggle-btn {
       background: #fff;
       color: #ff0000;
       border: none;
       padding: 8px 15px;
       border-radius: 4px;
       cursor: pointer;
       font-weight: bold;
     }
 
     .main-content {
       display: flex;
     }
 
     .video-grid {
       display: grid;
       grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
       gap: 20px;
       padding: 20px;
       flex: 1;
     }
 
     .video-card, .short-card {
       background: #fff;
       padding: 10px;
       border-radius: 10px;
       box-shadow: 0 2px 5px rgba(0,0,0,0.1);
       transition: 0.3s;
     }
 
     .video-card:hover, .short-card:hover {
       transform: translateY(-5px);
     }
 
     .dark-mode .video-card,
     .dark-mode .short-card {
       background: #242424;
     }
 
     .video-card iframe {
       width: 100%;
       height: 180px;
       border-radius: 8px;
     }
 
     .short-card video {
       width: 100%;
       aspect-ratio: 9 / 16;
       border-radius: 10px;
       object-fit: cover;
     }
 
     .video-title {
       margin-top: 10px;
       font-size: 16px;
       font-weight: 500;
     }
 
     .sidebar {
       width: 200px;
       padding: 20px;
       border-left: 2px solid #ddd;
       background: #fff;
     }
 
     .sidebar button {
       width: 100%;
       padding: 10px;
       margin-bottom: 10px;
       font-size: 16px;
       border: none;
       border-radius: 6px;
       cursor: pointer;
       font-weight: bold;
       background: #eee;
     }
 
     .sidebar button:hover {
       background: #ddd;
     }
 
     .dark-mode .sidebar {
       background: #222;
       border-color: #444;
     }
 
     @media (max-width: 600px) {
       .video-card iframe {
         height: 200px;
       }
       .main-content {
         flex-direction: column;
       }
       .sidebar {
         width: 100%;
         border-left: none;
         border-top: 2px solid #ccc;
       }
     }
   </style>
 </head>
 <body>
 
   <header>
     <div class="logo">YouTube</div>
     <div class="search-bar">
       <input type="text" id="searchInput" placeholder="Search..." oninput="filterContent()">
     </div>
     <button class="toggle-btn" onclick="toggleDarkMode()">🌙 Dark Mode</button>
   </header>
 
   <div class="main-content">
     <div class="video-grid" id="contentGrid"></div>
 
     <div class="sidebar">
       <button onclick="showVideos()">📺 Videos</button>
       <button onclick="showShorts()">📱 Shorts</button>
     </div>
   </div>
 
 <script>
   const videoData = [
     { title: "Soothing Lofi - 1", url: "https://www.youtube.com/embed/jfKfPfyJRdk" },
     { title: "Relaxing Piano", url: "https://www.youtube.com/embed/1ZYbU82GVz4" },
     { title: "Calm Study Beats", url: "https://www.youtube.com/embed/4xDzrJKXOOY" },
     { title: "Paisa", url: "https://www.youtube.com/embed/Tb3x5I0ulCg" },
     { title: "thugesh show", url: "https://www.youtube.com/embed/Gj75E31JYe4" },
     { title: "yogi baba", url: "https://www.youtube.com/embed/bWOL7bbtpYs" },
     { title: "ravi gupta", url: "https://www.youtube.com/embed/GqqwbcgOHek" },
     { title: "Ryan trhan", url: "https://www.youtube.com/embed/ymvjfu_Hm_8" },
     { title: "wavy", url: "https://www.youtube.com/embed/XTp5jaRU3Ws" },
     { title: "Tanmay bhat", url: "https://www.youtube.com/embed/bg7PJgHdZqI" },
     { title: "2 sloggers", url: "https://www.youtube.com/embed/ES4ZeziHkA8" },
     { title: "tanmay bhat", url: "https://www.youtube.com/embed/5d8DpqthAGo" },
     { title: "oktested", url: "https://www.youtube.com/embed/NQWq7gcKyvU" },
     { title: "ryan", url: "https://www.youtube.com/embed/S0OHw58IjJk" },
     { title: "MWB", url: "https://www.youtube.com/embed/4RcThoRG46c" },
     { title: "mythpat and suhani", url: "https://www.youtube.com/embed/1Ur3Mii4lEQ" },
     { title: "tanmay bhat", url: "https://www.youtube.com/embed/9d9ExdoTjE8" },
     { title: "sahiba", url: "https://www.youtube.com/embed/cd4EvJdMrzM" },
     { title: "oktested", url: "https://www.youtube.com/embed/Mu3aWed8GhQ" },
     { title: "Tanmay bhat", url: "https://www.youtube.com/embed/pOa5Mp6Gvac" },
     { title: "yogi baba", url: "https://www.youtube.com/embed/3Pw6cpYo4KE" },
     { title: "harsh gujral", url: "https://www.youtube.com/embed/xf-O1pnT5Hs" },
     { title: "pranav sharma", url: "https://www.youtube.com/embed/k6zMUscyo3s" },
     { title: "delulu express", url: "https://www.youtube.com/embed/NVg3bRE8q8U" },
     { title: "angry young man", url: "https://www.youtube.com/embed/SVRH-pBw0cc" },
     { title: "naya bharat", url: "https://www.youtube.com/embed/2PnbFqm1vUY" },
     { title: "gaurav gupta", url: "https://www.youtube.com/embed/fTWMWlA88eg" }
   ];
 
 const shortData = [
   { title: "Short 1", url: "https://www.youtube.com/embed/A6Ep-aB_k8w" },
   { title: "Short 2", url: "https://www.youtube.com/embed/3juD91EThtY" },
   { title: "Short 3", url: "https://www.youtube.com/embed/XfdtA-96ZEI" },
   { title: "Short 4", url: "https://www.youtube.com/embed/xr5WBNr4YOU" },
   { title: "Short 5", url: "https://www.youtube.com/embed/lIOiMI65VTw" },
   { title: "Short 6", url: "https://www.youtube.com/embed/zkB4ogpCdAY" },
   { title: "Short 7", url: "https://www.youtube.com/embed/AjKIPBzD7HY" },
   { title: "Short 8", url: "https://www.youtube.com/embed/FMsNiv4Wo6E" },
   { title: "Short 9", url: "https://www.youtube.com/embed/H0oYjPZCe8A" },
   { title: "Short 10", url: "https://www.youtube.com/embed/mUREJHC8s2g" },
   { title: "Short 11", url: "https://www.youtube.com/embed/3o2cfVndBDk" },
   { title: "Short 12", url: "https://www.youtube.com/embed/U2mS1r-sLis" },
   { title: "Short 13", url: "https://www.youtube.com/embed/zlH1thAPX0U" },
   { title: "Short 14", url: "https://www.youtube.com/embed/jouGTWMUKas" },
   { title: "Short 15", url: "https://www.youtube.com/embed/iWacrb4TWUw" },
   { title: "Short 16", url: "https://www.youtube.com/embed/C-mPgiJP9Y8" },
   { title: "Short 17", url: "https://www.youtube.com/embed/PTbrQeQjR9c" },
   { title: "Short 18", url: "https://www.youtube.com/embed/_7cPWggqPf8" },
   { title: "Short 19", url: "https://www.youtube.com/embed/HbIvY7dVPWk" },
   { title: "Short 20", url: "https://www.youtube.com/embed/Cd-VI25CtV4" }
 ];
 
 
     const grid = document.getElementById("contentGrid");
     let currentType = 'video';
 
     function shuffleArray(arr) {
       for (let i = arr.length - 1; i > 0; i--) {
         const j = Math.floor(Math.random() * (i + 1));
         [arr[i], arr[j]] = [arr[j], arr[i]];
       }
     }
 
     function renderVideos(data) {
       grid.innerHTML = '';
       data.forEach(video => {
         const card = document.createElement('div');
         card.className = "video-card";
         card.innerHTML = `
           <iframe src="${video.url}" frameborder="0" allowfullscreen></iframe>
           <div class="video-title">${video.title}</div>
         `;
         grid.appendChild(card);
       });
     }
 
 function renderShorts(data) {
   grid.innerHTML = '';
   data.forEach(short => {
     const card = document.createElement('div');
     card.className = "short-card";
 
     const iframe = document.createElement("iframe");
     iframe.src = short.url + "?enablejsapi=1&rel=0&modestbranding=1";
     iframe.allow = "autoplay; encrypted-media";
     iframe.allowFullscreen = true;
     iframe.style.width = "100%";
     iframe.style.aspectRatio = "9/16";
     iframe.style.borderRadius = "10px";
     iframe.frameBorder = "0";
 
     const wrapper = document.createElement("div");
     wrapper.style.position = "relative";
     wrapper.appendChild(iframe);
 
     const title = document.createElement("div");
     title.className = "video-title";
     title.textContent = short.title;
 
     card.appendChild(wrapper);
     card.appendChild(title);
     grid.appendChild(card);
 
     // Hover autoplay via postMessage (YouTube iframe API)
     card.onmouseenter = () => {
       iframe.contentWindow.postMessage('{"event":"command","func":"playVideo","args":""}', '*');
     };
     card.onmouseleave = () => {
       iframe.contentWindow.postMessage('{"event":"command","func":"stopVideo","args":""}', '*');
     };
   });
 }
 
 
     function filterContent() {
       const query = document.getElementById("searchInput").value.toLowerCase();
       if (currentType === 'video') {
         const filtered = videoData.filter(v => v.title.toLowerCase().includes(query));
         renderVideos(filtered);
       } else {
         const filtered = shortData.filter(s => s.title.toLowerCase().includes(query));
         renderShorts(filtered);
       }
     }
 
     function showVideos() {
       currentType = 'video';
       shuffleArray(videoData);
       renderVideos(videoData);
     }
 
     function showShorts() {
       currentType = 'short';
       shuffleArray(shortData);
       renderShorts(shortData);
     }
 
     function toggleDarkMode() {
       document.body.classList.toggle("dark-mode");
     }
 
     // Initial load
     shuffleArray(videoData);
     renderVideos(videoData);
   </script>
 </body>
 </html>