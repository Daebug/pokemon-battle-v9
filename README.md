# GalactiMon Battle

A space-themed Pokemon battle application built with React and Vite. Battle Pokemon, build teams, track favorites, and view your battle history with a cosmic-themed UI.

## Features

### Core Functionality
- **Pokedex Browser**: Browse and search through Pokemon with pagination
- **Pokemon Details**: View detailed stats, types, abilities, and sprites for each Pokemon
- **Favorites System**: Save your favorite Pokemon for quick access
- **Team Builder**: Create custom teams of up to 6 Pokemon
- **Battle System**:
  - Single Pokemon battles with difficulty settings (Easy, Medium, Hard)
  - Team vs Team battles (3v3 format)
  - Realistic damage calculation based on Pokemon stats and type effectiveness
  - Battle history tracking
- **Search & Filter**: Search Pokemon by name/ID and filter by type
- **Battle History**: Review past battles with detailed statistics

### Technical Features
- Space-themed UI with cosmic gradients and animations
- Responsive design with Tailwind CSS
- React Context API for global state management
- JSON Server for local data persistence
- Type effectiveness chart with 18 Pokemon types
- Framer Motion animations
- Toast notifications for user feedback

## Tech Stack

- **Frontend**: React 19.1.0
- **Build Tool**: Vite 6.3.1
- **Styling**: Tailwind CSS 4.1.4
- **Routing**: React Router DOM 7.5.1
- **HTTP Client**: Axios 1.8.4
- **Animations**: Framer Motion 12.7.4
- **Icons**: Lucide React, React Icons
- **Backend (Mock)**: JSON Server 1.0.0-beta.3
- **API**: PokeAPI (https://pokeapi.co/)

## Project Structure

```
pokemon-battle-v9/
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── BattleCard.jsx
│   │   ├── ConfirmDialog.jsx
│   │   ├── CustomOpponentTeam.jsx
│   │   ├── DashboardStats.jsx
│   │   ├── DifficultySelector.jsx
│   │   ├── ErrorBoundary.jsx
│   │   ├── HomePageCard.jsx
│   │   ├── LoadingSpinner.jsx
│   │   ├── Navbar.jsx
│   │   ├── Pagination.jsx
│   │   ├── PokemonCard.jsx
│   │   ├── PokemonGrid.jsx
│   │   ├── ScrollToTop.jsx
│   │   ├── SearchFilter.jsx
│   │   ├── StatBar.jsx
│   │   ├── Toast.jsx
│   │   ├── ToastManager.jsx
│   │   └── TypeBadge.jsx
│   ├── pages/             # Page components
│   │   ├── HomePage.jsx
│   │   ├── PokedexPage.jsx
│   │   ├── PokemonDetailPage.jsx
│   │   ├── FavoritesPage.jsx
│   │   ├── TeamBuilderPage.jsx
│   │   ├── BattlePage.jsx
│   │   ├── TeamBattlePage.jsx
│   │   └── HistoryPage.jsx
│   ├── context/           # React Context providers
│   │   └── PokemonContext.jsx
│   ├── hooks/             # Custom React hooks
│   │   ├── useLocalStorage.js
│   │   └── usePokemonSearch.js
│   ├── utils/             # Utility functions
│   │   ├── apiUtils.js
│   │   ├── battleUtils.js
│   │   ├── pokemonUtils.js
│   │   └── storageUtils.js
│   ├── App.jsx            # Root component
│   ├── main.jsx           # Entry point
│   └── index.css          # Global styles
├── db.json                # JSON Server database
├── index.html
├── package.json
└── vite.config.js
```

## Installation

1. Clone the repository
2. Install dependencies:
```bash
npm install
```

## Running the Application

### Development Mode
Run both the JSON Server and Vite dev server concurrently:
```bash
npm start
```

Or run them separately:
```bash
# Terminal 1: Start JSON Server
npm run server

# Terminal 2: Start Vite dev server
npm run dev
```

### Production Build
```bash
npm run build
npm run preview
```

## API Endpoints

### JSON Server (Local)
- `GET/POST http://localhost:3001/favorites` - Manage favorite Pokemon
- `GET/POST/PUT/DELETE http://localhost:3001/teams` - Manage teams
- `GET/POST/DELETE http://localhost:3001/battle_history` - Battle history

### PokeAPI (External)
- `GET https://pokeapi.co/api/v2/pokemon` - List Pokemon
- `GET https://pokeapi.co/api/v2/pokemon/:id` - Get Pokemon details
- `GET https://pokeapi.co/api/v2/pokemon-species/:id` - Get Pokemon species info

## Battle System

### Damage Calculation
The battle system implements a simplified Pokemon damage formula:
- Base damage: `((2 * Level / 5 + 2) * Power * (Attack / Defense) / 50) + 2`
- Type effectiveness multipliers (0x, 0.25x, 0.5x, 1x, 2x, 4x)
- Critical hits: 10% chance, 1.5x damage multiplier
- Random factor: 85-100% variance

### Type Effectiveness
Full type chart implementation with 18 types:
- Normal, Fire, Water, Electric, Grass, Ice
- Fighting, Poison, Ground, Flying, Psychic, Bug
- Rock, Ghost, Dragon, Dark, Steel, Fairy

### Battle Modes
- **Single Battle**: 1v1 with AI difficulty settings
- **Team Battle**: 3v3 team battles with custom opponent teams

## Data Persistence

The application uses JSON Server to persist:
- Favorite Pokemon with full sprite data and stats
- Custom teams with Pokemon rosters
- Battle history with results and statistics

## Routes

- `/` - Home page with dashboard stats
- `/pokedex` - Browse all Pokemon
- `/pokemon/:id` - Pokemon detail page
- `/favorites` - View saved favorites
- `/teams` - Team builder and management
- `/battle` - Single Pokemon battle
- `/team-battle` - Team vs Team battle
- `/history` - Battle history

## Browser Support

Modern browsers with ES6+ support (Chrome, Firefox, Safari, Edge)

## License

This project is for educational purposes. Pokemon and PokeAPI are properties of their respective owners.