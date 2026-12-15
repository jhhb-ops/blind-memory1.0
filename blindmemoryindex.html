<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Blind Memory — Brain Teaser</title>
<style>
  :root {
    --bg: #0b0e17;
    --card: #151b2b;
    --tile: #1e263d;
    --neon-cyan: #00f5d4;
    --neon-pink: #ff2a85;
    --neon-amber: #ffbe0b;
    --neon-purple: #9b5de5;
    --text: #f0f4ff;
  }

  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
  }

  body {
    margin: 0;
    min-height: 100vh;
    background: radial-gradient(circle at top, #182038 0%, var(--bg) 72%);
    color: var(--text);
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    overflow-x: hidden;
    padding: 14px;
  }

  .game-wrapper {
    width: 100%;
    max-width: 440px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 14px;
    position: relative;
    z-index: 2;
  }

  .top-bar {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
  }

  .brand-title {
    font-size: 15px;
    font-weight: 800;
    letter-spacing: 0.6px;
    color: var(--neon-cyan);
    text-transform: uppercase;
  }

  .lang-switch {
    display: flex;
    background: rgba(21, 27, 43, 0.9);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 99px;
    padding: 3px;
    gap: 2px;
  }

  .lang-btn {
    border: none;
    background: transparent;
    color: rgba(240, 244, 255, 0.7);
    font-size: 12px;
    font-weight: 800;
    padding: 5px 10px;
    border-radius: 99px;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .lang-btn.active {
    background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
    color: #090c14;
  }

  .challenge-banner {
    width: 100%;
    background: linear-gradient(135deg, rgba(255, 190, 11, 0.16), rgba(155, 93, 229, 0.18));
    border: 1px solid rgba(255, 190, 11, 0.45);
    border-radius: 14px;
    padding: 10px 14px;
    font-size: 13px;
    font-weight: 600;
    color: #ffe699;
    text-align: center;
    display: none;
  }

  .challenge-banner.visible {
    display: block;
  }

  .intro-card {
    width: 100%;
    background: rgba(21, 27, 43, 0.92);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.09);
    border-radius: 22px;
    padding: 20px;
    box-shadow: 0 18px 42px rgba(0, 0, 0, 0.5);
    display: flex;
    flex-direction: column;
    gap: 14px;
  }

  .intro-card h1 {
    margin: 0;
    font-size: 24px;
    line-height: 1.2;
    text-align: center;
  }

  .intro-lead {
    margin: 0;
    font-size: 14px;
    line-height: 1.5;
    color: rgba(240, 244, 255, 0.85);
    text-align: center;
  }

  .rules-list {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .rules-list li {
    background: rgba(30, 38, 61, 0.75);
    border: 1px solid rgba(255, 255, 255, 0.05);
    border-radius: 14px;
    padding: 10px 12px;
    font-size: 13.5px;
    line-height: 1.4;
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .rule-badge {
    min-width: 26px;
    height: 26px;
    border-radius: 50%;
    background: rgba(0, 245, 212, 0.15);
    border: 1px solid var(--neon-cyan);
    color: var(--neon-cyan);
    font-weight: 800;
    font-size: 13px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* Ranking osób, które grały */
  .leaderboard-card {
    width: 100%;
    background: rgba(14, 19, 34, 0.88);
    border: 1px solid rgba(255, 190, 11, 0.28);
    border-radius: 16px;
    padding: 12px 14px;
    box-shadow: 0 10px 26px rgba(0, 0, 0, 0.35);
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .leaderboard-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .leaderboard-title {
    margin: 0;
    font-size: 12.5px;
    font-weight: 800;
    text-transform: uppercase;
    letter-spacing: 0.8px;
    color: var(--neon-amber);
  }

  .leaderboard-list {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .leaderboard-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 7px 11px;
    border-radius: 11px;
    background: rgba(30, 38, 61, 0.72);
    border: 1px solid rgba(255, 255, 255, 0.04);
    font-size: 13px;
  }

  .leaderboard-item.is-current-user {
    border-color: rgba(0, 245, 212, 0.55);
    background: rgba(0, 245, 212, 0.11);
  }

  .lb-left {
    display: flex;
    align-items: center;
    gap: 8px;
    min-width: 0;
  }

  .lb-rank {
    font-weight: 800;
    color: var(--neon-amber);
    min-width: 24px;
  }

  .lb-name {
    font-weight: 700;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .lb-score {
    font-weight: 800;
    color: var(--neon-cyan);
    margin-left: 10px;
    white-space: nowrap;
  }

  .nickname-box {
    display: flex;
    flex-direction: column;
    gap: 6px;
    margin-top: 2px;
  }

  .nickname-label {
    font-size: 12.5px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.7px;
    color: var(--neon-cyan);
    padding-left: 4px;
  }

  .nickname-input {
    width: 100%;
    padding: 13px 16px;
    border-radius: 14px;
    border: 1.5px solid rgba(0, 245, 212, 0.5);
    background: #0d1220;
    color: #ffffff;
    font-size: 16px;
    font-weight: 600;
    font-family: inherit;
    outline: none;
    user-select: text;
    -webkit-user-select: text;
    transition: border-color 0.2s, box-shadow 0.2s;
  }

  .nickname-input::placeholder {
    color: rgba(240, 244, 255, 0.45);
    font-weight: 500;
  }

  .nickname-input:focus {
    border-color: var(--neon-cyan);
    box-shadow: 0 0 0 3px rgba(0, 245, 212, 0.2);
  }

  .actions-row {
    display: flex;
    flex-direction: column;
    gap: 10px;
    width: 100%;
    margin-top: 4px;
  }

  .play-area {
    width: 100%;
    display: none;
    flex-direction: column;
    align-items: center;
    gap: 12px;
  }

  .play-area.active {
    display: flex;
  }

  .player-pill {
    align-self: flex-start;
    background: rgba(0, 245, 212, 0.12);
    border: 1px solid rgba(0, 245, 212, 0.35);
    color: var(--neon-cyan);
    padding: 4px 12px;
    border-radius: 99px;
    font-size: 12.5px;
    font-weight: 700;
  }

  header {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(21, 27, 43, 0.85);
    backdrop-filter: blur(8px);
    padding: 12px 16px;
    border-radius: 16px;
    border: 1px solid rgba(255, 255, 255, 0.08);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
  }

  .stat {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .stat-label {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.9px;
    opacity: 0.65;
  }

  .stat-value {
    font-size: 21px;
    font-weight: 800;
    color: var(--neon-cyan);
    transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
  }

  .stat-value.pop {
    transform: scale(1.28);
  }

  .level-meta {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
    font-size: 12.5px;
    color: rgba(240, 244, 255, 0.78);
    padding: 0 4px;
  }

  .pace-pill {
    padding: 3px 10px;
    border-radius: 99px;
    font-weight: 700;
    font-size: 11.5px;
    border: 1px solid transparent;
  }

  .pace-easy {
    background: rgba(0, 245, 212, 0.14);
    border-color: rgba(0, 245, 212, 0.45);
    color: var(--neon-cyan);
  }

  .pace-medium {
    background: rgba(255, 190, 11, 0.14);
    border-color: rgba(255, 190, 11, 0.45);
    color: var(--neon-amber);
  }

  .pace-hard {
    background: rgba(255, 42, 133, 0.16);
    border-color: rgba(255, 42, 133, 0.5);
    color: #ff85b8;
  }

  .status-banner {
    min-height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 16.5px;
    font-weight: 700;
    letter-spacing: 0.3px;
    text-align: center;
  }

  .timer-bar-bg {
    width: 100%;
    height: 6px;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 99px;
    overflow: hidden;
  }

  .timer-bar-fill {
    height: 100%;
    width: 100%;
    background: linear-gradient(90deg, var(--neon-cyan), var(--neon-purple));
    border-radius: 99px;
    transition: width 0.1s linear;
  }

  .board-stage {
    perspective: 900px;
    width: 100%;
    aspect-ratio: 1 / 1;
    max-width: 380px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .board {
    width: 100%;
    height: 100%;
    background: var(--card);
    border-radius: 24px;
    padding: 14px;
    display: grid;
    gap: 10px;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6), inset 0 0 0 1px rgba(255, 255, 255, 0.07);
    transition: transform 1.45s cubic-bezier(0.25, 0.85, 0.35, 1);
    transform-style: preserve-3d;
  }

  .tile {
    background: var(--tile);
    border-radius: 14px;
    cursor: pointer;
    position: relative;
    user-select: none;
    -webkit-user-select: none;
    transition: transform 0.18s cubic-bezier(0.34, 1.56, 0.64, 1), background 0.25s, box-shadow 0.25s;
    box-shadow: inset 0 2px 4px rgba(255, 255, 255, 0.05);
  }

  .tile:active {
    transform: scale(0.92);
  }

  .tile.lit {
    background: var(--neon-cyan);
    box-shadow: 0 0 22px var(--neon-cyan), 0 0 45px rgba(0, 245, 212, 0.45);
    transform: scale(1.04);
    animation: pulseGlow 0.9s infinite alternate;
  }

  .tile.correct {
    background: var(--neon-cyan);
    box-shadow: 0 0 20px var(--neon-cyan);
    transform: scale(1.03);
  }

  .tile.wrong {
    background: var(--neon-pink);
    box-shadow: 0 0 25px var(--neon-pink);
    animation: shake 0.4s ease;
  }

  .tile.missed {
    background: var(--neon-amber);
    box-shadow: 0 0 18px var(--neon-amber);
  }

  @keyframes pulseGlow {
    from { filter: brightness(1); }
    to { filter: brightness(1.25); }
  }

  @keyframes shake {
    0%, 100% { transform: translateX(0); }
    20% { transform: translateX(-8px) rotate(-3deg); }
    40% { transform: translateX(8px) rotate(3deg); }
    60% { transform: translateX(-6px); }
    80% { transform: translateX(6px); }
  }

  .btn {
    background: linear-gradient(135deg, var(--neon-cyan), var(--neon-purple));
    color: #090c14;
    border: none;
    padding: 14px 26px;
    font-size: 16px;
    font-weight: 800;
    border-radius: 99px;
    cursor: pointer;
    box-shadow: 0 8px 25px rgba(0, 245, 212, 0.3);
    transition: transform 0.2s, box-shadow 0.2s;
    letter-spacing: 0.4px;
    width: 100%;
  }

  .btn:hover {
    transform: translateY(-2px);
  }

  .btn:active {
    transform: scale(0.97);
  }

  .btn-secondary {
    background: rgba(30, 38, 61, 0.95);
    color: var(--text);
    border: 1px solid rgba(0, 245, 212, 0.45);
    box-shadow: none;
  }

  .btn-small {
    padding: 10px 18px;
    font-size: 14px;
    width: auto;
  }

  .rotate-badge {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 99px;
    background: rgba(155, 93, 229, 0.22);
    border: 1px solid var(--neon-purple);
    color: #e0c3fc;
    font-size: 13px;
    font-weight: 700;
  }

  .toast {
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%) translateY(80px);
    background: #1a2238;
    color: var(--neon-cyan);
    border: 1px solid var(--neon-cyan);
    padding: 10px 18px;
    border-radius: 99px;
    font-size: 13.5px;
    font-weight: 700;
    z-index: 30;
    opacity: 0;
    transition: all 0.3s ease;
    pointer-events: none;
    text-align: center;
    max-width: 90vw;
  }

  .toast.show {
    opacity: 1;
    transform: translateX(-50%) translateY(0);
  }

  canvas#particles {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 10;
  }
</style>
</head>
<body>

<canvas id="particles"></canvas>

<div class="game-wrapper">
  <div class="top-bar">
    <span class="brand-title" id="brandTitle">BLIND MEMORY</span>
    <div class="lang-switch" role="group" aria-label="Language selector">
      <button class="lang-btn active" data-lang="en">EN</button>
      <button class="lang-btn" data-lang="pl">PL</button>
      <button class="lang-btn" data-lang="uk">UA</button>
    </div>
  </div>

  <div class="challenge-banner" id="challengeBanner"></div>

  <section class="intro-card" id="introScreen">
    <h1 id="introTitle">Blind Memory</h1>
    <p class="intro-lead" id="introLead">
      Start with the easiest round, then alternate medium and hard 90° spins — with an easy breather every 5th level!
    </p>

    <ul class="rules-list">
      <li>
        <span class="rule-badge">1</span>
        <span id="rule1"><strong>Memorize the glow:</strong> Watch which tiles light up before the timer runs out.</span>
      </li>
      <li>
        <span class="rule-badge">2</span>
        <span id="rule2"><strong>Medium ↔ Hard rhythm:</strong> After level 1, medium and hard rounds alternate, and every 5th level brings an easy reset.</span>
      </li>
      <li>
        <span class="rule-badge">3</span>
        <span id="rule3"><strong>Tap &amp; compete:</strong> Hit the right tiles to climb the Top 5 and challenge your friends.</span>
      </li>
    </ul>

    <!-- Ranking na samym początku po zasadach -->
    <div class="leaderboard-card" id="introLeaderboardBox" aria-label="Players leaderboard">
      <div class="leaderboard-header">
        <h2 class="leaderboard-title" id="introLeaderboardTitle">TOP 5 PLAYERS</h2>
      </div>
      <ul class="leaderboard-list" id="introLeaderboardList"></ul>
    </div>

    <div class="nickname-box">
      <label class="nickname-label" for="nicknameInput" id="nicknameLabel">Your nickname</label>
      <input
        type="text"
        id="nicknameInput"
        class="nickname-input"
        maxlength="20"
        autocomplete="off"
        placeholder="Enter your nickname..."
      />
    </div>

    <div class="actions-row">
      <button class="btn" id="startFromIntroBtn">START GAME</button>
      <button class="btn btn-secondary" id="inviteIntroBtn">INVITE FRIENDS TO COMPETE</button>
    </div>
  </section>

  <section class="play-area" id="playScreen">
    <div class="player-pill" id="playerBadge">Player: Guest</div>

    <header>
      <div class="stat">
        <span class="stat-label" id="labelLevel">Level</span>
        <span class="stat-value" id="levelVal">LVL 1</span>
      </div>
      <div class="stat">
        <span class="stat-label" id="labelScore">Score</span>
        <span class="stat-value" id="scoreVal">0</span>
      </div>
      <div class="stat">
        <span class="stat-label" id="labelBest">Best</span>
        <span class="stat-value" id="bestVal" style="color: var(--neon-amber);">0</span>
      </div>
    </header>

    <div class="level-meta">
      <span id="targetsInfo">Tiles to find: 2/9</span>
      <span class="pace-pill pace-easy" id="paceBadge">Easy</span>
    </div>

    <div class="status-banner" id="statusText">Ready for a memory burst?</div>

    <div class="timer-bar-bg">
      <div class="timer-bar-fill" id="timerFill"></div>
    </div>

    <div class="board-stage">
      <div class="board" id="board"></div>
    </div>

    <div class="actions-row" id="gameControls" style="display: none;">
      <button class="btn" id="restartBtn">PLAY AGAIN</button>
      <button class="btn btn-secondary" id="inviteGameBtn">CHALLENGE A FRIEND</button>
    </div>

    <button class="btn btn-secondary btn-small" id="backToRulesBtn">RULES</button>

    <div class="leaderboard-card" id="playLeaderboardBox" aria-label="Players leaderboard">
      <div class="leaderboard-header">
        <h2 class="leaderboard-title" id="playLeaderboardTitle">TOP 5 PLAYERS</h2>
      </div>
      <ul class="leaderboard-list" id="playLeaderboardList"></ul>
    </div>
  </section>
</div>

<div class="toast" id="toast"></div>

<script>
  const translations = {
    en: {
      pageTitle: 'Blind Memory — Brain Teaser',
      brandTitle: 'BLIND MEMORY',
      introTitle: 'Blind Memory',
      introLead: 'Start with the easiest round, then alternate medium and hard 90° spins — with an easy breather every 5th level!',
      rule1: '<strong>Memorize the glow:</strong> Watch which tiles light up before the timer runs out.',
      rule2: '<strong>Medium ↔ Hard rhythm:</strong> After level 1, medium and hard rounds alternate, and every 5th level brings an easy reset.',
      rule3: '<strong>Tap &amp; compete:</strong> Hit the right tiles to climb the Top 5 and challenge your friends.',
      nicknameLabel: 'Your nickname',
      nicknamePlaceholder: 'Enter your nickname...',
      guestName: 'Guest',
      playerBadge: (nick) => `Player: ${nick}`,
      leaderboardTitle: 'TOP 5 PLAYERS',
      emptySlot: 'No score yet',
      ptsUnit: 'pts',
      startBtn: 'START GAME',
      inviteBtn: 'INVITE FRIENDS TO COMPETE',
      challengeFriendBtn: 'CHALLENGE A FRIEND',
      restartBtn: 'PLAY AGAIN',
      rulesBtn: 'RULES',
      labelLevel: 'Level',
      labelScore: 'Score',
      labelBest: 'Best',
      levelPrefix: (lvl) => `LVL ${lvl}`,
      targetsLabel: (count, total) => `Tiles to find: ${count}/${total}`,
      diffEasy: 'Easy',
      diffMedium: 'Medium',
      diffHard: 'Hard',
      readyText: 'Ready for a memory burst?',
      memorizeText: 'Memorize the glowing tiles!',
      recallText: 'Recreate the pattern!',
      rotateText: (angle) => `Rotation ${angle > 0 ? '+' : ''}${angle}°!`,
      afterRotateText: 'Where were the tiles? Tap!',
      levelUpText: (pts) => `✨ Nice! +${pts} pts`,
      gameOverText: (nick, lvl) => `💥 ${nick}, game over! Reached level ${lvl}`,
      challengeBanner: (target, from) => from
        ? `🏆 <strong>${from}</strong> scored <strong>${target}</strong> pts — can you beat it?`
        : `🏆 Friend challenge: beat <strong>${target}</strong> pts!`,
      shareTitle: 'Blind Memory Challenge',
      shareMessage: (nick, pts, url) => `${nick} scored ${pts} pts in Blind Memory! Can you beat ${nick}'s score? ${url}`,
      copiedToast: (nick, pts) => `Copied! ${nick} (${pts} pts) — send it to a friend.`
    },
    pl: {
      pageTitle: 'Ślepa Pamięć — Brain Teaser',
      brandTitle: 'ŚLEPA PAMIĘĆ',
      introTitle: 'Ślepa Pamięć',
      introLead: 'Zaczynasz od najłatwiejszego poziomu, potem średni i trudny na przemian (obrót tylko o 90°) — a co 5. poziom wpada łatwy oddech!',
      rule1: '<strong>Zapamiętaj rozbłysk:</strong> Zobacz, które pola świecą, zanim pasek czasu dobiegnie końca.',
      rule2: '<strong>Rytm średni ↔ trudny:</strong> Od poziomu 2 poziomy idą na przemian: średni i trudny, a co 5. poziom jest łatwy.',
      rule3: '<strong>Klikaj i rywalizuj:</strong> Zdobywaj punkty, wbijaj się do Top 5 i rzucaj wyzwania znajomym.',
      nicknameLabel: 'Twój nickname',
      nicknamePlaceholder: 'Wpisz swój nickname...',
      guestName: 'Gracz',
      playerBadge: (nick) => `Gracz: ${nick}`,
      leaderboardTitle: 'TOP 5 GRACZY',
      emptySlot: 'Brak wyniku',
      ptsUnit: 'pkt',
      startBtn: 'ZACZNIJ GRĘ',
      inviteBtn: 'ZAPROŚ ZNAJOMYCH DO RYWALIZACJI',
      challengeFriendBtn: 'RZUĆ WYZWANIE ZNAJOMEMU',
      restartBtn: 'ZAGRAJ PONOWNIE',
      rulesBtn: 'ZASADY',
      labelLevel: 'Poziom',
      labelScore: 'Wynik',
      labelBest: 'Rekord',
      levelPrefix: (lvl) => `POZ. ${lvl}`,
      targetsLabel: (count, total) => `Pola do trafienia: ${count}/${total}`,
      diffEasy: 'Łatwy',
      diffMedium: 'Średni',
      diffHard: 'Trudny',
      readyText: 'Gotowy na szybki test pamięci?',
      memorizeText: 'Zapamiętaj świecące pola!',
      recallText: 'Odtwórz układ!',
      rotateText: (angle) => `Obrót o ${angle > 0 ? '+' : ''}${angle}°!`,
      afterRotateText: 'Gdzie były pola? Kliknij!',
      levelUpText: (pts) => `✨ Świetnie! +${pts} pkt`,
      gameOverText: (nick, lvl) => `💥 ${nick}, koniec! Osiągnięto poziom ${lvl}`,
      challengeBanner: (target, from) => from
        ? `🏆 <strong>${from}</strong> zdobył(a) <strong>${target}</strong> pkt — pobijesz ten wynik?`
        : `🏆 Wyzwanie od znajomego: pobij <strong>${target}</strong> pkt!`,
      shareTitle: 'Wyzwanie w Ślepej Pamięci',
      shareMessage: (nick, pts, url) => `${nick} zdobył(a) ${pts} pkt w grze Ślepa Pamięć! Pobijesz wynik ${nick}? ${url}`,
      copiedToast: (nick, pts) => `Skopiowano! ${nick}: ${pts} pkt — wyślij znajomemu.`
    },
    uk: {
      pageTitle: 'Сліпа Пам’ять — Brain Teaser',
      brandTitle: 'СЛІПА ПАМ’ЯТЬ',
      introTitle: 'Сліпа Пам’ять',
      introLead: 'Починаєш з найлегшого рівня, далі середній і складний по черзі (поворот лише на 90°) — а кожен 5-й рівень легкий для перепочинку!',
      rule1: '<strong>Запам’ятай спалах:</strong> Запам’ятай, які клітинки світяться, доки не сплив час.',
      rule2: '<strong>Ритм середній ↔ складний:</strong> Після 1-го рівня чергуються середній і складний, а кожен 5-й рівень легкий.',
      rule3: '<strong>Тисни та змагайся:</strong> Збирай бали, потрапляй у Топ-5 і кидай виклики друзям.',
      nicknameLabel: 'Твій нікнейм',
      nicknamePlaceholder: 'Введи свій нікнейм...',
      guestName: 'Гравець',
      playerBadge: (nick) => `Гравець: ${nick}`,
      leaderboardTitle: 'ТОП-5 ГРАВЦІВ',
      emptySlot: 'Поки немає',
      ptsUnit: 'балів',
      startBtn: 'ПОЧАТИ ГРУ',
      inviteBtn: 'ЗАПРОСИТИ ДРУЗІВ ДО ЗМАГАНЬ',
      challengeFriendBtn: 'КИНУТИ ВИКЛИК ДРУГУ',
      restartBtn: 'ЗІГРАТИ ЩЕ РАЗ',
      rulesBtn: 'ПРАВИЛА',
      labelLevel: 'Рівень',
      labelScore: 'Рахунок',
      labelBest: 'Рекорд',
      levelPrefix: (lvl) => `РІВ. ${lvl}`,
      targetsLabel: (count, total) => `Клітинки: ${count}/${total}`,
      diffEasy: 'Легкий',
      diffMedium: 'Середній',
      diffHard: 'Складний',
      readyText: 'Готовий до швидкого тренування пам’яті?',
      memorizeText: 'Запам’ятай клітинки, що світяться!',
      recallText: 'Відтвори візерунок!',
      rotateText: (angle) => `Поворот на ${angle > 0 ? '+' : ''}${angle}°!`,
      afterRotateText: 'Де були клітинки? Натисни!',
      levelUpText: (pts) => `✨ Чудово! +${pts} балів`,
      gameOverText: (nick, lvl) => `💥 ${nick}, кінець! Рівень ${lvl}`,
      challengeBanner: (target, from) => from
        ? `🏆 <strong>${from}</strong> набрав(ла) <strong>${target}</strong> балів — зможеш побити?`
        : `🏆 Виклик від друга: побий <strong>${target}</strong> балів!`,
      shareTitle: 'Виклик у грі Сліпа Пам’ять',
      shareMessage: (nick, pts, url) => `${nick} набрав(ла) ${pts} балів у Сліпій Пам’яті! Зможеш побити результат ${nick}? ${url}`,
      copiedToast: (nick, pts) => `Скопійовано! ${nick}: ${pts} балів — надішли другу.`
    }
  };

  let currentLang = 'en';

  const introScreen = document.getElementById('introScreen');
  const playScreen = document.getElementById('playScreen');
  const nicknameInput = document.getElementById('nicknameInput');
  const playerBadge = document.getElementById('playerBadge');
  const startFromIntroBtn = document.getElementById('startFromIntroBtn');
  const inviteIntroBtn = document.getElementById('inviteIntroBtn');
  const inviteGameBtn = document.getElementById('inviteGameBtn');
  const restartBtn = document.getElementById('restartBtn');
  const backToRulesBtn = document.getElementById('backToRulesBtn');
  const gameControls = document.getElementById('gameControls');
  const challengeBanner = document.getElementById('challengeBanner');
  const introLeaderboardListEl = document.getElementById('introLeaderboardList');
  const playLeaderboardListEl = document.getElementById('playLeaderboardList');
  const toastEl = document.getElementById('toast');

  const boardEl = document.getElementById('board');
  const statusEl = document.getElementById('statusText');
  const levelVal = document.getElementById('levelVal');
  const scoreVal = document.getElementById('scoreVal');
  const bestVal = document.getElementById('bestVal');
  const targetsInfoEl = document.getElementById('targetsInfo');
  const paceBadgeEl = document.getElementById('paceBadge');
  const timerFill = document.getElementById('timerFill');

  let level = 1;
  let score = 0;
  let bestScore = Number(localStorage.getItem('blindMemoryBest') || 0);
  bestVal.textContent = bestScore;

  const savedNick = localStorage.getItem('blindMemoryNick') || '';
  nicknameInput.value = savedNick;

  let leaderboard = loadLeaderboard();

  let gridSize = 3;
  let pattern = new Set();
  let found = new Set();
  let canClick = false;
  let currentRotation = 0;
  let currentDifficulty = 'easy';
  let roundTimer = null;
  let spinTimer = null;
  let nextLevelTimer = null;

  const urlParams = new URLSearchParams(window.location.search);
  const challengeTarget = Number(urlParams.get('challenge') || 0);
  const challengerName = (urlParams.get('from') || '').trim().slice(0, 20);

  function loadLeaderboard() {
    try {
      const raw = JSON.parse(localStorage.getItem('blindMemoryTop5') || '[]');
      if (!Array.isArray(raw)) return [];
      return raw
        .filter(item => item && typeof item.name === 'string' && Number.isFinite(Number(item.score)))
        .map(item => ({ name: item.name.trim().slice(0, 20) || 'Guest', score: Math.max(0, Math.floor(Number(item.score))) }))
        .sort((a, b) => b.score - a.score)
        .slice(0, 5);
    } catch (_) {
      return [];
    }
  }

  function saveLeaderboard() {
    leaderboard = leaderboard
      .filter(item => item.score > 0)
      .sort((a, b) => b.score - a.score)
      .slice(0, 5);
    localStorage.setItem('blindMemoryTop5', JSON.stringify(leaderboard));
  }

  function recordScoreToLeaderboard(playerName, points) {
    const cleanName = (playerName || '').trim().slice(0, 20) || translations[currentLang].guestName;
    const cleanScore = Math.max(0, Math.floor(Number(points) || 0));
    if (cleanScore <= 0) {
      renderLeaderboard();
      return;
    }

    const existingIdx = leaderboard.findIndex(entry => entry.name.toLowerCase() === cleanName.toLowerCase());
    if (existingIdx !== -1) {
      if (cleanScore > leaderboard[existingIdx].score) {
        leaderboard[existingIdx].score = cleanScore;
        leaderboard[existingIdx].name = cleanName;
      }
    } else {
      leaderboard.push({ name: cleanName, score: cleanScore });
    }

    saveLeaderboard();
    renderLeaderboard();
  }

  function fillLeaderboardList(listEl) {
    const t = translations[currentLang];
    const activeNick = getPlayerNickname().toLowerCase();
    listEl.innerHTML = '';

    for (let i = 0; i < 5; i++) {
      const entry = leaderboard[i];
      const li = document.createElement('li');
      li.className = 'leaderboard-item';

      if (entry) {
        if (entry.name.toLowerCase() === activeNick) {
          li.classList.add('is-current-user');
        }
        li.innerHTML = `
          <span class="lb-left">
            <span class="lb-rank">#${i + 1}</span>
            <span class="lb-name">${escapeHtml(entry.name)}</span>
          </span>
          <span class="lb-score">${entry.score} ${t.ptsUnit}</span>
        `;
      } else {
        li.innerHTML = `
          <span class="lb-left">
            <span class="lb-rank">#${i + 1}</span>
            <span class="lb-name" style="opacity: 0.45;">${t.emptySlot}</span>
          </span>
          <span class="lb-score" style="opacity: 0.4;">—</span>
        `;
      }

      listEl.appendChild(li);
    }
  }

  function renderLeaderboard() {
    fillLeaderboardList(introLeaderboardListEl);
    fillLeaderboardList(playLeaderboardListEl);
  }

  function getPlayerNickname() {
    const raw = nicknameInput.value.trim();
    return raw || translations[currentLang].guestName;
  }

  function getSharedPoints() {
    if (score > 0) return score;
    if (bestScore > 0) return bestScore;
    return 300;
  }

  nicknameInput.addEventListener('input', () => {
    localStorage.setItem('blindMemoryNick', nicknameInput.value.trim());
    playerBadge.textContent = translations[currentLang].playerBadge(getPlayerNickname());
    renderLeaderboard();
  });

  function escapeHtml(str) {
    return str.replace(/[&<>"']/g, (ch) => ({
      '&': '&amp;',
      '<': '&lt;',
      '>': '&gt;',
      '"': '&quot;',
      "'": '&#39;'
    }[ch]));
  }

  function getLevelConfig(lvl) {
    if (lvl === 1) {
      return {
        difficulty: 'easy',
        gridSize: 3,
        tilesCount: 2,
        angles: [0],
        showDuration: 2500,
        pointsMultiplier: 75
      };
    }

    if (lvl % 5 === 0) {
      const cycleIndex = Math.floor(lvl / 5);
      const gSize = cycleIndex >= 4 ? 4 : 3;
      const count = Math.min(gSize * gSize - 2, 1 + cycleIndex);
      return {
        difficulty: 'easy',
        gridSize: gSize,
        tilesCount: count,
        angles: cycleIndex >= 2 ? [90, -90] : [0],
        showDuration: 2300,
        pointsMultiplier: 80
      };
    }

    const isMedium = lvl % 2 === 0;
    const progression = Math.floor(lvl / 2);

    if (isMedium) {
      const gSize = lvl >= 8 ? 4 : 3;
      const count = Math.min(gSize * gSize - 2, Math.max(2, progression + 1));
      return {
        difficulty: 'medium',
        gridSize: gSize,
        tilesCount: count,
        angles: [90, -90],
        showDuration: Math.max(1650, 2150 - progression * 60),
        pointsMultiplier: 110
      };
    } else {
      const gSize = lvl >= 7 ? 4 : 3;
      const count = Math.min(gSize * gSize - 2, Math.max(3, progression + 2));
      return {
        difficulty: 'hard',
        gridSize: gSize,
        tilesCount: count,
        angles: [90, -90],
        showDuration: Math.max(1350, 1950 - progression * 70),
        pointsMultiplier: 150
      };
    }
  }

  function getDifficultyLabel(difficulty, t) {
    if (difficulty === 'easy') return { text: t.diffEasy, cls: 'pace-easy' };
    if (difficulty === 'medium') return { text: t.diffMedium, cls: 'pace-medium' };
    return { text: t.diffHard, cls: 'pace-hard' };
  }

  function updateLevelHud(count = 2, total = 9, difficulty = 'easy') {
    const t = translations[currentLang];
    const diffMeta = getDifficultyLabel(difficulty, t);
    levelVal.textContent = t.levelPrefix(level);
    targetsInfoEl.textContent = t.targetsLabel(count, total);
    paceBadgeEl.textContent = diffMeta.text;
    paceBadgeEl.className = `pace-pill ${diffMeta.cls}`;
  }

  function showToast(msg) {
    toastEl.textContent = msg;
    toastEl.classList.add('show');
    clearTimeout(showToast._t);
    showToast._t = setTimeout(() => toastEl.classList.remove('show'), 2600);
  }

  function applyLanguage(lang) {
    const normalized = lang === 'ua' ? 'uk' : lang;
    currentLang = translations[normalized] ? normalized : 'en';
    const t = translations[currentLang];
    document.documentElement.lang = currentLang;
    document.title = t.pageTitle;

    document.querySelectorAll('.lang-btn').forEach(btn => {
      btn.classList.toggle('active', btn.dataset.lang === currentLang);
    });

    document.getElementById('brandTitle').textContent = t.brandTitle;
    document.getElementById('introTitle').textContent = t.introTitle;
    document.getElementById('introLead').textContent = t.introLead;
    document.getElementById('rule1').innerHTML = t.rule1;
    document.getElementById('rule2').innerHTML = t.rule2;
    document.getElementById('rule3').innerHTML = t.rule3;
    document.getElementById('nicknameLabel').textContent = t.nicknameLabel;
    nicknameInput.placeholder = t.nicknamePlaceholder;
    document.getElementById('introLeaderboardTitle').textContent = t.leaderboardTitle;
    document.getElementById('playLeaderboardTitle').textContent = t.leaderboardTitle;
    playerBadge.textContent = t.playerBadge(getPlayerNickname());
    startFromIntroBtn.textContent = t.startBtn;
    inviteIntroBtn.textContent = t.inviteBtn;
    inviteGameBtn.textContent = t.challengeFriendBtn;
    restartBtn.textContent = t.restartBtn;
    backToRulesBtn.textContent = t.rulesBtn;
    document.getElementById('labelLevel').textContent = t.labelLevel;
    document.getElementById('labelScore').textContent = t.labelScore;
    document.getElementById('labelBest').textContent = t.labelBest;

    updateLevelHud(pattern.size || 2, gridSize * gridSize, currentDifficulty);
    renderLeaderboard();

    if (!canClick && level === 1 && score === 0) {
      statusEl.textContent = t.readyText;
    }

    if (challengeTarget > 0) {
      const safeFrom = challengerName ? escapeHtml(challengerName) : '';
      challengeBanner.innerHTML = t.challengeBanner(challengeTarget, safeFrom);
      challengeBanner.classList.add('visible');
    }
  }

  document.querySelectorAll('.lang-btn').forEach(btn => {
    btn.addEventListener('click', () => applyLanguage(btn.dataset.lang));
  });

  async function inviteFriend() {
    const t = translations[currentLang];
    const nick = getPlayerNickname();
    const ptsToShare = getSharedPoints();
    const shareUrl = new URL(window.location.href);
    shareUrl.searchParams.set('challenge', ptsToShare);
    shareUrl.searchParams.set('lang', currentLang === 'uk' ? 'ua' : currentLang);
    shareUrl.searchParams.set('from', nick);
    const finalUrl = shareUrl.toString();
    const message = t.shareMessage(nick, ptsToShare, finalUrl);

    if (navigator.share) {
      try {
        await navigator.share({
          title: t.shareTitle,
          text: message,
          url: finalUrl
        });
        return;
      } catch (err) {
        if (err && err.name === 'AbortError') return;
      }
    }

    try {
      await navigator.clipboard.writeText(message);
    } catch (_) {
      const temp = document.createElement('textarea');
      temp.value = message;
      document.body.appendChild(temp);
      temp.select();
      document.execCommand('copy');
      document.body.removeChild(temp);
    }
    showToast(t.copiedToast(nick, ptsToShare));
  }

  inviteIntroBtn.addEventListener('click', inviteFriend);
  inviteGameBtn.addEventListener('click', inviteFriend);

  const AudioContextClass = window.AudioContext || window.webkitAudioContext;
  let audioCtx = null;
  function playTone(freq, type = 'sine', duration = 0.14) {
    try {
      if (!audioCtx) audioCtx = new AudioContextClass();
      if (audioCtx.state === 'suspended') audioCtx.resume();
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = type;
      osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
      gain.gain.setValueAtTime(0.12, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + duration);
    } catch (_) {}
  }

  const canvas = document.getElementById('particles');
  const ctx = canvas.getContext('2d');
  let particles = [];

  function resizeCanvas() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resizeCanvas);
  resizeCanvas();

  function spawnParticles(x, y, color = '#00f5d4', count = 18) {
    for (let i = 0; i < count; i++) {
      const angle = Math.random() * Math.PI * 2;
      const speed = 2 + Math.random() * 5;
      particles.push({
        x, y,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed,
        life: 1,
        color,
        size: 3 + Math.random() * 4
      });
    }
  }

  function animateParticles() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    particles = particles.filter(p => p.life > 0);
    for (const p of particles) {
      p.x += p.vx;
      p.y += p.vy;
      p.vy += 0.12;
      p.life -= 0.03;
      ctx.globalAlpha = Math.max(0, p.life);
      ctx.fillStyle = p.color;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
      ctx.fill();
    }
    ctx.globalAlpha = 1;
    requestAnimationFrame(animateParticles);
  }
  animateParticles();

  function popStat(el) {
    el.classList.remove('pop');
    void el.offsetWidth;
    el.classList.add('pop');
    setTimeout(() => el.classList.remove('pop'), 200);
  }

  function buildBoard() {
    boardEl.innerHTML = '';
    boardEl.style.gridTemplateColumns = `repeat(${gridSize}, 1fr)`;
    boardEl.style.gridTemplateRows = `repeat(${gridSize}, 1fr)`;
    const total = gridSize * gridSize;

    for (let i = 0; i < total; i++) {
      const tile = document.createElement('div');
      tile.className = 'tile';
      tile.dataset.index = i;
      tile.addEventListener('pointerdown', (e) => handleTileClick(i, tile, e));
      boardEl.appendChild(tile);
    }
  }

  function clearTimers() {
    clearTimeout(roundTimer);
    clearTimeout(spinTimer);
    clearTimeout(nextLevelTimer);
  }

  function startLevel() {
    clearTimers();
    const t = translations[currentLang];
    canClick = false;
    found.clear();
    pattern.clear();

    const cfg = getLevelConfig(level);
    gridSize = cfg.gridSize;
    currentDifficulty = cfg.difficulty;
    buildBoard();

    while (pattern.size < cfg.tilesCount) {
      pattern.add(Math.floor(Math.random() * gridSize * gridSize));
    }

    updateLevelHud(pattern.size, gridSize * gridSize, currentDifficulty);
    popStat(levelVal);

    const tiles = boardEl.querySelectorAll('.tile');
    statusEl.textContent = t.memorizeText;
    playTone(320, 'triangle', 0.2);

    pattern.forEach(idx => tiles[idx].classList.add('lit'));

    timerFill.style.transition = 'none';
    timerFill.style.width = '100%';
    requestAnimationFrame(() => {
      timerFill.style.transition = `width ${cfg.showDuration}ms linear`;
      timerFill.style.width = '0%';
    });

    roundTimer = setTimeout(() => {
      tiles.forEach(tile => tile.classList.remove('lit'));

      const deltaAngle = cfg.angles[Math.floor(Math.random() * cfg.angles.length)];
      currentRotation += deltaAngle;

      if (deltaAngle !== 0) {
        statusEl.innerHTML = `<span class="rotate-badge">${t.rotateText(deltaAngle)}</span>`;
        playTone(220, 'sine', 0.35);
      } else {
        statusEl.textContent = t.recallText;
      }

      boardEl.style.transform = `rotateZ(${currentRotation}deg) scale(0.96)`;
      spinTimer = setTimeout(() => {
        boardEl.style.transform = `rotateZ(${currentRotation}deg) scale(1)`;
        canClick = true;
        if (deltaAngle !== 0) statusEl.textContent = t.afterRotateText;
      }, 1300);
    }, cfg.showDuration);
  }

  function handleTileClick(idx, tile, event) {
    if (!canClick || found.has(idx)) return;
    const t = translations[currentLang];

    if (pattern.has(idx)) {
      found.add(idx);
      tile.classList.add('correct');
      playTone(440 + found.size * 70, 'sine', 0.14);
      spawnParticles(event.clientX, event.clientY, '#00f5d4', 16);

      if (found.size === pattern.size) {
        canClick = false;
        const cfg = getLevelConfig(level);
        const pts = level * cfg.pointsMultiplier;
        score += pts;
        scoreVal.textContent = score;
        popStat(scoreVal);

        if (score > bestScore) {
          bestScore = score;
          bestVal.textContent = bestScore;
          localStorage.setItem('blindMemoryBest', bestScore);
          popStat(bestVal);
        }

        recordScoreToLeaderboard(getPlayerNickname(), score);

        statusEl.textContent = t.levelUpText(pts);
        playTone(660, 'triangle', 0.25);
        spawnParticles(window.innerWidth / 2, window.innerHeight / 2, '#ffbe0b', 35);

        level++;
        nextLevelTimer = setTimeout(startLevel, 1100);
      }
    } else {
      canClick = false;
      tile.classList.add('wrong');
      playTone(130, 'sawtooth', 0.4);
      spawnParticles(event.clientX, event.clientY, '#ff2a85', 25);

      const tiles = boardEl.querySelectorAll('.tile');
      pattern.forEach(pIdx => {
        if (!found.has(pIdx)) tiles[pIdx].classList.add('missed');
      });

      recordScoreToLeaderboard(getPlayerNickname(), score);

      statusEl.textContent = t.gameOverText(getPlayerNickname(), level);
      gameControls.style.display = 'flex';
    }
  }

  function startNewGame() {
    localStorage.setItem('blindMemoryNick', nicknameInput.value.trim());
    playerBadge.textContent = translations[currentLang].playerBadge(getPlayerNickname());
    level = 1;
    score = 0;
    currentRotation = 0;
    boardEl.style.transform = 'rotateZ(0deg)';
    scoreVal.textContent = score;
    gameControls.style.display = 'none';
    introScreen.style.display = 'none';
    playScreen.classList.add('active');
    renderLeaderboard();
    startLevel();
  }

  startFromIntroBtn.addEventListener('click', startNewGame);
  restartBtn.addEventListener('click', startNewGame);
  nicknameInput.addEventListener('keydown', (e) => {
    if (e.key === 'Enter') startNewGame();
  });

  backToRulesBtn.addEventListener('click', () => {
    clearTimers();
    canClick = false;
    playScreen.classList.remove('active');
    introScreen.style.display = 'flex';
    renderLeaderboard();
  });

  if (challengeTarget > 0 && challengerName) {
    recordScoreToLeaderboard(challengerName, challengeTarget);
  }

  const initialLang = urlParams.get('lang');
  applyLanguage(initialLang || 'en');
  buildBoard();
</script>
</body>
</html>
