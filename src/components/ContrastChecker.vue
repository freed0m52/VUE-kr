<template>
  <div class="contrast-checker">
    <h3 class="section-title">🔍 Проверка контрастности WCAG</h3>
    
    <div class="contrast-controls">
      <div class="color-pickers">
        <div class="color-picker">
          <label>Фоновый цвет:</label>
          <input type="color" v-model="backgroundColor" class="color-input">
          <span class="color-value">{{ backgroundColor }}</span>
        </div>
        
        <div class="color-picker">
          <label>Цвет текста:</label>
          <input type="color" v-model="foregroundColor" class="color-input">
          <span class="color-value">{{ foregroundColor }}</span>
        </div>
      </div>
      
      <button @click="swapColors" class="swap-btn" title="Поменять цвета местами">
        🔄
      </button>
    </div>
    
    <div class="contrast-results">
      <div class="contrast-ratio">
        <div class="ratio-value">{{ contrastRatio.toFixed(2) }}:1</div>
        <div class="ratio-label">Коэффициент контрастности</div>
      </div>
      
      <div class="wcag-compliance">
        <div 
          v-for="level in wcagLevels" 
          :key="level.name"
          class="compliance-level"
          :class="{
            'passed': level.passed,
            'failed': !level.passed
          }"
        >
          <span class="level-name">{{ level.name }}</span>
          <span class="level-status">{{ level.passed ? '✅' : '❌' }}</span>
          <span class="level-desc">{{ level.description }}</span>
        </div>
      </div>
    </div>
    
    <div class="contrast-preview">
      <div 
        class="preview-area"
        :style="{
          backgroundColor: backgroundColor,
          color: foregroundColor
        }"
      >
        <div class="preview-content">
          <h4 :style="{ color: foregroundColor }">
            Пример заголовка H4
          </h4>
          <p :style="{ color: foregroundColor }">
            Это пример текста с выбранным сочетанием цветов. 
            Проверьте читаемость текста на выбранном фоне.
          </p>
          <div class="preview-buttons">
            <button 
              class="preview-btn"
              :style="{
                backgroundColor: foregroundColor,
                color: backgroundColor,
                border: `2px solid ${foregroundColor}`
              }"
            >
              Пример кнопки
            </button>
            <button 
              class="preview-btn outline"
              :style="{
                color: foregroundColor,
                border: `2px solid ${foregroundColor}`
              }"
            >
              Контурная кнопка
            </button>
          </div>
        </div>
      </div>
      
      <div class="accessibility-tips">
        <h4>💡 Советы по доступности:</h4>
        <ul>
          <li v-if="contrastRatio >= 7">
            Отличный контраст! Подходит для основного текста.
          </li>
          <li v-else-if="contrastRatio >= 4.5">
            Хороший контраст. Подходит для основного текста.
          </li>
          <li v-else-if="contrastRatio >= 3">
            Минимальный контраст. Подходит только для крупного текста.
          </li>
          <li v-else>
            ❌ Контраст недостаточен для доступности.
          </li>
          <li>Для пользователей с нарушением зрения требуется коэффициент ≥ 7.</li>
          <li>Логотипы и декоративные элементы могут не соответствовать требованиям WCAG.</li>
        </ul>
      </div>
    </div>
    
    <div class="contrast-examples">
      <h4>🎨 Примеры хороших сочетаний:</h4>
      <div class="examples-grid">
        <div 
          v-for="example in goodExamples"
          :key="example.id"
          class="example-item"
          :style="{
            backgroundColor: example.bg,
            color: example.fg
          }"
          @click="applyExample(example)"
        >
          <div class="example-text">
            Текст примера
          </div>
          <div class="example-info">
            {{ example.ratio.toFixed(2) }}:1
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch } from 'vue'

export default {
  name: 'ContrastChecker',
  
  props: {
    paletteColors: {
      type: Array,
      default: () => []
    }
  },
  
  setup(props) {
    // Реактивные переменные
    const backgroundColor = ref('#ffffff')
    const foregroundColor = ref('#000000')
    
    // Примеры хороших сочетаний
    const goodExamples = ref([
      { id: 1, bg: '#ffffff', fg: '#000000', ratio: 21 },
      { id: 2, bg: '#000000', fg: '#ffffff', ratio: 21 },
      { id: 3, bg: '#2d3748', fg: '#e2e8f0', ratio: 8.5 },
      { id: 4, bg: '#1a365d', fg: '#90cdf4', ratio: 6.2 },
      { id: 5, bg: '#276749', fg: '#c6f6d5', ratio: 7.1 },
      { id: 6, bg: '#9b2c2c', fg: '#fed7d7', ratio: 5.8 }
    ])
    
    // Расчет относительной яркости (для WCAG)
    const getLuminance = (hex) => {
      const rgb = hex.replace('#', '').match(/.{2}/g)
      const [r, g, b] = rgb.map(value => {
        const normalized = parseInt(value, 16) / 255
        return normalized <= 0.03928 
          ? normalized / 12.92 
          : Math.pow((normalized + 0.055) / 1.055, 2.4)
      })
      
      return 0.2126 * r + 0.7152 * g + 0.0722 * b
    }
    
    // Расчет коэффициента контрастности
    const contrastRatio = computed(() => {
      const l1 = getLuminance(backgroundColor.value)
      const l2 = getLuminance(foregroundColor.value)
      const lighter = Math.max(l1, l2)
      const darker = Math.min(l1, l2)
      
      return (lighter + 0.05) / (darker + 0.05)
    })
    
    // Проверка соответствия уровням WCAG
    const wcagLevels = computed(() => [
      {
        name: 'WCAG AAA (нормальный текст)',
        description: 'Требует коэффициент ≥ 7',
        passed: contrastRatio.value >= 7
      },
      {
        name: 'WCAG AA (нормальный текст)',
        description: 'Требует коэффициент ≥ 4.5',
        passed: contrastRatio.value >= 4.5
      },
      {
        name: 'WCAG AAA (крупный текст)',
        description: 'Требует коэффициент ≥ 4.5',
        passed: contrastRatio.value >= 4.5
      },
      {
        name: 'WCAG AA (крупный текст)',
        description: 'Требует коэффициент ≥ 3',
        passed: contrastRatio.value >= 3
      }
    ])
    
    // Методы
    const swapColors = () => {
      const temp = backgroundColor.value
      backgroundColor.value = foregroundColor.value
      foregroundColor.value = temp
    }
    
    const applyExample = (example) => {
      backgroundColor.value = example.bg
      foregroundColor.value = example.fg
    }
    
    // Автоматически использовать цвета из палитры, если они есть
    watch(() => props.paletteColors, (colors) => {
      if (colors.length >= 2) {
        backgroundColor.value = colors[0].hex
        foregroundColor.value = colors[1].hex
      }
    }, { immediate: true })
    
    return {
      backgroundColor,
      foregroundColor,
      goodExamples,
      contrastRatio,
      wcagLevels,
      swapColors,
      applyExample
    }
  }
}
</script>

