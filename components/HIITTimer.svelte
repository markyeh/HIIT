<script>
  import { onDestroy, onMount } from 'svelte';

  export let lang = 'en';
  export let theme = 'dark';
  export let addProfile = (name, settings) => {}; // 接收 App.svelte 傳來的儲存 profile 函數
  export let profiles = []; // 接收現有的 profiles 列表以供比對

  // 設定參數
  export let work = 30; // 改為 export let
  export let rest = 10; // 改為 export let
  export let rounds = 5; // 改為 export let
  export let initialDelay = 5; // 改為 export let
  export let newProfileName = ''; // 改為 export let，以便從外部同步選中的名稱

  let loaded = false;
  let feedbackMessage = ''; // 儲存回饋訊息
  let feedbackType = 'success'; // 'success' 或 'error'
  let volume = 50; // 預設音量 50
  let isMuted = false;
  let prevVolume = 50; // 用於恢復音量

  // Load settings from localStorage on initialization
  onMount(() => {
    const saved = localStorage.getItem('hiit_settings');
    // 這裡只載入上次使用的單一設定，不影響 profiles 列表
    if (saved) {
      try {
        const settings = JSON.parse(saved);
        work = settings.work ?? 30;
        rest = settings.rest ?? 10;
        rounds = settings.rounds ?? 5;
        initialDelay = settings.initialDelay ?? 5;
        volume = settings.volume ?? 50;
        isMuted = settings.isMuted ?? false;
      } catch (e) {
        console.error("Failed to parse saved HIIT settings", e);
      }
    }
    loaded = true;
    document.addEventListener('visibilitychange', handleVisibilityChange);
  });

  // Automatically save settings whenever they change
  // 這裡只儲存上次使用的單一設定，不影響 profiles 列表
  $: if (loaded && typeof localStorage !== 'undefined') {
    localStorage.setItem('hiit_settings', JSON.stringify({ work, rest, rounds, initialDelay, volume, isMuted }));
  }

  // 執行狀態
  let status = 'IDLE'; // IDLE, PREPARING, WORK, REST, FINISHED
  let currentRound = 1;
  let timeLeft = 0;
  let totalPhaseDuration = 0; // 用於計算 1/3 與 2/3 的基準
  let timerInterval;

  // 音訊上下文
  let audioCtx;
  let wakeLock = null;
  let isWakeLockDesired = false;

  async function requestWakeLock() {
    if (typeof navigator !== 'undefined' && 'wakeLock' in navigator) {
      try {
        wakeLock = await navigator.wakeLock.request('screen');
        isWakeLockDesired = true;
      } catch (err) {
        console.error(`${err.name}, ${err.message}`);
      }
    }
  }

  function releaseWakeLock() {
    isWakeLockDesired = false;
    if (wakeLock !== null) {
      wakeLock.release();
      wakeLock = null;
    }
  }

  async function handleVisibilityChange() {
    if (isWakeLockDesired && document.visibilityState === 'visible') {
      await requestWakeLock();
    }
  }

  // 合成音效函數
  function beep(freq = 440, duration = 0.1, repeats = 1) {
    if (typeof window === 'undefined' || isMuted || volume === 0) return;
    
    if (!audioCtx) {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    }
    
    if (audioCtx.state === 'suspended') {
      audioCtx.resume();
    }

    const maxGain = 1.0; // 加大最大增益，讓音量更有力
    const currentGain = (volume / 100) * maxGain;

    const now = audioCtx.currentTime;
    for (let i = 0; i < repeats; i++) {
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      
      osc.type = 'sine';
      osc.frequency.setValueAtTime(freq, now + i * 0.2);
      
      gain.gain.setValueAtTime(currentGain, now + i * 0.2);
      gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.2 + duration);
      
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      
      osc.start(now + i * 0.2);
      osc.stop(now + i * 0.2 + duration);
    }
  }

  const i18n = {
    zh: {
      title: "HIIT 間歇訓練",
      work: "訓練時間",
      rest: "休息時間",
      rounds: "總回合數",
      delay: "準備時間",
      start: "開始訓練",
      reset: "重設",
      preparing: "準備開始",
      working: "訓練中！",
      resting: "休息時間",
      finished: "訓練完成",
      round: "回合",
      sec: "秒",
      saveProfile: "儲存為設定檔",
      updateProfile: "更新現有設定檔",
      profileNamePlaceholder: "設定檔名稱",
      volume: "音量",
    },
    en: {
      title: "HIIT TIMER",
      work: "Work Time",
      rest: "Rest Time",
      rounds: "Total Rounds",
      delay: "Initial Delay",
      start: "Start Workout",
      reset: "Reset",
      preparing: "Preparing",
      working: "WORK!",
      resting: "REST",
      finished: "FINISHED",
      round: "Round",
      sec: "s",
      saveProfile: "Save as Profile",
      updateProfile: "Update Profile",
      profileNamePlaceholder: "Profile Name",
      volume: "Volume",
    }
  };

  function startTimer() {
    if (audioCtx?.state === 'suspended') audioCtx.resume();
    requestWakeLock();
    currentRound = 1;
    if (initialDelay > 0) {
      status = 'PREPARING';
      timeLeft = initialDelay;
      totalPhaseDuration = initialDelay;
    } else {
      status = 'WORK';
      timeLeft = work;
      totalPhaseDuration = work;
    }
    if (status === 'WORK') {
      beep(800, 0.15, 3); // 進入訓練：拳擊連響鈴聲
    } else {
      beep(660, 0.15, 1); // 進入準備期：普通嗶聲
    }
    runTick();
  }

  function runTick() {
    clearInterval(timerInterval);
    timerInterval = setInterval(() => {
      if (timeLeft > 1) {
        timeLeft -= 1;

        // 判斷音效觸發
        if (timeLeft <= 10) {
          // 最後 10 秒每秒嗶一聲 (高音、急促)
          beep(880, 0.05, 1);
        } else if (timeLeft === Math.floor(totalPhaseDuration / 2)) {
          beep(440, 0.1, 2); // 時間過一半時嗶二聲
        }
      } else {
        handlePhaseTransition();
      }
    }, 1000);
  }

  function handlePhaseTransition() {
    if (status === 'PREPARING') {
      status = 'WORK';
      timeLeft = work;
      totalPhaseDuration = work;
    } else if (status === 'WORK') {
      if (currentRound < rounds) {
        status = 'REST';
        timeLeft = rest;
        totalPhaseDuration = rest;
      } else {
        status = 'FINISHED';
        clearInterval(timerInterval);
      }
    } else if (status === 'REST') {
      currentRound += 1;
      status = 'WORK';
      timeLeft = work;
      totalPhaseDuration = work;
    }

    if (status === 'FINISHED') {
      beep(800, 0.15, 3); // 訓練完成：拳擊連響鈴聲
      releaseWakeLock();
    } else if (status === 'WORK') {
      beep(800, 0.15, 3); // 進入訓練：拳擊連響鈴聲
    } else if (status === 'REST') {
      beep(600, 0.7, 1);  // 進入休息：單次長鈴聲 (代表該回合訓練結束)
    } else {
      beep(660, 0.15, 1);
    }
  }

  function resetTimer() {
    clearInterval(timerInterval);
    releaseWakeLock();
    status = 'IDLE';
    currentRound = 1;
    timeLeft = 0;
  }

  onDestroy(() => {
    clearInterval(timerInterval);
    releaseWakeLock();
    if (typeof document !== 'undefined') {
      document.removeEventListener('visibilitychange', handleVisibilityChange);
    }
  });

  function saveCurrentProfile() {
    const result = addProfile(newProfileName, { work, rest, rounds, initialDelay });
    
    feedbackMessage = result.success ? result.message : result.error;
    feedbackType = result.success ? 'success' : 'error';

    if (result.success) {
      newProfileName = '';
    }

    // 3 秒後自動消失
    setTimeout(() => { feedbackMessage = ''; }, 3000);
  }

  // 檢查輸入名稱是否已存在於 profiles 中
  $: isExistingProfile = profiles.some(p => p.name === newProfileName.trim()) && newProfileName.trim() !== '';

  // 靜音切換邏輯
  function toggleMute() {
    if (isMuted || volume === 0) {
      isMuted = false;
      volume = prevVolume > 0 ? prevVolume : 50;
    } else {
      prevVolume = volume;
      isMuted = true;
      volume = 0;
    }
  }

  // 當拖動滑桿大於 0 時自動解除靜音標記
  $: if (volume > 0 && isMuted) {
    isMuted = false;
  }

  $: progressPercent = totalPhaseDuration > 0 ? (timeLeft / totalPhaseDuration) * 100 : 0;


  $: statusColor = {
    'PREPARING': 'var(--text-color)',
    'WORK': '#ef4444',
    'REST': '#3b82f6',
    'FINISHED': '#10b981'
  }[status] || 'var(--text-color)';
