# 🌤 Nimbus Weather

A beautiful animated weather landing page built with pure HTML, CSS, and Canvas API. No frameworks, no dependencies, no images — just one file.

![Preview](https://img.shields.io/badge/HTML-Single%20File-orange?style=flat-square&logo=html5)
![Preview](https://img.shields.io/badge/CSS-Animated%20Gradient-blue?style=flat-square&logo=css3)
![Preview](https://img.shields.io/badge/Canvas-Weather%20FX-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)

---

## ✨ Features

- **Animated CSS gradient background** — smooth, always-moving mesh gradient unique to each city
- **Live weather effects** — rain, snow, thunderstorm with lightning, sunny dust, fog
- **Live city clock** — real-time clock based on each city's timezone
- **7-city tour** — Ho Chi Minh City, Tokyo, Dubai, London, Sydney, New York, Reykjavik
- **One file** — everything lives in `index.html`, zero build step, zero dependencies

## 🌍 Cities & Weather

| City | Condition | Effect |
|------|-----------|--------|
| Ho Chi Minh City | Partly cloudy | Animated gradient |
| Tokyo | Light rain | 200 rain particles |
| Dubai | Clear & sunny | Floating dust motes |
| London | Overcast & foggy | Rain + fog layer |
| Sydney | Sunny & clear | Floating dust motes |
| New York | Thunderstorm | 300 rain particles + lightning |
| Reykjavik | Heavy snow | 200 snowflakes with sparkle |

## 🚀 Getting Started

No installation needed. Just open the file:

```bash
# Clone the repo
git clone https://github.com/your-username/nimbus-weather.git

# Open in browser
open index.html
```

Or drag `index.html` directly into any browser.

## 🛠 Built With

- **HTML5 Canvas** — weather particle effects & lightning
- **CSS animations** — gradient motion using `background-position` keyframes
- **Vanilla JavaScript** — city data, clock, particle system

## 📁 Structure

```
nimbus-weather/
└── index.html   # Everything — styles, markup, logic
└── README.md
```

## 🎨 How the Gradient Works

Inspired by [Animated Gradient Background Generator](https://animated-gradient-background-generator.netlify.app/). The technique uses an oversized background (`240% 240%`) and animates `background-position` to create smooth, endless motion:

```css
body {
  background: linear-gradient(300deg, #c1, #c2, #c3, #c4);
  background-size: 240% 240%;
  animation: gradMove 10s ease infinite;
}

@keyframes gradMove {
  0%   { background-position: 0% 50% }
  50%  { background-position: 100% 50% }
  100% { background-position: 0% 50% }
}
```

Each city has its own color palette that transitions smoothly on switch.

## 📄 License

MIT — free to use, modify, and distribute.

---

> Built as an open source portfolio project. Inspired by [Minh Pham's Dribbble shot](https://dribbble.com/shots/22409224).