<style scoped>
.contrast-checker {
  background: #f8f9fa;
  border-radius: 12px;
  padding: 25px;
  margin: 20px 0;
}

.section-title {
  margin-bottom: 25px;
  color: #2d3748;
  font-size: 1.4rem;
}

.contrast-controls {
  display: flex;
  align-items: flex-end;
  gap: 20px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.color-pickers {
  display: flex;
  gap: 20px;
  flex: 1;
  flex-wrap: wrap;
}

.color-picker {
  flex: 1;
  min-width: 200px;
}

.color-picker label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #4a5568;
}

.color-input {
  width: 60px;
  height: 60px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  margin-right: 10px;
  vertical-align: middle;
}

.color-value {
  font-family: 'Courier New', monospace;
  font-size: 14px;
  color: #4a5568;
  vertical-align: middle;
}

.swap-btn {
  width: 50px;
  height: 50px;
  border: 2px solid #e2e8f0;
  background: white;
  border-radius: 50%;
  cursor: pointer;
  font-size: 20px;
  transition: all 0.3s ease;
}

.swap-btn:hover {
  background: #f7fafc;
  border-color: #cbd5e0;
  transform: rotate(180deg);
}

.contrast-results {
  display: flex;
  gap: 30px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.contrast-ratio {
  background: white;
  padding: 25px;
  border-radius: 10px;
  text-align: center;
  flex: 1;
  min-width: 200px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
}

.ratio-value {
  font-size: 2.5rem;
  font-weight: bold;
  color: #2d3748;
  margin-bottom: 8px;
}

.ratio-label {
  color: #718096;
  font-size: 14px;
}

.wcag-compliance {
  flex: 2;
  min-width: 300px;
}

.compliance-level {
  display: flex;
  align-items: center;
  padding: 12px 15px;
  margin-bottom: 10px;
  border-radius: 8px;
  background: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.compliance-level.passed {
  border-left: 4px solid #48bb78;
}

.compliance-level.failed {
  border-left: 4px solid #f56565;
}

.level-name {
  flex: 2;
  font-weight: 600;
  color: #2d3748;
}

.level-status {
  flex: 0 0 30px;
  text-align: center;
  font-size: 18px;
}

.level-desc {
  flex: 3;
  font-size: 14px;
  color: #718096;
}

.contrast-preview {
  display: flex;
  gap: 30px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.preview-area {
  flex: 2;
  min-width: 300px;
  border-radius: 12px;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.preview-content h4 {
  margin-bottom: 15px;
  font-size: 1.5rem;
}

.preview-content p {
  line-height: 1.6;
  margin-bottom: 20px;
  font-size: 16px;
}

.preview-buttons {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.preview-btn {
  padding: 10px 20px;
  border-radius: 25px;
  cursor: pointer;
  font-weight: 600;
  font-size: 14px;
  transition: all 0.3s ease;
}

.preview-btn:hover {
  opacity: 0.9;
  transform: translateY(-2px);
}

.preview-btn.outline {
  background: transparent;
}

.accessibility-tips {
  flex: 1;
  min-width: 250px;
  background: white;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
}

.accessibility-tips h4 {
  margin-bottom: 15px;
  color: #2d3748;
}

.accessibility-tips ul {
  list-style-type: none;
  padding: 0;
}

.accessibility-tips li {
  margin-bottom: 10px;
  padding-left: 20px;
  position: relative;
  color: #4a5568;
  line-height: 1.5;
}

.accessibility-tips li:before {
  content: "•";
  position: absolute;
  left: 0;
  color: #667eea;
}

.contrast-examples {
  background: white;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
}

.contrast-examples h4 {
  margin-bottom: 20px;
  color: #2d3748;
}

.examples-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 15px;
}

.example-item {
  height: 100px;
  border-radius: 8px;
  padding: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.example-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.15);
}

.example-text {
  font-weight: 600;
}

.example-info {
  font-size: 12px;
  opacity: 0.8;
  text-align: right;
}

/* Адаптивность */
@media (max-width: 768px) {
  .contrast-controls,
  .contrast-results,
  .contrast-preview {
    flex-direction: column;
  }
  
  .color-pickers {
    flex-direction: column;
  }
  
  .color-picker {
    min-width: 100%;
  }
  
  .examples-grid {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  }
}
</style>