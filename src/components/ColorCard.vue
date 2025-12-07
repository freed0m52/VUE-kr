<template>
  <div 
    class="color-card"
    :style="{ backgroundColor: color.hex }"
    @click="$emit('select', color)"
  >
    <div class="color-info" :class="{ 'dark-text': isDark }">
      <div class="hex-value">{{ color.hex }}</div>
      <div class="color-name">{{ color.name }}</div>
      <div v-if="color.locked" class="locked-indicator">🔒</div>
      <div class="color-stats">
        <span v-if="showHsl">HSL: {{ color.hsl.h }}°, {{ color.hsl.s }}%, {{ color.hsl.l }}%</span>
        <span v-if="showWcag" class="wcag-badge" :class="color.wcag?.class">
          {{ color.wcag?.text }}
        </span>
      </div>
    </div>
    
    <div class="color-actions">
      <button @click.stop="$emit('lock', color)" class="action-btn" :title="color.locked ? 'Разблокировать' : 'Заблокировать'">
        {{ color.locked ? '🔓' : '🔒' }}
      </button>
      <button @click.stop="$emit('copy', color)" class="action-btn" title="Копировать HEX">
        📋
      </button>
      <button @click.stop="$emit('delete', color)" class="action-btn" title="Удалить">
        🗑️
      </button>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'ColorCard',
  
  props: {
    color: {
      type: Object,
      required: true
    },
    showHsl: {
      type: Boolean,
      default: false
    },
    showWcag: {
      type: Boolean,
      default: true
    }
  },
  
  emits: ['select', 'lock', 'copy', 'delete'],
  
  setup(props) {
    // Определяем, темный ли цвет для выбора цвета текста
    const isDark = computed(() => {
      const hex = props.color.hex.replace('#', '')
      const r = parseInt(hex.substr(0, 2), 16)
      const g = parseInt(hex.substr(2, 2), 16)
      const b = parseInt(hex.substr(4, 2), 16)
      const brightness = (r * 299 + g * 587 + b * 114) / 1000
      return brightness < 128
    })
    
    return {
      isDark
    }
  }
}
</script>

<style scoped>
.color-card {
  width: 200px;
  height: 200px;
  border-radius: 12px;
  position: relative;
  overflow: hidden;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 15px;
}

.color-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
}

.color-info {
  background: rgba(255, 255, 255, 0.9);
  padding: 12px;
  border-radius: 8px;
  backdrop-filter: blur(10px);
}

.color-info.dark-text {
  background: rgba(0, 0, 0, 0.85);
  color: white;
}

.hex-value {
  font-family: 'Courier New', monospace;
  font-weight: bold;
  font-size: 16px;
  margin-bottom: 5px;
}

.color-name {
  font-style: italic;
  font-size: 14px;
  margin-bottom: 8px;
  color: inherit;
}

.locked-indicator {
  position: absolute;
  top: 15px;
  right: 15px;
  font-size: 20px;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 50%;
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.color-info.dark-text .locked-indicator {
  background: rgba(0, 0, 0, 0.85);
  color: white;
}

.color-stats {
  font-size: 12px;
  margin-top: 8px;
}

.wcag-badge {
  display: inline-block;
  padding: 2px 6px;
  border-radius: 10px;
  font-size: 10px;
  font-weight: bold;
  margin-top: 5px;
}

.wcag-badge.aaa {
  background: #4caf50;
  color: white;
}

.wcag-badge.aa {
  background: #ff9800;
  color: white;
}

.wcag-badge.aa-large {
  background: #2196f3;
  color: white;
}

.wcag-badge.fail {
  background: #f44336;
  color: white;
}

.color-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.color-card:hover .color-actions {
  opacity: 1;
}

.action-btn {
  background: rgba(255, 255, 255, 0.9);
  border: none;
  border-radius: 50%;
  width: 36px;
  height: 36px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
  transition: all 0.3s ease;
}

.action-btn:hover {
  background: white;
  transform: scale(1.1);
}

.color-info.dark-text ~ .color-actions .action-btn {
  background: rgba(0, 0, 0, 0.85);
  color: white;
}

.color-info.dark-text ~ .color-actions .action-btn:hover {
  background: rgba(0, 0, 0, 1);
}
</style>