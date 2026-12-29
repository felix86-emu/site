---
layout: page
title: felix86 Compatibility List
permalink: /compat/
---

<div class="compat-container">
  <style>
    :root {
      --card-bg: #ffffff;
      --text-main: #333333;
      --text-muted: #666666;
      --accent-color: #007bff;
      --border-color: #d8dce1;
      --radius: 4px;
      --transition-speed: 0.3s;
      --transition-fast: 0.15s;
    }

    #main.container {
      max-width: 1400px !important;
      width: 95% !important;
    }

    .compat-container {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      color: var(--text-main);
      max-width: none;
      margin: 0 auto;
      padding: 20px;
    }

    .controls {
      display: flex;
      flex-direction: column;
      gap: 20px;
      margin-bottom: 30px;
      background: var(--card-bg);
      padding: 20px;
      border: 1px solid var(--border-color);
      border-radius: var(--radius);
      box-shadow: 0 1px 2px rgba(0,0,0,0.04);
    }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .tab {
      cursor: pointer;
      padding: 10px 20px;
      background: #f1f3f5;
      border-radius: var(--radius);
      font-weight: 500;
      transition: background var(--transition-fast), border-color var(--transition-fast), color var(--transition-fast);
      border: 1px solid var(--border-color);
      font-size: 14px;
    }

    .tab:focus-visible {
      outline: 2px solid var(--accent-color);
      outline-offset: 2px;
    }

    @media (hover: hover) {
      .tab:hover {
        background: #e4e8ec;
        border-color: #c4cad1;
      }
    }

    .tab.active {
      background: var(--accent-color);
      color: white;
    }

    .controls-top {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
    }

    .add-game-button {
      padding: 10px 20px;
      background: #28a745;
      color: white !important;
      border: 1px solid #218838;
      border-radius: var(--radius);
      font-weight: 500;
      font-size: 14px;
      text-decoration: none !important;
      white-space: nowrap;
      margin-left: auto;
      transition: background var(--transition-fast);
    }

    .add-game-button:focus-visible {
      outline: 2px solid var(--accent-color);
      outline-offset: 2px;
    }

    @media (hover: hover) {
      .add-game-button:hover {
        background: #218838;
      }
    }

    .search-container {
      position: relative;
      width: 100%;
    }

    .search-input {
      width: 100%;
      max-width: 500px;
      padding: 12px 16px;
      border: 1px solid var(--border-color);
      border-radius: var(--radius);
      font-size: 16px;
      transition: border-color var(--transition-speed);
      outline: none;
      box-sizing: border-box;
    }

    .search-input:focus {
      border-color: var(--accent-color);
      box-shadow: 0 0 0 3px rgba(0,123,255,0.15);
    }

    .game-list {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
      gap: 15px;
      margin-bottom: 40px;
    }

    .game-card {
      position: relative;
      background: var(--card-bg);
      border: 1px solid var(--border-color);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: 0 1px 2px rgba(0,0,0,0.04);
      transition: transform var(--transition-speed), box-shadow var(--transition-speed), border-color var(--transition-speed);
      display: flex;
      flex-direction: column;
    }

    @media (hover: hover) {
      .game-card:hover {
        transform: translateY(-3px);
        border-color: #b6bcc4;
        box-shadow: 0 4px 12px rgba(0,0,0,0.10);
      }
    }

    .game-image-container {
      position: relative;
      width: 100%;
      padding-top: 56.25%; /* 16:9 Aspect Ratio */
      background: #f0f0f0;
      border-bottom: 1px solid var(--border-color);
    }

    .game-image {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .game-image[src*="felix86NoThoughts"] {
      object-fit: contain;
      object-position: center;
    }

    .game-info {
      padding: 12px;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
      gap: 8px;
    }

    .game-title {
      margin: 0;
      font-size: 18px;
      font-weight: 700;
      line-height: 1.4;
      height: 2.8em;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .game-title a {
      color: var(--text-main);
      text-decoration: none;
    }

    .game-title a::after {
      content: '';
      position: absolute;
      inset: 0;
    }

    @media (hover: hover) {
      .game-card:hover .game-title a {
        color: var(--accent-color);
      }
    }

    .game-title a:focus-visible {
      outline: none;
    }

    .game-card:has(.game-title a:focus-visible) {
      outline: 2px solid var(--accent-color);
      outline-offset: 2px;
    }

    .status {
      display: inline-block;
      padding: 4px 12px;
      border: 1px solid transparent;
      border-radius: 3px;
      font-size: 12px;
      font-weight: 600;
      text-transform: uppercase;
      white-space: nowrap;
      width: fit-content;
      margin-top: auto;
    }

    .game-card.placeholder {
      visibility: hidden;
      border-color: transparent;
      box-shadow: none;
      pointer-events: none;
    }

    .game-card.placeholder,
    .game-card.placeholder:hover {
      transform: none;
    }

    .status.green { background: #d4edda; color: #155724; border: 1px solid #a9d9b8; }
    .status.yellow { background: #fff3cd; color: #856404; border: 1px solid #ecd9a0; }
    .status.red { background: #f8d7da; color: #721c24; border: 1px solid #eeb2b8; }
    .status.gray { background: #e2e3e5; color: #383d41; border: 1px solid #c6c8cb; }

    .pagination {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-top: 40px;
      flex-wrap: wrap;
    }

    .pagination button {
      padding: 8px 10px;
      min-width: 48px;
      text-align: center;
      border: 1px solid var(--border-color);
      background: white;
      border-radius: var(--radius);
      cursor: pointer;
      transition: background var(--transition-fast), border-color var(--transition-fast), color var(--transition-fast);
      font-weight: 500;
      font-variant-numeric: tabular-nums;
    }

    .pagination button:focus-visible {
      outline: 2px solid var(--accent-color);
      outline-offset: 2px;
    }

    @media (hover: hover) {
      .pagination button:hover:not(:disabled):not(.active) {
        background: #f8f9fa;
        border-color: #adb5bd;
      }
    }

    .pagination button:disabled {
      color: #adb5bd;
      background: #f8f9fa;
      cursor: default;
    }

    .pagination button.active {
      background: var(--accent-color);
      color: white;
      border-color: var(--accent-color);
    }

    .no-results {
      text-align: center;
      padding: 50px;
      grid-column: 1 / -1;
      color: var(--text-muted);
      font-size: 18px;
    }

    @media (max-width: 600px) {
      .compat-container {
        padding: 10px;
      }
      .game-list {
        grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
        gap: 10px;
      }
      .game-title {
        font-size: 15px;
      }
      .game-info {
        padding: 10px;
      }
      .controls {
        padding: 15px;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .game-card,
      .tab,
      .search-input,
      .pagination button {
        transition: none;
      }

      .game-card:hover {
        transform: none;
      }
    }
  </style>

  <div class="controls">
    <div class="controls-top">
      <div class="tabs">
        <button class="tab active" onclick="filterCategory('all', this)">All</button>
        <button class="tab" onclick="filterCategory('working', this)">Working</button>
        <button class="tab" onclick="filterCategory('partial', this)">Partial</button>
        <button class="tab" onclick="filterCategory('not-working', this)">Broken</button>
      </div>
      <a class="add-game-button" href="https://github.com/felix86-emu/compatibility-list/issues/new?template=compatibility.yml" target="_blank" rel="noopener">Add game</a>
    </div>
    <div class="search-container">
      <input class="search-input" type="text" placeholder="Search games..." onkeyup="applyFilters()">
    </div>
  </div>

  <div class="game-list" id="games"></div>
  <div class="pagination" id="pagination"></div>

  <div id="all-games" style="display: none">
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/229.jpg" alt="Alien: Isolation" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/229">Alien: Isolation</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/228.jpg" alt="Metal Gear Solid" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/228">Metal Gear Solid</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/227.jpg" alt="Fallout 3: Game of the Year Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/227">Fallout 3: Game of the Year Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/226.jpg" alt="Fallout Tactics" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/226">Fallout Tactics</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/225.jpg" alt="Sid Meier's Civilization III Complete" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/225">Sid Meier's Civilization III Complete</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/224.jpg" alt="FlatOut" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/224">FlatOut</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/223.jpg" alt="Three Minutes To Eight" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/223">Three Minutes To Eight</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/222.jpg" alt="Spirited Thief" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/222">Spirited Thief</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/221.jpg" alt="Overcooked: Gourmet Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/221">Overcooked: Gourmet Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/220.jpg" alt="Gravity Circuit" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/220">Gravity Circuit</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/219.jpg" alt="Broforce" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/219">Broforce</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/218.jpg" alt="80 Days" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/218">80 Days</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/217.jpg" alt="Wolfenstein II: The New Colossus" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/217">Wolfenstein II: The New Colossus</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/216.jpg" alt="War Thunder" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/216">War Thunder</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/215.jpg" alt="Watch_Dogs 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/215">Watch_Dogs 2</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/214.jpg" alt="Assassin's Creed: Origins" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/214">Assassin's Creed: Origins</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/213.jpg" alt="Resident Evil 5" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/213">Resident Evil 5</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/212.jpg" alt="Batman: Arkham Knight" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/212">Batman: Arkham Knight</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/211.jpg" alt="Ghost of Tsushima DIRECTOR'S CUT" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/211">Ghost of Tsushima DIRECTOR'S CUT</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/210.jpg" alt="Battlefield 3" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/210">Battlefield 3</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/209.jpg" alt="Assassin's Creed Rogue" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/209">Assassin's Creed Rogue</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/208.jpg" alt="Crysis 2 Remastered" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/208">Crysis 2 Remastered</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/207.jpg" alt="Red Dead Redemption" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/207">Red Dead Redemption</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/206.jpg" alt="Call of Duty (2003)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/206">Call of Duty (2003)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/205.jpg" alt="SENRAN KAGURA Peach Beach Splash" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/205">SENRAN KAGURA Peach Beach Splash</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/204.jpg" alt="Halls of Torment" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/204">Halls of Torment</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/203.jpg" alt="Vampire Survivors" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/203">Vampire Survivors</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/202.jpg" alt="Banana" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/202">Banana</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/201.jpg" alt="Drunken Goddess Reflux" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/201">Drunken Goddess Reflux</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/200.jpg" alt="OneShot" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/200">OneShot</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/199.jpg" alt="Outer Wilds" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/199">Outer Wilds</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/197.jpg" alt="Happy Wheels" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/197">Happy Wheels</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/196.jpg" alt="Grand Theft Auto V Legacy" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/196">Grand Theft Auto V Legacy</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/195.jpg" alt="Team Fortress 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/195">Team Fortress 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/194.jpg" alt="Trackmania" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/194">Trackmania</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/193.jpg" alt="Wreckfest" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/193">Wreckfest</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/192.jpg" alt="Steam Engine Simulator" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/192">Steam Engine Simulator</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/191.jpg" alt="Need for Speed: Most Wanted (2012)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/191">Need for Speed: Most Wanted (2012)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/190.jpg" alt="Steam" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/190">Steam</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/189.jpg" alt="art of rally" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/189">art of rally</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/188.jpg" alt="CarX Drift Racing Online" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/188">CarX Drift Racing Online</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/187.jpg" alt="Assetto Corsa" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/187">Assetto Corsa</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/186.jpg" alt="BeamNG.drive" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/186">BeamNG.drive</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/185.jpg" alt="NIGHT-RUNNERS™ PROLOGUE" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/185">NIGHT-RUNNERS™ PROLOGUE</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/184.jpg" alt="Grand Theft Auto V Enhanced" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/184">Grand Theft Auto V Enhanced</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/183.jpg" alt="Doom Eternal" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/183">Doom Eternal</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/182.jpg" alt="Diablo III" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/182">Diablo III</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/181.jpg" alt="Hearthstone" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/181">Hearthstone</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/180.jpg" alt="Battle.Net" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/180">Battle.Net</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/179.jpg" alt="Call of Duty: Black Ops II" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/179">Call of Duty: Black Ops II</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/178.jpg" alt="Call of Duty: Modern Warfare 3 (2011)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/178">Call of Duty: Modern Warfare 3 (2011)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/177.jpg" alt="Mortal Kombat 1" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/177">Mortal Kombat 1</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/176.jpg" alt="Monster Hunter: World" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/176">Monster Hunter: World</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/175.jpg" alt="Call Of Duty: Black Ops II - Zombies" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/175">Call Of Duty: Black Ops II - Zombies</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/174.jpg" alt="Rain World" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/174">Rain World</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/173.jpg" alt="Black Myth: Wukong" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/173">Black Myth: Wukong</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/172.jpg" alt="Sekiro: Shadows Die Twice" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/172">Sekiro: Shadows Die Twice</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/171.jpg" alt="The Sims 4" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/171">The Sims 4</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="DEATH STRANDING DIRECTOR'S CUT" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/170">DEATH STRANDING DIRECTOR'S CUT</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/169.jpg" alt="Need for Speed Heat" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/169">Need for Speed Heat</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/168.jpg" alt="Devil May Cry 5" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/168">Devil May Cry 5</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/167.jpg" alt="Marvel's Spider-Man" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/167">Marvel's Spider-Man</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/166.jpg" alt="TEKKEN 7" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/166">TEKKEN 7</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/165.jpg" alt="TEKKEN 8" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/165">TEKKEN 8</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/164.jpg" alt="osu!" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/164">osu!</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/163.jpg" alt="Tomb Raider GOTY" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/163">Tomb Raider GOTY</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/162.jpg" alt="Starbound" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/162">Starbound</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/161.jpg" alt="Spirit of the North" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/161">Spirit of the North</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/160.jpg" alt="Counter-Strike 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/160">Counter-Strike 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/159.jpg" alt="Blue Archive" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/159">Blue Archive</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/158.jpg" alt="Slay The Spire 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/158">Slay The Spire 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/157.jpg" alt="Spotify" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/157">Spotify</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/156.jpg" alt="Celeste 64" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/156">Celeste 64</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/155.jpg" alt="Umamusume: Pretty Derby" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/155">Umamusume: Pretty Derby</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/154.jpg" alt="Yakuza 0" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/154">Yakuza 0</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/153.jpg" alt="DiRT 3: Complete Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/153">DiRT 3: Complete Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/152.jpg" alt="Crysis 3 Remastered" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/152">Crysis 3 Remastered</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/151.jpg" alt="Crysis Remastered" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/151">Crysis Remastered</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="Disco Elysium" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/150">Disco Elysium</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/149.jpg" alt="Half-Life 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/149">Half-Life 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/148.jpg" alt="SPORE™ Collection" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/148">SPORE™ Collection</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/147.jpg" alt="Path of Titans" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/147">Path of Titans</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/146.jpg" alt="Werewolf: The Apocalypse – Earthblood" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/146">Werewolf: The Apocalypse – Earthblood</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/145.jpg" alt="Yu-Gi-Oh! Master Duel" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/145">Yu-Gi-Oh! Master Duel</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/144.jpg" alt="Brawlhalla" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/144">Brawlhalla</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/142.jpg" alt="Garfield Kart" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/142">Garfield Kart</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/141.jpg" alt="Your Only Move Is Hustle" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/141">Your Only Move Is Hustle</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/140.jpg" alt="Dishonored" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/140">Dishonored</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/139.jpg" alt="SUPERHOT" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/139">SUPERHOT</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/138.jpg" alt="Split/Second" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/138">Split/Second</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/137.jpg" alt="Mina the Hollower" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/137">Mina the Hollower</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/136.jpg" alt="The Elder Scrolls V: Skyrim Special Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/136">The Elder Scrolls V: Skyrim Special Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/135.jpg" alt="Parkitect" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/135">Parkitect</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/134.jpg" alt="God of War (2018)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/134">God of War (2018)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/133.jpg" alt="Project Zomboid" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/133">Project Zomboid</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/132.jpg" alt="FlatOut 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/132">FlatOut 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/131.jpg" alt="WeChat" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/131">WeChat</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/130.jpg" alt="Metro Exodus" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/130">Metro Exodus</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/129.jpg" alt="Hytale" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/129">Hytale</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/128.jpg" alt="Unreal Tournament 99" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/128">Unreal Tournament 99</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/127.jpg" alt="Insane 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/127">Insane 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/126.jpg" alt="Getting Over It with Bennett Foddy" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/126">Getting Over It with Bennett Foddy</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/125.jpg" alt="Heroic Games Launcher" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/125">Heroic Games Launcher</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/124.jpg" alt="Genshin Impact" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/124">Genshin Impact</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="LEGO Star Wars III: The Clone Wars" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/123">LEGO Star Wars III: The Clone Wars</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/122.jpg" alt="LEGO Indiana Jones: The Original Adventures" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/122">LEGO Indiana Jones: The Original Adventures</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/121.jpg" alt="Deponia 3: Goodbye Deponia" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/121">Deponia 3: Goodbye Deponia</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/120.jpg" alt="Deponia 2: Chaos on Deponia" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/120">Deponia 2: Chaos on Deponia</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/119.jpg" alt="HuniePop" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/119">HuniePop</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/118.jpg" alt="Divinity: Original Sin - Enhanced Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/118">Divinity: Original Sin - Enhanced Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/117.jpg" alt="Firewatch" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/117">Firewatch</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/116.jpg" alt="Northgard" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/116">Northgard</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/115.jpg" alt="Overcooked! 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/115">Overcooked! 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/114.jpg" alt="Sonic Mania" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/114">Sonic Mania</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="Shadowrun Returns" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/113">Shadowrun Returns</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/112.jpg" alt="To The Moon" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/112">To The Moon</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/111.jpg" alt="Torchlight II" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/111">Torchlight II</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/110.jpg" alt="RimWorld" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/110">RimWorld</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/109.jpg" alt="EVERSPACE" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/109">EVERSPACE</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/108.jpg" alt="Crypt of the Necrodancer" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/108">Crypt of the Necrodancer</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/107.jpg" alt="Deponia" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/107">Deponia</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/106.jpg" alt="Stellaris" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/106">Stellaris</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/105.jpg" alt="BioShock" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/105">BioShock</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/104.jpg" alt="PEAK" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/104">PEAK</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/102.jpg" alt="Batman: Arkham Origins" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/102">Batman: Arkham Origins</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/101.jpg" alt="Scribblenauts Unlimited" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/101">Scribblenauts Unlimited</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/100.jpg" alt="Noita" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/100">Noita</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/99.jpg" alt="Rayman 3: Hoodlum Havoc" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/99">Rayman 3: Hoodlum Havoc</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/98.jpg" alt="STAR WARS™: Knights of the Old Republic" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/98">STAR WARS™: Knights of the Old Republic</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/97.jpg" alt="Inscryption" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/97">Inscryption</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="Fallout New Vegas" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/96">Fallout New Vegas</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/95.jpg" alt="Postal 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/95">Postal 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/94.jpg" alt="Kerbal Space Program" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/94">Kerbal Space Program</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/93.jpg" alt="Hades" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/93">Hades</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/92.jpg" alt="Lethal Company" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/92">Lethal Company</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/91.jpg" alt="Touhou 16 - Hidden Star in Four Seasons" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/91">Touhou 16 - Hidden Star in Four Seasons</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/90.jpg" alt="Transport Fever" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/90">Transport Fever</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/89.jpg" alt="Assassin's Creed" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/89">Assassin's Creed</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/88.jpg" alt="DOOM 3" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/88">DOOM 3</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/87.jpg" alt="Hitman: Blood Money" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/87">Hitman: Blood Money</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/86.jpg" alt="Hollow Knight: Silksong" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/86">Hollow Knight: Silksong</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/85.jpg" alt="Thief Gold" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/85">Thief Gold</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/84.jpg" alt="Heroes of Might and Magic 3" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/84">Heroes of Might and Magic 3</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/83.jpg" alt="Sleeping Dogs: Definitive Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/83">Sleeping Dogs: Definitive Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/82.jpg" alt="Warhammer 40,000: Rites of War" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/82">Warhammer 40,000: Rites of War</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/81.jpg" alt="Super Meat Boy" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/81">Super Meat Boy</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/80.jpg" alt="RollerCoaster Tycoon: Deluxe" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/80">RollerCoaster Tycoon: Deluxe</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/79.jpg" alt="Counter-Strike: Source" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/79">Counter-Strike: Source</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="Far Cry 2: Fortune's Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/78">Far Cry 2: Fortune's Edition</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/77.jpg" alt="Far Cry" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/77">Far Cry</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/76.jpg" alt="Faster Than Light: Advanced Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/76">Faster Than Light: Advanced Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/75.jpg" alt="Mini Metro" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/75">Mini Metro</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/74.jpg" alt="Fallout 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/74">Fallout 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/73.jpg" alt="Enter The Gungeon" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/73">Enter The Gungeon</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/72.jpg" alt="Trackmania Nations Forever" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/72">Trackmania Nations Forever</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/71.jpg" alt="SOMA" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/71">SOMA</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/70.jpg" alt="SteamWorld Dig 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/70">SteamWorld Dig 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/69.jpg" alt="SteamWorld Dig" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/69">SteamWorld Dig</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/68.jpg" alt="TUNIC" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/68">TUNIC</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/67.jpg" alt="MiSide" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/67">MiSide</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/66.jpg" alt="Max Payne 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/66">Max Payne 2</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/65.jpg" alt="Max Payne" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/65">Max Payne</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/64.jpg" alt="FEZ" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/64">FEZ</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/63.jpg" alt="Baldur's Gate II: Enhanced Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/63">Baldur's Gate II: Enhanced Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/62.jpg" alt="Baldur's Gate: Enhanced Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/62">Baldur's Gate: Enhanced Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/61.jpg" alt="Dwarf Fortress" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/61">Dwarf Fortress</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/60.jpg" alt="SpongeBob SquarePants: Battle for Bikini Bottom - Rehydrated" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/60">SpongeBob SquarePants: Battle for Bikini Bottom - Rehydrated</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/59.jpg" alt="DOOM (2016)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/59">DOOM (2016)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/58.jpg" alt="Europa Universalis IV" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/58">Europa Universalis IV</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/57.jpg" alt="Factorio Demo" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/57">Factorio Demo</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/56.jpg" alt="The Witcher 3: Wild Hunt — Remastered" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/56">The Witcher 3: Wild Hunt — Remastered</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/55.jpg" alt="Crysis" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/55">Crysis</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/54.jpg" alt="Psychonauts 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/54">Psychonauts 2</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/53.jpg" alt="The Witcher 2: Assassins of Kings Enhanced Edition" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/53">The Witcher 2: Assassins of Kings Enhanced Edition</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/52.jpg" alt="Among Us" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/52">Among Us</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/51.jpg" alt="Deltarune" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/51">Deltarune</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/50.jpg" alt="Doki Doki Literature Club" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/50">Doki Doki Literature Club</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/49.jpg" alt="2048" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/49">2048</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/48.jpg" alt="Friday Night Funkin' (Windows)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/48">Friday Night Funkin' (Windows)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/47.jpg" alt="Sid Meier’s Civilization VI" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/47">Sid Meier’s Civilization VI</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/46.jpg" alt="Hollow Knight" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/46">Hollow Knight</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="A Hat In Time (Windows)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/45">A Hat In Time (Windows)</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/44.jpg" alt="Half-Life" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/44">Half-Life</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/43.jpg" alt="Counter Strike" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/43">Counter Strike</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/42.jpg" alt="LIMBO" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/42">LIMBO</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/41.jpg" alt="Portal 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/41">Portal 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/40.jpg" alt="Volley Pals" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/40">Volley Pals</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/39.jpg" alt="Bridge Constructor Portal" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/39">Bridge Constructor Portal</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/38.jpg" alt="140" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/38">140</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/37.jpg" alt="Death Trash" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/37">Death Trash</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/36.jpg" alt="Bzzzt (Demo)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/36">Bzzzt (Demo)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/35.jpg" alt="Shogun Showdown: Prologue" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/35">Shogun Showdown: Prologue</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/34.jpg" alt="Stardew Valley" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/34">Stardew Valley</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/33.jpg" alt="Hotline Miami" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/33">Hotline Miami</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/32.jpg" alt="Psychonauts" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/32">Psychonauts</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="Amnesia: The Dark Descent" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/31">Amnesia: The Dark Descent</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/30.jpg" alt="Worms W.M.D." class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/30">Worms W.M.D.</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/29.jpg" alt="Turok" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/29">Turok</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/28.jpg" alt="5D Chess With Multiverse Time Travel" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/28">5D Chess With Multiverse Time Travel</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/27.jpg" alt="Undertale" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/27">Undertale</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/26.jpg" alt="Portal" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/26">Portal</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/25.jpg" alt="Pizza Tower (Windows)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/25">Pizza Tower (Windows)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/24.jpg" alt="World of Goo 2" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/24">World of Goo 2</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/23.jpg" alt="Shovel Knight: Specter of Torment" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/23">Shovel Knight: Specter of Torment</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/22.jpg" alt="Terraria" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/22">Terraria</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/21.jpg" alt="Solitaire (Windows)" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/21">Solitaire (Windows)</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/20.jpg" alt="SuperTux" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/20">SuperTux</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/19.jpg" alt="Absolute Drift" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/19">Absolute Drift</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="partial">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/18.jpg" alt="Rogue Legacy" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/18">Rogue Legacy</a></h3>
    <span class="status yellow">Partially Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/17.jpg" alt="60 Seconds" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/17">60 Seconds</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="not-working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/felix86NoThoughts.png" alt="Doom 64" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/15">Doom 64</a></h3>
    <span class="status red">Not Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/14.jpg" alt="Outlast" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/14">Outlast</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/13.jpg" alt="Cuphead" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/13">Cuphead</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/12.jpg" alt="Untitled Goose Game" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/12">Untitled Goose Game</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/11.jpg" alt="Hotline Miami 2: Wrong Number" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/11">Hotline Miami 2: Wrong Number</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/10.jpg" alt="The Binding of Isaac: Rebirth" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/10">The Binding of Isaac: Rebirth</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/9.jpg" alt="Papers, Please" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/9">Papers, Please</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/8.jpg" alt="Don't Starve" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/8">Don't Starve</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/7.jpg" alt="Dimension Tripper Neptune: TOP NEP" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/7">Dimension Tripper Neptune: TOP NEP</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/6.jpg" alt="World of Goo" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/6">World of Goo</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/5.jpg" alt="Celeste" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/5">Celeste</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/4.jpg" alt="openarena" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/4">openarena</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/3.jpg" alt="SuperTuxKart" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/3">SuperTuxKart</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/2.jpg" alt="VVVVVV" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/2">VVVVVV</a></h3>
    <span class="status green">Working</span>
  </div>
</div>
<div class="game-card" data-category="working">
  <div class="game-image-container">
    <img loading="lazy" src="{{ site.baseurl }}/images/compatibility/1.jpg" alt="Balatro" class="game-image">
  </div>
  <div class="game-info">
    <h3 class="game-title"><a href="https://github.com/felix86-emu/compatibility-list/issues/1">Balatro</a></h3>
    <span class="status green">Working</span>
  </div>
</div>

  </div>

  <script>
    const allGames = Array.from(document.querySelectorAll('#all-games .game-card'));
    const gameContainer = document.getElementById('games');
    const paginationContainer = document.getElementById('pagination');
    
    let filteredGames = [...allGames];
    let currentPage = 1;
    const gamesPerPage = 12;
    let currentCategory = 'all';

    function filterCategory(category, tabElement) {
      currentCategory = category;
      currentPage = 1;
      
      document.querySelectorAll('.tab').forEach(tab => tab.classList.remove('active'));
      if (tabElement) tabElement.classList.add('active');
      
      applyFilters();
    }

    function applyFilters() {
      const searchInput = document.querySelector('.search-input');
      const searchTerm = searchInput ? searchInput.value.toLowerCase().trim() : '';

      filteredGames = allGames.filter(game => {
        const matchesCategory = currentCategory === 'all' || game.dataset.category === currentCategory;
        const title = game.querySelector('.game-title').innerText.toLowerCase();
        const matchesSearch = title.includes(searchTerm);
        return matchesCategory && matchesSearch;
      });

      currentPage = 1;
      render();
    }

    function render() {
      gameContainer.innerHTML = '';
      
      if (filteredGames.length === 0) {
        gameContainer.innerHTML = '<div class="no-results">No games found matching your criteria.</div>';
        paginationContainer.innerHTML = '';
        return;
      }

      const startIndex = (currentPage - 1) * gamesPerPage;
      const endIndex = startIndex + gamesPerPage;
      const gamesToShow = filteredGames.slice(startIndex, endIndex);

      gamesToShow.forEach(game => {
        gameContainer.appendChild(game.cloneNode(true));
      });

      for (let i = gamesToShow.length; i < gamesPerPage; i++) {
        const filler = document.createElement('div');
        filler.className = 'game-card placeholder';
        filler.setAttribute('aria-hidden', 'true');
        filler.innerHTML = '<div class="game-image-container"></div><div class="game-info"><h3 class="game-title">&nbsp;</h3><span class="status">&nbsp;</span></div>';
        gameContainer.appendChild(filler);
      }
      renderPagination();
    }

    function renderPagination() {
      paginationContainer.innerHTML = '';
      const totalPages = Math.ceil(filteredGames.length / gamesPerPage);
      
      if (totalPages <= 1) return;

      const maxVisibleButtons = 5;
      let startPage = Math.max(1, currentPage - Math.floor(maxVisibleButtons / 2));
      let endPage = Math.min(totalPages, startPage + maxVisibleButtons - 1);

      if (endPage - startPage + 1 < maxVisibleButtons) {
        startPage = Math.max(1, endPage - maxVisibleButtons + 1);
      }

      const prevBtn = createPageButton('←', () => goToPage(currentPage - 1));
      prevBtn.disabled = currentPage === 1;
      paginationContainer.appendChild(prevBtn);

      for (let i = startPage; i <= endPage; i++) {
        const btn = createPageButton(i, () => goToPage(i), i === currentPage);
        paginationContainer.appendChild(btn);
      }

      const nextBtn = createPageButton('→', () => goToPage(currentPage + 1));
      nextBtn.disabled = currentPage === totalPages;
      paginationContainer.appendChild(nextBtn);
    }

    function createPageButton(text, onClick, isActive = false) {
      const btn = document.createElement('button');
      btn.textContent = text;
      if (isActive) btn.classList.add('active');
      btn.onclick = onClick;
      return btn;
    }

    function goToPage(page) {
      currentPage = page;
      render();
    }

    window.onload = () => {
      applyFilters();
    };
  </script>
</div>

<footer style="margin-top: 50px; text-align: center; color: #666; font-size: 14px;">
  Generated from <a href="https://github.com/felix86-emu/compatibility-list">the felix86 compatibility list.</a>
</footer>
