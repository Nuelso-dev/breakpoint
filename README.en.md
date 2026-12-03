# 🎾 BreakPoint

🌐 [Clic para leer en español](README.md)

Mobile app that lets tennis players log their matches, track their own results, strengths and areas for improvement, as well as those of their opponents, and get a game plan for upcoming matches.

🔗 **Try it online:** [breakpoint-tau.vercel.app](https://breakpoint-tau.vercel.app/) (web version; the demo username and password are prefilled).

📱 **On your phone:** runs with Expo Go (see [How to run it locally](#-how-to-run-it-locally)).

Personal project, developed on my own initiative.

---

## 🧩 The problem

Tennis players, especially amateurs, lack a simple tool to keep track of their matches:

1. **No results tracking:** they have no coaching staff, video or statistics. They leave the court without clear data on what they did well and what they need to improve.
2. **No information on opponents:** it is hard to identify an opponent's strengths and weaknesses, so they go into every match without a plan.
3. **Poor signal on the courts:** tools that rely on the internet fail exactly where they are needed.

## 🎯 The goal

To develop a mobile app that allows tennis players to quickly log, during breaks, their performance in each match; track their own results, strengths and areas for improvement, as well as those of their opponents; and get a strategic plan for upcoming matches, even without an internet connection.

## 💡 The solution

**BreakPoint** is a mobile app (Android, iOS and web) that turns match breaks into data:

- **Quick logging on the court:** score by sets, first-serve percentage, points won on serve, winners, unforced errors, the opponent's recurring pattern and weaker side, plus tournament, surface, date and notes.
- **Personal analysis:** performance by surface, sets and tiebreaks won, comebacks, winners-to-unforced-errors balance, and opponents' most frequent patterns.
- **Opponent profile and plan:** head-to-head history, sets and tiebreaks against each opponent, and a **plan for the next match** with their weaker side and the pattern they tend to repeat.
- **Works offline:** everything is saved on the phone and syncs when the signal returns.
- **Responsive:** light and dark mode, two-column layout on tablets or with the phone in landscape, and accessibility labels.

## 🛠️ Technologies

| Layer | Technologies |
|---|---|
| App | React Native 0.88, Expo SDK 58, JavaScript, NativeWind (Tailwind CSS), React Navigation 7 (stack, tabs and drawer) |
| On-device state and data | Context API + `useReducer`, SQLite (`expo-sqlite`), SecureStore, AsyncStorage, NetInfo |
| API | DummyJSON (mock REST API) with `fetch` |
| Cloud database | Supabase (PostgreSQL): relational model and sample data, ready to connect |
| Deployment | Vercel (web version), GitHub |

## 🏗️ Architecture

![BreakPoint architecture](docs/arquitectura.png)

- The **app** (React Native with Expo) is local-first: it reads from and writes to **SQLite**, so the match list, analysis and opponent profiles work without internet.
- When there is a signal, it syncs with the **mock REST API** (DummyJSON) using `fetch`. Login uses the same API, and the token is stored in **SecureStore**.
- The **web version** is deployed on **Vercel**, which redeploys it automatically with every change to the `main` branch on GitHub.
- **Supabase** has the relational model ready in PostgreSQL, with sample data. The app does not connect to it yet: it is the next integration.

## 🗃️ Relational model

![BreakPoint relational model](docs/modelo-relacional.png)

The Supabase database has **8 tables**:

- **Matches:** `partidos` and `partido_sets` (the score broken down set by set, with tiebreaks).
- **Each player's data:** `perfiles` (linked to Supabase Auth), `rivales` and `torneos`.
- **Catalogs:** `superficies`, `patrones_juego` and `lados_debiles`.

The `perfil_rival` view builds each opponent's profile: wins, losses, average errors, their most frequent weaker side and pattern, and the sets and tiebreaks played. Every table has **RLS policies**: each player can only see and modify their own data. Migrations are in `supabase/migrations` and sample data in `supabase/seed.sql`.

## 📴 Offline mode

- **Local-first:** when a screen opens, it shows the SQLite data; if there is a connection, it fetches the server data and updates the local copy.
- **Pending changes:** creating, editing or deleting without internet marks the operation as **Pending**. When the connection returns, it syncs automatically and changes to **Synced** (or **Failed**, with a retry option).
- **Conflicts:** the server wins, unless the match has unsynced local changes. This way, nothing the player logged on the court is ever lost.

## 👤 My role in the project

**Emmanuel Sánchez Ossa** · Developer. Individual project, on my own initiative.

- **Idea:** I identified that tennis players had no simple way to keep track of their matches and their opponents.
- **App:** design and development of the screens, navigation, analysis and opponent plan.
- **Offline data:** local SQLite database, synchronization and conflict-resolution strategy.
- **Cloud database:** relational model in Supabase with migrations, opponent profile view, RLS policies and sample data.

[LinkedIn](https://www.linkedin.com/in/emmanuel-sanchez-ossa) · [GitHub](https://github.com/Nuelso-dev)

## 📁 Repository structure

```
breakpoint/
├── App.js                 # Global providers and theme
├── index.js               # Entry point
├── app.json               # Expo configuration
├── vercel.json            # Web version deployment on Vercel
├── src/
│   ├── components/        # Reusable components (cards, buttons, set-by-set scoreboard…)
│   ├── constants/         # Configuration, tennis catalogs and theme
│   ├── context/           # Session, connectivity and matches
│   ├── database/          # SQLite connection and all local SQL
│   ├── hooks/             # Light/dark theme
│   ├── navigation/        # Stack, tabs and drawer
│   ├── screens/           # Matches, Analysis, Opponents, login and settings
│   ├── services/          # HTTP client, API, session and synchronization
│   └── utils/             # Sets, validations, formatting and errors
├── supabase/
│   ├── migrations/        # Relational model for Supabase
│   ├── seed.sql           # Sample data
│   └── README.md          # Model details
└── docs/                  # README diagrams
```

## 💻 How to run it locally

**Requirements:** Node.js 20 or later and the **Expo Go** app on your phone (Android or iOS).

**1. Clone and install**

```bash
git clone https://github.com/Nuelso-dev/breakpoint.git
cd breakpoint
npm install
```

If your Expo version does not match the one in `package.json`, align the dependencies with `npx expo install --fix`.

**2. Start the project**

```bash
npx expo start -c
```

- **On your phone:** scan the QR code with Expo Go. The phone and the computer must be on the same Wi-Fi network.
- **In the browser:** press `w` in the terminal (or run `npm run web`).

The `-c` flag clears the cache; it is required the first time because of the NativeWind configuration.

**3. Log in**

| Field | Value |
|---|---|
| Username | `emilys` |
| Password | `emilyspass` |

They are prefilled on the login screen (they are DummyJSON's demo credentials).

**To test offline mode:** turn on airplane mode, log or edit a match, and you will see the **Pending** status. When you turn it off, it syncs automatically.

## 🚀 Deployment

**Web version (Vercel):** deployed at [breakpoint-tau.vercel.app](https://breakpoint-tau.vercel.app/). The `vercel.json` file tells Vercel how to build it (`npx expo export -p web`), which folder to publish (`dist`) and the security headers SQLite needs to run in the browser. Every change that reaches the `main` branch is deployed automatically.

**Mobile app:** runs with Expo Go (see [How to run it locally](#-how-to-run-it-locally)).

**Supabase database:** apply the migrations in `supabase/migrations` (for example, with `supabase db push`) and then run `supabase/seed.sql` in the SQL Editor. Details are in [supabase/README.md](supabase/README.md) (in Spanish).
