        <h3>Choose Accent Color</h3>
        <div class="color-grid">
          <button
            v-for="color in accentColors"
            :key="color"
            class="color-option"
            :style="{ backgroundColor: color }"
            @click="changeAccentColor(color)"
          ></button>
        </div>
        <button class="close-dialog" @click="showColorPicker = false">Cancel</button>
      </div>
    </div>
 
<template>
  <div class="modal-overlay" @click.self="close">
    <div class="modal-content prefs-modal">
      <button class="modal-close" @click="close" :title="t('actions.close')">
        <span class="material-symbols-rounded">close</span>
      </button>`
      <div class="prefs-header">
        <div class="about-text">
          <h1 class="about-title">
            Preferences
          </h1>
        </div>
      </div>

      <h2>Keybindings</h2>
        <div>
        </div>
// TODO: add keybind selection method
    </div>
  </div>
</template>

<script setup lang="ts">
const emit = defineEmits<{
  close: []
}>();

const { t } = useLocalization();


// Play/Stop all on user defined key

let playKey = 'Space'
let stopKey = 'Esc'
let panicKey = 'F2'

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === ref(playKey)) {
    e.preventDefault();
    if (selectedItem.value && selectedItem.value.type === 'audio') {        // Should I change to make work for any cue?
      const { playCue } = useAudioEngine();                                 // TODO Test later
      playCue(selectedItem.value as any);
    }
  }
};

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === stopKey()) {
    e.preventDefault();
//    const { stopAllCues } = useAudioEngine();         TODO See if this breaks it
    stopAllCues();
    }
  }
};

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === panicKey()) {
    e.preventDefault();
    const { panicStop } = useAudioEngine();
    panicStop();
    }
  }
};



// Get theme from app state
const theme = useState('theme', () => 'dark');
const isDark = computed(() => theme.value === 'dark');

const close = () => {
  emit('close');
};

// Close on Escape key
onMounted(() => {
  const handleEscape = (e: KeyboardEvent) => {
    if (e.key === 'Escape') {
      close();
    }
  };
  window.addEventListener('keydown', handleEscape);
  onUnmounted(() => {
    window.removeEventListener('keydown', handleEscape);
  });
});
</script>

<style scoped lang="scss">
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10000;
  backdrop-filter: blur(4px);
}

.modal-content {
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--border-radius-lg);
  padding: var(--spacing-xxl);
  max-width: 1000px;
  width: 90%;
  position: relative;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.5);
}

.modal-close {
  position: absolute;
  top: var(--spacing-md);
  right: var(--spacing-md);
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background-color: var(--color-background);
  border: 1px solid var(--color-border);
  color: var(--color-text-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all var(--transition-fast);
  
  &:hover {
    background-color: var(--color-danger);
    border-color: var(--color-danger);
    color: white;
  }
}

.prefs-header {
  display: flex;
  align-items: center;
  gap: var(--spacing-lg);
  margin-bottom: var(--spacing-xl);
  padding-bottom: var(--spacing-xl);
  border-bottom: 1px solid var(--color-border);
}

.about-text {
  flex: 1;
  min-width: 0;
}

.about-title {
  font-size: 36px;
  font-weight: 600;
  margin: 0 0 var(--spacing-xs) 0;
  color: var(--color-text-primary);
  letter-spacing: -1px;
  line-height: 1;
  display: flex;
  align-items: baseline;
  gap: var(--spacing-sm);
  flex-wrap: wrap;
}

</style>
