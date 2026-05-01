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
    if (profiles.some(p => p.name === name)) {
      return { success: false, error: lang === 'zh' ? '名稱已存在' : 'Already exists' };
    }
    if (profiles.length >= MAX_PROFILES) {
      return { success: false, error: lang === 'zh' ? '已達上限' : 'Limit reached' };
    }
    profiles = [...profiles, { name, ...settings }];
    return { success: true, message: lang === 'zh' ? '已儲存' : 'Saved' };
  }

  // 載入設定檔
  function loadProfile(profileSettings) {
    work = profileSettings.work;
    rest = profileSettings.rest;
    rounds = profileSettings.rounds;
    initialDelay = profileSettings.initialDelay;
  }

  // 刪除設定檔
  function deleteProfile(name) {
    if (confirm(lang === 'zh' ? `確定要刪除設定檔 "${name}" 嗎？` : `Are you sure you want to delete profile "${name}"?`)) {
      profiles = profiles.filter(p => p.name !== name);
    }
  }
</script>

<div class="modern-app" class:light-mode={theme === 'light'} class:zen-mode={theme === 'zen'}>
  <Header {appName} bind:lang bind:theme {profiles} {loadProfile} {deleteProfile} />

  <main class="dashboard-grid">
    <HIITTimer {lang} {theme} bind:work bind:rest bind:rounds bind:initialDelay {addProfile} />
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