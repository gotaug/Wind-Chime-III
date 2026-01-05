<script>
  import { onMount, onDestroy } from 'svelte';

  let isPlaying = $state(false);
  let audioContext = $state(null);
  let schedulerInterval = $state(null);

  // Pentatonic scale frequencies (pleasant windchime sounds)
  const pentatonicNotes = [
    261.63, // C4
    293.66, // D4
    329.63, // E4
    392.00, // G4
    440.00, // A4
    523.25, // C5
    587.33, // D5
    659.25, // E5
    783.99, // G5
    880.00, // A5
  ];

  function createChimeSound(frequency) {
    if (!audioContext) return;

    const oscillator = audioContext.createOscillator();
    const gainNode = audioContext.createGain();
    const panNode = audioContext.createStereoPanner();

    // Random stereo position
    panNode.pan.value = Math.random() * 2 - 1;

    // Use sine wave for pure bell-like tone
    oscillator.type = 'sine';
    oscillator.frequency.value = frequency;

    // Add slight detune for more natural sound
    oscillator.detune.value = Math.random() * 10 - 5;

    // Connect: oscillator -> gain -> pan -> output
    oscillator.connect(gainNode);
    gainNode.connect(panNode);
    panNode.connect(audioContext.destination);

    // Envelope: quick attack, slow decay (like a real chime)
    const now = audioContext.currentTime;
    gainNode.gain.setValueAtTime(0, now);
    gainNode.gain.linearRampToValueAtTime(0.3, now + 0.01);
    gainNode.gain.exponentialRampToValueAtTime(0.001, now + 3);

    oscillator.start(now);
    oscillator.stop(now + 3);
  }

  function playRandomChime() {
    const randomNote = pentatonicNotes[Math.floor(Math.random() * pentatonicNotes.length)];
    createChimeSound(randomNote);
  }

  function scheduleNextChime() {
    if (!isPlaying) return;
    
    playRandomChime();
    
    // Random interval between 500ms and 3000ms
    const nextInterval = 500 + Math.random() * 2500;
    schedulerInterval = setTimeout(scheduleNextChime, nextInterval);
  }

  function togglePlay() {
    if (isPlaying) {
      // Stop
      isPlaying = false;
      if (schedulerInterval) {
        clearTimeout(schedulerInterval);
        schedulerInterval = null;
      }
    } else {
      // Start
      if (!audioContext) {
        audioContext = new (window.AudioContext || window.webkitAudioContext)();
      }
      isPlaying = true;
      scheduleNextChime();
    }
  }

  onDestroy(() => {
    if (schedulerInterval) {
      clearTimeout(schedulerInterval);
    }
    if (audioContext) {
      audioContext.close();
    }
  });
</script>

<main class="min-h-screen bg-base-200 flex flex-col items-center justify-center p-8">
  <div class="card bg-base-100 shadow-xl p-8 w-full max-w-md">
    <h1 class="text-3xl font-bold text-center mb-8">🎐 Wind Chime</h1>
    
    <div class="flex flex-col items-center gap-6">
      <button 
        class="btn btn-lg btn-circle {isPlaying ? 'btn-error' : 'btn-primary'}"
        onclick={togglePlay}
      >
        {#if isPlaying}
          <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="currentColor" viewBox="0 0 24 24">
            <rect x="6" y="4" width="4" height="16" />
            <rect x="14" y="4" width="4" height="16" />
          </svg>
        {:else}
          <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8" fill="currentColor" viewBox="0 0 24 24">
            <polygon points="5,3 19,12 5,21" />
          </svg>
        {/if}
      </button>
      
      <p class="text-lg">
        {isPlaying ? 'Playing... 🎵' : 'Press to start'}
      </p>
    </div>
  </div>
</main>
