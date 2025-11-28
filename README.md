# 🏎️ Crypto Derby - Live F1 Crypto Race

Crypto Derby is an interactive, real-time data visualization experiment that gamifies cryptocurrency market movements into a thrilling Formula 1 race.

Powered by the **Binance WebSocket API** for live trade data and **Google Gemini AI** for dynamic commentary, this project turns boring price charts into a high-stakes Grand Prix.

🎮 **[Live Demo](https://zekiunal.github.io/crypto-race/)** | 📦 **[GitHub Repository](https://github.com/zekiunal/crypto-race)**

---

## 🚀 Features

### Real-Time Data
Connects directly to Binance's public WebSocket stream to fetch live trade data for BTC, ETH, SOL, BNB, and DOGE.

### Dynamic Physics Engine
- **Speed**: A coin's speed is determined by its percentage change from the start of the session. Positive momentum boosts speed (Turbo), while negative momentum slows it down.
- **Laps**: Racers complete laps on an oval track, complete with overtaking mechanics.

### AI Commentary (Gemini API)
- 🎙️ **Live Caster**: Generates excited, play-by-play commentary in Turkish based on the current race positions.
- 🧠 **Strategist**: Analyzes the data to predict potential winners based on market momentum.

### Visuals
- Retro-style pixel art graphics rendered on an HTML5 Canvas
- Top-down F1 perspective with particle effects (turbo flames)
- Responsive and immersive UI built with Tailwind CSS

### Zero-Build Architecture
Runs entirely in the browser using a single `index.html` file with React and Babel standalone. No Node.js or build steps required!

---

## 🎮 How It Works

1. **The Grid**: When the app loads, it establishes a WebSocket connection to Binance for the selected trading pairs.

2. **The Race**:
   - Every racer starts at base speed
   - As prices tick, the system calculates the `% change` relative to the session start price
   - Price Up 📈 = Speed Up 🏎️💨
   - Price Down 📉 = Speed Down 🐢

3. **The AI**: The "Gemini Live Caster" panel allows you to trigger AI-generated commentary. It sends a snapshot of the current leaderboard to the Gemini API, which returns a persona-based response.

---

## 🛠️ Setup & Usage

Since this project uses a "Zero-Build" approach, running it is incredibly simple.

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, etc.)
- A Google Gemini API Key (for AI features) - Get one from [Google AI Studio](https://ai.google.dev/)

### Installation

1. **Clone the repository**:

```bash
git clone https://github.com/zekiunal/crypto-race.git
cd crypto-race
```

2. **Configure API Key**:
   - Open `index.html` in a text editor (VS Code, Notepad, etc.)
   - Find the line: `const apiKey = "";`
   - Paste your Gemini API key inside the quotes:

```javascript
const apiKey = "YOUR_GEMINI_API_KEY_HERE";
```

   > ⚠️ **Note**: Never commit your API key to a public repository! Consider using environment variables or user input if deploying publicly.

3. **Run**:
   - Simply double-click `index.html` to open it in your browser
   - Or serve it using a local server (e.g., Live Server extension in VS Code)

---

## 🧰 Technologies Used

| Technology | Purpose |
|------------|---------|
| **React 18** | UI state management and component structure |
| **HTML5 Canvas** | High-performance rendering of the race track and cars |
| **Tailwind CSS (CDN)** | Styling the UI overlays and panels |
| **Binance WebSocket API** | Real-time cryptocurrency trade data |
| **Google Gemini API** | Generating text-based AI commentary |
| **Babel Standalone** | Compiling JSX directly in the browser |

---

## 🏎️ Racer Configuration

You can easily add or remove coins by modifying the `RACER_CONFIG` array in `index.html`:

```javascript
const RACER_CONFIG = [
    { id: 'BTC', symbol: 'btcusdt', name: 'BITCOIN', color: '#f7931a', baseSpeed: 8 },
    { id: 'ETH', symbol: 'ethusdt', name: 'ETHEREUM', color: '#627eea', baseSpeed: 8 },
    { id: 'SOL', symbol: 'solusdt', name: 'SOLANA', color: '#00ffa3', baseSpeed: 8 },
    { id: 'BNB', symbol: 'bnbusdt', name: 'BINANCE', color: '#f3ba2f', baseSpeed: 8 },
    { id: 'DOGE', symbol: 'dogeusdt', name: 'DOGECOIN', color: '#c3a634', baseSpeed: 8 }
    // Add your favorite coins here...
];
```

---

## 🎯 Future Enhancements

- [ ] Add more cryptocurrency options
- [ ] Implement race history and statistics
- [ ] Add sound effects and background music
- [ ] Create shareable race results
- [ ] Add multiplayer betting/prediction features
- [ ] Dark/Light theme toggle
- [ ] Mobile-responsive controls

---

## 📸 Screenshots

*(Replace this section with actual screenshots of your game)*

![Race Track](screenshots/race-track.png)
![AI Commentary](screenshots/ai-commentary.png)
![Leaderboard](screenshots/leaderboard.png)

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).

---

## ⚠️ Disclaimer

**This is a visualization experiment and a game. It does not constitute financial advice.**

Cryptocurrency trading carries inherent risks. This project is purely for educational and entertainment purposes. Always do your own research before making any investment decisions.

---

## 👨‍💻 Author

Created with ❤️ by **Zeki Ünal**

- GitHub: [@zekiunal](https://github.com/zekiunal)

---

## 🙏 Acknowledgments

- [Binance API](https://binance-docs.github.io/apidocs/) for providing real-time market data
- [Google Gemini](https://ai.google.dev/) for AI-powered commentary
- The crypto community for inspiration

---

**Star ⭐ this repository if you find it interesting!**
