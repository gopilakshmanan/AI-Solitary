# 🃏 Classic Windows Solitaire (Klondike)

A lightweight, responsive, and completely self-contained **Klondike Solitaire** game built entirely with vanilla HTML5, CSS3, and JavaScript (ES6). Experience the nostalgic Windows desktop game right inside your modern web browser without any installation, external assets, or dependencies.

---

## 🚀 Quick Start / How to Run

[click here](https://gopilakshmanan.github.io/AI-Solitary/)
Since the game is entirely contained within a single file, deploying it is trivial:

1. **Save the Code:** Copy the game's HTML code and save it locally as `solitaire.html`.
2. **Launch:** Double-click `solitaire.html` to open it instantly in any web browser (Chrome, Firefox, Safari, Edge, or Brave).
3. **Play Anywhere:** No internet connection required! You can host it on GitHub Pages, Vercel, Netlify, or simply keep it on your local machine or a USB drive.

---

## ✨ Game Features

- **Zero Dependencies:** No external fonts, icons, frameworks (like React or Vue), or heavy image files. Everything is procedurally rendered using CSS patterns and native Unicode characters (`♥`, `♦`, `♣`, `♠`).
- **Fully Responsive Layout:** Designed using modern CSS custom properties (`--card-width`, `--card-height`, etc.) and Viewport Width (`vw`) units. The game layout dynamically adapts between wide desktop monitors and cramped mobile smartphone screens.
- **Click-to-Move Controls:** Avoids frustrating touch/drag bugs common in simple mobile web setups. Click a card once to select it (highlights in yellow), and click the destination pile to execute a move smoothly.
- **Robust Rule Enforcement:** Complete implementation of classic Klondike rules including:
  - Sequential, same-suit sorting on Foundations (Ace ➔ 2 ➔ 3 ... ➔ King).
  - Alternating-color, descending order cascading on the Tableau.
  - Auto-flipping of newly exposed underlying cards.
  - Empty tableau column restrictions (Kings only).
  - Cycle-back mechanism for the Stock/Waste pile loop.

---

## 🎮 Game Rules & Architecture

### Objective
Move all 52 cards onto the four **Foundation** slots in the top-right corner. Each foundation pile must begin with an **Ace** and build sequentially up to a **King** of the exact same suit.

### The Game Board Layout
1. **Stock Pile (Top-Left):** Contains remaining face-down cards. Click it to draw a card.
2. **Waste Pile (Next to Stock):** Holds drawn cards. The top card is active and playable.
3. **Foundations (Top-Right):** Four empty target areas for organizing suits from Ace to King.
4. **Tableau Columns (Bottom):** Seven columns of escalating sizes (1 to 7 cards deep). This is where the core layout and building happens.

### Core Movement Mechanics
- **Tableau Stacking:** A card can only be stacked on another card if it is **one rank lower** and of the **opposite color** (e.g., a Red 7 can only be dropped onto a Black 8).
- **Stack Transfers:** Selecting a card that has other cards on top of it automatically selects the entire trailing face-up stack, moving them as a single rigid unit.
- **Empty Spaces:** If a Tableau column becomes completely empty, only a **King** (value of 13) or a stack led by a King can be transferred there.

---

## 🛠️ Codebase Structure Overview

The underlying logic uses a robust state-driven architecture:

- **Data Structures:** Cards are treated as simple JavaScript objects:
```javascript
  { 
    suit: 'H',      // 'H' (Hearts), 'D' (Diamonds), 'C' (Clubs), 'S' (Spades)
    char: '♥',      // Display Unicode representation
    color: 'red',   // Color styling hook ('red' or 'black')
    value: 1,       // Numeric rank (1 = Ace, 11 = Jack, 12 = Queen, 13 = King)
    faceUp: false   // Visibility flag
  }
