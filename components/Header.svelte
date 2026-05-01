<script>
  export let appName = "HIIT";
  export let lang = 'en';
  export let theme = 'dark';
  export let profiles = []; // 接收 profiles 陣列
  export let loadProfile = (settings) => {}; // 接收載入 profile 的函數
  export let deleteProfile = (name) => {}; // 接收刪除 profile 的函數

  let showMenu = false; // 控制下拉選單顯示

  const i18n = {
    zh: {
      resetBtn: "重置所有資料",
      confirmReset: "確定要重置所有資料嗎？這將清空所有儲存的設定與紀錄，且無法復原。"
    },
    en: {
      resetBtn: "Reset All Data", // 舊的重置按鈕
      profiles: "Saved Profiles",
      load: "Load",
      delete: "Delete",
      confirmReset: "Are you sure you want to reset all data? This will clear all stored settings and history."
    }
  };

  function toggleTheme() {
    if (theme === 'light') theme = 'dark';
    else if (theme === 'dark') theme = 'zen';
    else theme = 'light';
  }

  function resetAllData() {
    if (confirm(i18n[lang].confirmReset)) {
      localStorage.clear();
      window.location.reload();
    }
  }
</script>

<nav class="top-nav">
  <div class="brand-container">
    <h1 class="brand" on:click={() => showMenu = !showMenu} role="button" tabindex="0">
      {appName.slice(0, 2)}<span>{appName.slice(2)}</span>
    </h1>
    <!-- 下拉選單 -->
    {#if showMenu}
      <div class="dropdown-menu">
        <button class="menu-item reset-all" on:click={resetAllData}>{i18n[lang].resetBtn}</button>
        
        {#if profiles.length > 0}
          <div class="menu-divider"></div>
          <div class="menu-group-title">{i18n[lang].profiles}</div>
          {#each profiles as profile (profile.name)}
            <div class="profile-item">
              <button class="menu-item profile-name" on:click={() => { loadProfile(profile); showMenu = false; }}>
                {profile.name}
              </button>
              <button class="menu-item delete-profile" on:click={() => deleteProfile(profile.name)}>{i18n[lang].delete}</button>
            </div>
          {/each}
        {/if}
      </div>
    {/if}
  </div>
  <div class="nav-controls">
    <button class="theme-toggle" on:click={toggleTheme}>
      {theme === 'zen' ? 'ZEN' : theme.toUpperCase()}
    </button>
    <div class="lang-switcher">
      <button class:active={lang === 'zh'} on:click={() => lang = 'zh'}>ZH</button>
      <button class:active={lang === 'en'} on:click={() => lang = 'en'}>EN</button>
    </div>
  </div>
</nav>

<style>
  .top-nav {
    background: var(--bg-color);
    padding: 1rem 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px solid var(--border-color);
  }
  .brand-container { position: relative; display: flex; align-items: center; }
  .brand { 
    font-size: 1.2rem; margin: 0; color: var(--text-color); 
    cursor: pointer; user-select: none; 
    transition: all 0.1s ease-in-out;
    border: 1px solid var(--border-color);
    padding: 0.3rem 0.8rem;
    border-radius: 6px;
    background: transparent;
    display: flex;
    align-items: center;
    line-height: 1;
  }
  .brand span { font-weight: 200; opacity: 0.7; }
  .brand:hover {
    background: var(--border-color);
  }
  .brand:active { transform: scale(0.95); }
  
  .dropdown-menu {
    position: absolute;
    top: 100%;
    left: 0;
    background: var(--bg-color);
    border: 1px solid var(--border-color);
    margin-top: 0.5rem;
    z-index: 100;
    min-width: 150px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    padding: 0.5rem 0;
  }
  .menu-item {
    width: 100%;
    text-align: left;
    border: none;
    padding: 0.75rem 1rem;
    border-radius: 0;
    font-size: 0.8rem;
    cursor: pointer;
    background: transparent;
    color: var(--text-color);
  }
  .menu-item:hover { background: var(--border-color); }
  .menu-item.reset-all { color: #ef4444; }
  .menu-item.reset-all:hover { background: #ef4444; color: white; }

  .menu-divider {
    height: 1px;
    background: var(--border-color);
    margin: 0.5rem 0;
  }
  .menu-group-title {
    font-size: 0.7rem;
    color: var(--text-color);
    opacity: 0.5;
    padding: 0.5rem 1rem 0.25rem;
    text-transform: uppercase;
  }
  .profile-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .nav-controls { display: flex; align-items: center; gap: 1.5rem; }
  .lang-switcher { display: flex; gap: 0.25rem; }
  
  button {
    background: transparent;
    color: var(--text-color);
    border: 1px solid var(--border-color);
    padding: 0.4rem 0.8rem;
    border-radius: 4px;
    cursor: pointer;
    font-size: 0.7rem;
    letter-spacing: 0.1em;
    transition: all 0.2s;
  }
  
  button:hover { border-color: var(--text-color); }
  button.active { background: var(--text-color); color: var(--bg-color); }
  .profile-item .menu-item { padding-right: 0.5rem; }
  .profile-item .delete-profile {
    color: #ef4444; border: none; padding: 0.5rem; font-size: 0.7rem;
  }
  
  .theme-toggle {
    font-weight: bold;
    border: none;
    text-decoration: underline;
    text-underline-offset: 4px;
  }
</style>