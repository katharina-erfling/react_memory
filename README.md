# 🃏 Memory – React

Ein browserbasiertes Memory-Spiel in React – die Neuimplementierung des [vanilla JS Memory](https://github.com/katharina-erfling/js_memory) mit React-Komponentenstruktur und State-Management.

🚧 Work in Progress  
Das Projekt wird schrittweise aufgebaut und committet.

---

## ✨ Geplante Besonderheiten

> ⚛️ **React-Komponentenstruktur** – Spielfeld, Karte und Spiellogik als separate Komponenten

> 🎴 **3D-Kartenanimation** – `transform-style: preserve-3d` und `rotateY` wie im Original, gesteuert per React-State

> 🎲 **Fisher-Yates Shuffle** – gleichmäßige Zufallsverteilung der Kartenpaare

> 🏆 **Bestenliste** – Top 5 Ergebnisse per `localStorage` gespeichert

---

## 📁 Projektstruktur

```
/
├── src/
│   ├── App.jsx
│   ├── App.css
│   └── components/
├── index.html
└── package.json
```

---

## 🛠️ Technologien

- **React** – `useState`, `useEffect`, funktionale Komponenten, Props
- **CSS3** – `transform-style: preserve-3d`, `backface-visibility`, `rotateY`, `repeating-linear-gradient`
- **Vite** – Build-Tool

---

## 📚 Kontext

Teil der **Softwareentwicklerin Frontend Javascript Zertifizierung** bei GFN (extern zertifiziert durch WPI), März – Juni 2026.
