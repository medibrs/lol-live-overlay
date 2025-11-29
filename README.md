# LoL Live Overlay

A real-time League of Legends live game overlay built with Next.js and TypeScript. This application displays live game statistics, player information, and team data in a clean, modern interface perfect for streaming or personal use.

## Features

- **Real-time Game Data**: Live updates of player stats, gold, kills, deaths, and assists
- **Team Scoreboard**: Visual comparison of blue vs red team performance
- **Player Details**: Individual player stats including champion, level, KDA, CS, gold, and items
- **Gold Distribution**: Visual gold bar showing team gold advantage
- **Responsive Design**: Clean, dark theme optimized for overlay use
- **Auto-refresh**: Polls backend server every second for live updates
- **Error Handling**: Graceful handling of connection issues and game state changes

## Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui components
- **Icons**: Lucide React
- **Data Source**: Connects to local backend server on port 4000

## Prerequisites

- Node.js (v18 or higher)
- A local backend server running on `http://127.0.0.1:4000` that provides live game data via the `/live` endpoint
- League of Legends client running (for backend data source)
- you can check my lol-local-proxy repo here: https://github.com/medibrs/lol-local-proxy

## Getting Started

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Start the development server**:
   ```bash
   npm run dev
   ```

3. **Open your browser**:
   Navigate to [http://localhost:3000](http://localhost:3000)

4. **Ensure backend is running**:
   Make sure your League of Legends data backend server is running on port 4000 and providing data at the `/live` endpoint.

## Project Structure

```
├── app/
│   └── page.tsx          # Main overlay component
├── components/
│   └── ui/               # Reusable UI components
├── lib/                  # Utility functions
├── public/               # Static assets
└── README.md
```

## Data Format

The application expects live game data in the following format:

```typescript
interface LivePayload {
  gameTimeSeconds: number;
  gameTimeMinutes: number;
  teams: {
    ORDER: TeamStats;
    CHAOS: TeamStats;
  };
  players: Player[];
}

interface Player {
  summonerName: string;
  champion: string;
  team: "ORDER" | "CHAOS";
  level: number;
  kills: number;
  deaths: number;
  assists: number;
  kdaRatio: number;
  cs: number;
  gold: number;
  itemGold?: number;
  items: ItemInfo[];
  spell1: string;
  spell2: string;
  spell1Key?: string;
  spell2Key?: string;
}
```

## Usage

1. **For Streaming**: Use as a browser source in OBS/XSplit
2. **For Personal Use**: Keep open on a second monitor while playing
3. **Customization**: The component-based structure makes it easy to modify styling and layout

## Development

- **Available Scripts**:
  - `npm run dev` - Start development server
  - `npm run build` - Build for production
  - `npm run start` - Start production server
  - `npm run lint` - Run ESLint

- **Component Architecture**: The overlay is built with reusable React components for maintainability and easy customization

## API Integration

The frontend polls `http://127.0.0.1:4000/live` every second. The endpoint should return:

- Live game data when a game is active
- Error message when no game is detected
- HTTP errors when the backend is unavailable

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is private and for personal use only.

## Troubleshooting

- **"Cannot connect to backend server"**: Ensure your backend server is running on port 4000
- **"Waiting for Game"**: Start a League of Legends game or check if your backend is properly detecting the game state
- **Missing images**: Check your internet connection for champion/item images from Data Dragon

---

Built with ❤️ for the League of Legends community
