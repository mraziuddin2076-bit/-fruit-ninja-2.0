# Fruit Ninja - Browser Game

A fun, free browser-based game inspired by Fruit Ninja! Slice fruits as they fly across the screen to earn points.

## 🎮 How to Play

- **Mouse**: Click and drag to slice fruits
- **Touch**: Swipe across the screen on mobile devices
- **Score**: Get 10 points for regular fruits, 15 for premium fruits
- **Lives**: You start with 3 lives - lose them all by missing fruits
- **Game Over**: When you run out of lives, click "Play Again" to restart

## 🚀 Getting Started

### Play Online
Simply download `fruit-ninja.html` and open it in your web browser. No installation needed!

### Upload to GitHub Pages
1. Create a new GitHub repository
2. Upload `fruit-ninja.html` to your repository
3. Go to Settings → Pages → Set main branch as source
4. Your game will be playable at: `https://yourusername.github.io/repo-name/fruit-ninja.html`

## 🎯 Game Features

- **5 Fruit Types**: Apples, Bananas, Oranges, Watermelons, and Grapes
- **Smooth Physics**: Fruits spawn with realistic gravity and trajectories
- **Particle Effects**: Colorful particle bursts when you slice fruits
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Score Tracking**: Real-time score and lives display
- **Smooth Animations**: 60fps gameplay with canvas rendering

## 📝 File Structure

```
fruit-ninja.html     # Complete game in one file (HTML + CSS + JavaScript)
README.md           # This file
```

## 🛠️ Technical Details

- **Built with**: Pure HTML5, CSS3, and JavaScript (no dependencies)
- **Rendering**: Canvas 2D API
- **Physics**: Simple gravity simulation
- **Input**: Mouse and touch events
- **Size**: Single ~12KB HTML file

## 🎨 Customization

You can easily modify the game by editing `fruit-ninja.html`:

- **Colors**: Change `fruitTypes` array colors (hex values like `#FF4444`)
- **Points**: Modify the `points` value in `fruitTypes`
- **Difficulty**: Adjust `spawnFruit()` probability or gravity value
- **Lives**: Change initial `lives` value
- **Spawn Rate**: Modify `Math.random() < 0.02` in `spawnFruit()` function

## 📱 Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Touch support included

## 📜 License

Free to use and modify! Share it with friends!

## 🎉 Enjoy!

Have fun slicing fruits! Feel free to fork, modify, and share your own versions.

---

**Made with ❤️ - No dependencies, no servers, just pure fun!**
