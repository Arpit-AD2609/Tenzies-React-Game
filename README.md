# Tenzies – React Dice Game

An interactive dice game built using React and Vite as part of the Scrimba Fullstack Developer Path.

The objective is to roll ten dice until all of them display the same number. Players can hold individual dice to preserve their values between rolls.

## Features

- Random dice generation
- Hold and release individual dice
- Selective rerolling of unheld dice
- Automatic win detection
- Confetti animation upon winning
- New game functionality
- Keyboard accessibility and screen reader support
- Automatic focus management after winning

## Tech Stack

- React.js
- JavaScript (ES6+)
- HTML5
- CSS3
- Vite
- Nano ID
- React Confetti

## React Concepts Implemented

- useState – Managing dice and their held states.
- useEffect – Managing side effects after winning.
- useRef – Programmatically controlling button focus.
- Component-based architecture
- Props and event handling
- Conditional rendering
- Derived state
- Immutable state updates
- Lazy state initialization
- Dynamic list rendering with unique keys

## How to Play

1. Roll the ten dice.
2. Click on dice with matching values to hold them.
3. Roll the remaining dice.
4. Continue until all ten dice have the same value and are held.
5. Click New Game to play again.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Arpit-AD2609/Tenzies-React-Game.git
cd Tenzies-React-Game
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

## Learning Outcomes

This project helped me strengthen my understanding of React
hooks, component communication, state management, accessibility,
and interactive application development.

## Acknowledgements

Built as part of the React fundamentals module of the
Scrimba Fullstack Developer Path.

## Author

**Arpit Devashetti**

- [GitHub](https://github.com/Arpit-AD2609)
- [LinkedIn](https://www.linkedin.com/in/arpit-devashetti-a22597339/)