</script>

<section class="card-wrapper">
  <h3 class:active-title={status !== 'IDLE' && status !== 'FINISHED'}>
    {#if status === 'IDLE' || status === 'FINISHED'}
      {i18n[lang].title}
    {:else}
      {i18n[lang].round} {currentRound} / {rounds}
    {/if}
  </h3>

  {#if status === 'IDLE' || status === 'FINISHED'}
    <div class="settings-grid">
      <div class="input-item">
        <div class="label-row">
          <label>{i18n[lang].work}</label>
          <div class="number-input-wrapper">
            <input type="number" bind:value={work} min="1">
            <span class="unit">{i18n[lang].sec}</span>
          </div>
        </div>
        <input type="range" bind:value={work} min="5" max="300" step="5">
      </div>
      <div class="input-item">
        <div class="label-row">
          <label>{i18n[lang].rest}</label>
          <div class="number-input-wrapper">
            <input type="number" bind:value={rest} min="0">
            <span class="unit">{i18n[lang].sec}</span>
          </div>
        </div>
        <input type="range" bind:value={rest} min="0" max="180" step="5">
      </div>
      <div class="input-item">
        <div class="label-row">
          <label>{i18n[lang].rounds}</label>
          <input type="number" bind:value={rounds} min="1">
        </div>
        <input type="range" bind:value={rounds} min="1" max="50" step="1">
      </div>
      <div class="input-item">
        <div class="label-row">
          <label>{i18n[lang].delay}</label>
          <div class="number-input-wrapper">
            <input type="number" bind:value={initialDelay} min="0">
            <span class="unit">{i18n[lang].sec}</span>
          </div>
        </div>
        <input type="range" bind:value={initialDelay} min="0" max="60" step="1">
      </div>
    </div>

    {#if status === 'FINISHED'}
      <div class="finish-msg">{i18n[lang].finished}！✨</div>
    {/if}

    <button class="start-btn" on:click={startTimer}>
      {i18n[lang].start}
    </button>

    {#if feedbackMessage}
      <div class="feedback-msg" class:error={feedbackType === 'error'}>
        {feedbackMessage}
      </div>
    {/if}
    <div class="save-profile-section">
      <input 
        type="text" 
        bind:value={newProfileName} 
        placeholder={i18n[lang].profileNamePlaceholder} 
        class="profile-name-input"
      >
      <button class="save-profile-btn" on:click={saveCurrentProfile}>
        {isExistingProfile ? i18n[lang].updateProfile : i18n[lang].saveProfile}
      </button>
    </div>
  {:else}
    <div class="active-timer">
      <div class="status-text" style="color: {statusColor}">
        {status === 'PREPARING' ? i18n[lang].preparing : 
         status === 'WORK' ? i18n[lang].working : i18n[lang].resting}
      </div>

      <div class="progress-container">
        <div class="progress-bar" style="width: {progressPercent}%; background-color: {statusColor}"></div>
      </div>

      <div class="timer-display" style="color: {statusColor}">
        {timeLeft}
      </div>

      <button class="reset-btn" on:click={resetTimer}>
        {i18n[lang].reset}
      </button>
    </div>
  {/if}

  <div class="volume-control-bottom">
    <div class="label-row">
      <label>{i18n[lang].volume} {isMuted || volume === 0 ? '0%' : `${volume}%`}</label>
      <button class="mute-toggle" on:click={toggleMute} title="Mute/Unmute">
        {#if isMuted || volume === 0}
          <!-- Mute Icon -->
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 5L6 9H2v6h4l5 4V5z"></path><line x1="23" y1="9" x2="17" y2="15"></line><line x1="17" y1="9" x2="23" y2="15"></line></svg>
        {:else}
          <!-- Volume Icon -->
          <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 5L6 9H2v6h4l5 4V5z"></path><path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path><path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path></svg>
        {/if}
      </button>
    </div>
    <input type="range" bind:value={volume} min="0" max="100" step="1">
  </div>
</section>

<style>
  .card-wrapper {
    background: var(--bg-color);
    padding: 1.5rem;
    border: 1px solid var(--border-color);
    border-radius: 0;
  }

  h3 { 
    margin-top: 0; 
    color: var(--text-color); 
    font-size: 0.8rem; 
    letter-spacing: 0.2em; 
    text-transform: uppercase; 
    text-align: center;
    margin-bottom: 1.5rem;
  }

  h3.active-title {
    font-size: 3rem;
    letter-spacing: 0.1em;
  }

  .settings-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    margin-bottom: 2rem;
  }

  .input-item {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .input-item label {
    font-size: 0.75rem;
    color: var(--text-color);
    opacity: 0.6;
  }

  .label-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .number-input-wrapper {
    display: flex;
    align-items: center;
    gap: 0.25rem;
  }

  .unit {
    font-size: 0.75rem;
    opacity: 0.6;
  }

  input[type="number"] {
    width: 45px;
    background: transparent;
    border: none;
    border-bottom: 1px solid var(--border-color);
    color: var(--text-color);
    text-align: right;
    font-family: inherit;
    font-size: 0.9rem;
    padding: 2px;
  }

  input[type="range"] {
    -webkit-appearance: none;
    width: 100%;
    background: transparent;
    cursor: pointer;
  }

  input[type="range"]::-webkit-slider-runnable-track {
    width: 100%;
    height: 2px;
    background: var(--border-color);
  }

  input[type="range"]::-webkit-slider-thumb {
    -webkit-appearance: none;
    height: 16px;
    width: 16px;
    border-radius: 50%;
    background: var(--text-color);
    margin-top: -7px;
  }

  .start-btn { 
    width: 100%; 
    background: var(--text-color); 
    color: var(--bg-color); 
    border: 1px solid var(--text-color); 
    padding: 1rem; 
    font-weight: bold; 
    cursor: pointer; 
    letter-spacing: 0.1em;
  }

  .start-btn:hover { background: transparent; color: var(--text-color); }

  .active-timer { text-align: center; }
  
  .status-text { font-size: 1.2rem; font-weight: bold; margin-bottom: 1rem; letter-spacing: 0.1em; }

  .progress-container {
    width: 100%;
    height: 4px;
    background: var(--border-color);
    margin-bottom: 1.5rem;
    overflow: hidden;
  }

  .progress-bar {
    height: 100%;
    transition: width 1s linear;
  }

  .timer-display { 
    font-size: 5rem; 
    font-family: 'Courier New', monospace; 
    font-weight: 200; 
    margin: 1rem 0;
  }

  .reset-btn {
    background: transparent;
    border: none;
    color: var(--text-color);
    opacity: 0.4;
    text-decoration: underline;
    cursor: pointer;
    font-size: 0.8rem;
  }
  .reset-btn:hover { opacity: 1; }

  .finish-msg {
    text-align: center;
    color: #10b981;
    font-weight: bold;
    margin-bottom: 1rem;
  }

  .feedback-msg {
    text-align: center;
    font-size: 0.8rem;
    margin-top: 1rem;
    color: #10b981;
    font-weight: bold;
    animation: fadeIn 0.3s ease;
  }
  .feedback-msg.error { color: #ef4444; }

  .save-profile-section {
    margin-top: 0.5rem;
    display: flex;
    gap: 0.5rem;
    align-items: center;
  }

  .profile-name-input {
    flex-grow: 1;
    padding: 0.75rem;
    border: 1px solid var(--border-color);
    background: transparent;
    color: var(--text-color);
  }

  .save-profile-btn {
    padding: 0.75rem 1rem;
    font-size: 0.8rem;
  }

  .mute-toggle {
    background: transparent;
    border: none;
    color: var(--text-color);
    cursor: pointer;
    padding: 0;
    display: flex;
    align-items: center;
    opacity: 0.8;
  }
  .mute-toggle:hover { opacity: 1; }

  .volume-control-bottom {
    margin-top: 2rem;
    padding-top: 1rem;
    border-top: 1px dashed var(--border-color);
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .volume-control-bottom label {
    font-size: 0.75rem;
    color: var(--text-color);
    opacity: 0.6;
  }

  @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }
</style>