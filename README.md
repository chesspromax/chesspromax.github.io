# ♟️ Chess Pro Max

**A multiplayer chess platform with online matches, player progression, experience rewards, leaderboards, and more.**

Chess Pro Max is a browser-based chess game where players can compete against friends, earn experience by capturing pieces, track their statistics, challenge other players, and climb the leaderboards.

[PLAY NOW!](https://chesspromax.github.io/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Cloudflare D1](https://img.shields.io/badge/Cloudflare_D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)

<div style="font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica Neue, Arial, sans-serif; border: 1px solid rgb(224, 224, 224); border-radius: 12px; padding: 20px; max-width: 500px; background: rgb(255, 255, 255); box-shadow: rgba(0, 0, 0, 0.05) 0px 2px 8px;"><div style="display: flex; align-items: center; gap: 12px; margin-bottom: 12px;"><img alt="Chess Pro Max" style="width: 64px; height: 64px; border-radius: 8px; object-fit: cover; flex-shrink: 0;" src="https://ph-files.imgix.net/60b26b29-a444-4a13-9fe2-2d8a2bbc481e.svg?auto=compress,format&amp;codec=mozjpeg&amp;cs=strip&amp;fit=crop&amp;h=80&amp;w=80"><div style="flex: 1 1 0%; min-width: 0px;"><h3 style="margin: 0px; font-size: 18px; font-weight: 600; color: rgb(26, 26, 26); line-height: 1.3; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;">Chess Pro Max</h3><p style="margin: 4px 0px 0px; font-size: 14px; color: rgb(102, 102, 102); line-height: 1.4; overflow: hidden; text-overflow: ellipsis; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical;">Free online chess with friends and game review</p></div></div><a href="https://www.producthunt.com/products/chess-pro-max?embed=true&amp;utm_source=embed&amp;utm_medium=post_embed" target="_blank" rel="noopener" style="display: inline-flex; align-items: center; gap: 4px; margin-top: 12px; padding: 8px 16px; background: rgb(255, 97, 84); color: rgb(255, 255, 255); text-decoration: none; border-radius: 9999px; font-size: 16px; font-weight: 600; line-height: 1.5;">Check it out on Product Hunt →</a></div>

## ✨ Features

### ♟️ Chess Gameplay

- **Legal Chess Moves** — Supports standard chess movement and legal-move validation.
- **Special Moves** — Includes castling, en passant, and pawn promotion.
- **Checkmate & Stalemate** — Games can end through checkmate, stalemate, and other recognized draw conditions.
- **Multiple Time Controls** — Play without a clock or choose a 3, 5, 10, or 15-minute game.
- **Resignation** — Resign from a match when you want to concede.
- **Draw Offers** — Offer a draw to your opponent, or accept or decline their offer.
- **Opponent Disconnects** — Detect when an opponent goes away and provide an option to claim a win when available.
- **Capture Tracking** — Keep track of captured pieces throughout a match.
- **Animated Board** — Smooth piece movement, capture effects, check indicators, and visual feedback.
- **Sound Effects** — Audio feedback for moves, captures, checks, victories, and other game events.

### ⚡ Experience System

Chess Pro Max features an XP system that rewards players for capturing pieces and winning games.

Experience is added to a player's account and contributes to their position on the experience leaderboard.

#### Experience Rewards

| Captured Piece | XP Earned |
|---|---:|
| ♟️ Pawn | +1 XP |
| ♞ Knight | +3 XP |
| ♝ Bishop | +3 XP |
| ♜ Rook | +5 XP |
| ♛ Queen | +8 XP |
| 🏆 Winning a game | +50 XP |

**How it works:**

- Capture an opponent's piece to earn XP based on the captured piece's type.
- Capturing a queen rewards more XP than capturing a pawn.
- Win a match to receive an additional 50 XP.
- Your XP is saved to your account.
- Your total XP appears in your profile and the leaderboard.
- The game displays notifications when your statistics or experience increase.

The capture rewards and victory bonus are defined by the backend, so the frontend cannot simply award itself additional XP.

### 🏆 Leaderboards & Rankings

Compete with other players and see where you stand.

- **Wins Leaderboard** — Ranks players primarily by their number of victories.
- **Experience Leaderboard** — Ranks players by accumulated XP.
- **Player Rankings** — View your position relative to other players.
- **Player Statistics** — Compare wins and experience with other accounts.
- **Top Players** — Highlight leading players in the game interface.

### 👤 Accounts & Profiles

Each player has an account that stores their progress and match history.

- Create an account using a username and password.
- Log in to access your saved statistics.
- View your player profile.
- Check your total wins, losses, and draws.
- Track accumulated experience.
- View your leaderboard rank.
- Check your win rate.
- Review your recent games.
- Search for other players by username.
- See whether players are online.

Player statistics are stored in the backend database, allowing progress to persist between visits.

### 🌐 Online Multiplayer

Play against other people instead of only playing locally.

- Create a new multiplayer game.
- Choose the match's time control.
- Share a five-digit game code.
- Join another player's waiting game using their code.
- Invite online players directly by username.
- Accept or decline invitations.
- Watch existing games as a spectator.
- Synchronize moves and match state through the backend.
- See online and away indicators for players.

The player who creates a waiting game starts as White. The first eligible player to join becomes Black, while additional visitors can watch the match.

### 💬 In-Game Chat

Communicate while playing.

- Send messages during a match.
- See messages from other players.
- Distinguish player messages from spectator messages.
- Keep chat messages associated with their game.
- Apply backend message-length limits and basic rate limiting.

### 🎨 Interface & Customization

- Responsive browser interface.
- Dark and light themes.
- Saved theme preference.
- Sound controls.
- Interactive chessboard with move highlights.
- Piece animations and capture effects.
- Victory and defeat animations.
- Visual notifications for important events.
- Browser-based access without a separate application installation.

## 🎮 How to Play

1. Create an account or log in.
2. Open the Play section.
3. Select your preferred time control.
4. Create a game or join another player's game using its code.
5. Invite a friend if you want to play against a specific person.
6. Make legal moves and capture your opponent's pieces.
7. Earn XP from captures and receive the victory bonus when you win.
8. Check your profile to review your progress.
9. Visit the leaderboard to compare your wins and experience with other players.

You can also resign, offer a draw, chat during the match, or watch games as a spectator where supported.

## 🤝 Contributing

Ideas, bug reports, and improvements are welcome.

1. Fork the repository.
2. Create a branch for your changes.
3. Make and test your changes.
4. Submit a pull request describing what you changed.

## 📄 License

This repository uses the PolyForm Noncommercial License 1.0.0. For more information, check the LICENSE file.
