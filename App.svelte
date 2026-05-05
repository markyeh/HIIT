<script>
  import Header from './components/Header.svelte';
  import HIITTimer from './components/HIITTimer.svelte';
  import { onMount } from 'svelte';

  let appName = "HIIT";
  let lang = 'en'; // 預設語系為英文
  let theme = 'dark'; // 'light', 'dark', or 'zen'

  // HIIT Timer 的設定值，由 App.svelte 管理並綁定到 HIITTimer
  let work = 30;
  let rest = 10;
  let rounds = 5;
  let initialDelay = 5;
  let currentProfileName = ''; // 用來同步 HIITTimer 內的輸入框

  // 儲存的設定檔列表
  let profiles = [];
  const MAX_PROFILES = 10;

  // 在組件掛載時載入 profiles
  onMount(() => {
    const savedProfiles = localStorage.getItem('hiit_profiles');
    if (savedProfiles) {
      try {
        profiles = JSON.parse(savedProfiles);
      } catch (e) {
        console.error("Failed to parse saved HIIT profiles", e);
        profiles = [];
      }
    }
  });

  // 當 profiles 陣列改變時，自動儲存到 localStorage
  $: if (typeof localStorage !== 'undefined' && profiles) {
    localStorage.setItem('hiit_profiles', JSON.stringify(profiles));
  }

  // 新增設定檔
  function addProfile(name, settings) {
    if (!name || name.trim() === '') {
      return { success: false, error: lang === 'zh' ? '請輸入名稱' : 'Name required' };
    }

    const index = profiles.findIndex(p => p.name === name.trim());
    if (index !== -1) {
      // 更新現有設定檔
      profiles[index] = { name: name.trim(), ...settings };
      profiles = [...profiles]; // 觸發 Svelte 反應式更新
      return { success: true, message: lang === 'zh' ? '已更新' : 'Updated' };
    } else {
      // 新增設定檔
      if (profiles.length >= MAX_PROFILES) {
        return { success: false, error: lang === 'zh' ? '已達上限' : 'Limit reached' };
      }
      profiles = [...profiles, { name: name.trim(), ...settings }];
      return { success: true, message: lang === 'zh' ? '已儲存' : 'Saved' };
    }
  }

  // 載入設定檔
  function loadProfile(profileSettings) {
    work = profileSettings.work;
    rest = profileSettings.rest;
    rounds = profileSettings.rounds;
    initialDelay = profileSettings.initialDelay;
    currentProfileName = profileSettings.name; // 載入時自動填入名稱
  }

  // 刪除設定檔
  function deleteProfile(name) {
    if (confirm(lang === 'zh' ? `確定要刪除設定檔 "${name}" 嗎？` : `Are you sure you want to delete profile "${name}"?`)) {
      profiles = profiles.filter(p => p.name !== name);
    }
  }
</script>

<svelte:head>
  <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>⏱️</text></svg>">
</svelte:head>

<div class="modern-app" class:light-mode={theme === 'light'} class:zen-mode={theme === 'zen'}>
  <Header {appName} bind:lang bind:theme {profiles} {loadProfile} {deleteProfile} />

  <main class="dashboard-grid">
    <HIITTimer 
      {lang} 
      {theme} 
      bind:work 
      bind:rest 
      bind:rounds 
      bind:initialDelay 
      {addProfile} 
      {profiles}
      bind:newProfileName={currentProfileName}
    />
  </main>
</div>

<style>
  .modern-app {
    --bg-color: #000;
    --text-color: #fff;
    --border-color: #333;
    min-height: 100vh;
    background-color: var(--bg-color);
    color: var(--text-color);
  }

  .modern-app.light-mode {
    --bg-color: #fff;
    --text-color: #000;
    --border-color: #ddd;
  }

  .modern-app.zen-mode {
    --bg-color: #f5f2ed;
    --text-color: #433d3c;
    --border-color: #dcd5c9;
  }

  :global(body) {
    font-family: 'Inter', system-ui, sans-serif;
    margin: 0;
  }

  .dashboard-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: 2rem;
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
  }
</style>