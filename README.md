# 📺 YouTube UI Clone — Learning Project (HTML, CSS, JavaScript)

A responsive **YouTube-inspired user interface** built with **HTML, CSS, and vanilla JavaScript** as a front-end learning project. It recreates the look and feel of a video browsing page — dynamic video cards, live search filtering, and clickable cards that open the real videos on YouTube. It is a UI/DOM-manipulation exercise, not a video platform: there is no backend, no uploads, and no accounts. This project is not affiliated with YouTube.

---

## 🚀 Features

* 🎥 Dynamic video cards (thumbnail, title, channel, views, duration)
* 🔍 Real-time search functionality
* ⌨️ Press **Enter** to search directly on YouTube
* 🖱️ Clickable cards that open videos in a new tab
* 🎨 Auto-generated channel avatars with unique colors
* ⚡ Smooth and responsive UI
* 🌐 Mix of English & Hindi programming tutorials

---

## 🛠️ Technologies Used

* **HTML5** – Page structure
* **CSS3** – Styling and layout
* **JavaScript (Vanilla JS)** – Logic and interactivity

---

## 📁 Project Structure

```
YouTube-Clone/
│
├── index.html        # Main HTML file
├── style.css         # Styling file
├── YouTubeClone.js   # JavaScript logic
└── README.md         # Documentation
```

---

## ⚙️ How the Project Works

* Video data is stored in a **JavaScript array**
* Cards are dynamically generated using DOM manipulation
* Each video card includes:

  * Thumbnail (YouTube preview image)
  * Title
  * Channel name
  * Views & upload time
* Clicking a card opens the video on YouTube in a new tab

---

## 🔎 Search Functionality 

* Filters videos in real-time
* Matches:

  * Video title
  * Channel name
* Press **Enter** → redirects to YouTube search page

---

## 💡 Sample Code

```javascript
// Search filter
document.getElementById('searchInput').addEventListener('input', function () {
    const q = this.value.toLowerCase().trim();
    document.querySelectorAll('.video-card').forEach(card => {
        const title = card.querySelector('.v-title').textContent.toLowerCase();
        const channel = card.querySelector('.v-meta').textContent.toLowerCase();
        card.style.display = (!q || title.includes(q) || channel.includes(q)) ? '' : 'none';
    });
});
```

---

## 📦 Installation & Setup

1. Clone the repository:

```bash
git clone https://github.com/Daimx1214/YouTube-Clone.git
cd YouTube-Clone
```

2. Open the project folder

3. Run `index.html` in your browser

---

## 🎯 Learning Outcomes

This project helps you understand:

* DOM Manipulation
* Event Handling in JavaScript
* Dynamic UI Rendering
* Responsive Web Design
* Clean Code Structure

---

## 📌 Future Improvements

* 📂 Category filtering
* 🌙 Dark / Light mode
* 📱 Enhanced mobile UI

---

## Author / Connect

**Daim Ali** — Full Stack Developer (React, Node.js, ASP.NET Core, WordPress & SEO)

- Portfolio: https://daim-portfolio-wine.vercel.app
- GitHub: https://github.com/Daimx1214
- LinkedIn: https://www.linkedin.com/in/daimx1214
- Fiverr: https://www.fiverr.com/daimx1214
- Email: daimx1214@gmail.com

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!
