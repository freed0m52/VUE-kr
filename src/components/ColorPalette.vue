<template>
  <div class="color-palette-modern">
    <!-- Хедер с градиентом -->
    <header class="modern-header">
      <div class="header-content">
        <h1 class="title">
          🎨 Генератор цветовых палитр
        </h1>
        <p class="subtitle">Создавайте гармоничные цветовые схемы одним кликом</p>
      </div>
      <div class="header-decoration">
        <div class="deco-circle"></div>
        <div class="deco-circle"></div>
        <div class="deco-circle"></div>
      </div>
    </header>

    <!-- Основной контент -->
    <main class="modern-main">
      <!-- Левая панель - инструменты -->
      <aside class="tools-panel glass">
        <div class="tools-section">
          <h3 class="tools-title">⚙️ Настройки</h3>
          
          <div class="tool-group">
            <label class="tool-label">
              <span class="tool-icon">🎲</span>
              <span>Случайная палитра</span>
            </label>
            <button @click="generateRandomPalette" class="generate-btn">
              Сгенерировать
            </button>
          </div>
          
          <div class="tool-group">
            <label class="tool-label">
              <span class="tool-icon">🔢</span>
              <span>Количество цветов</span>
            </label>
            <div class="color-count-selector">
              <button 
                v-for="count in [3, 5, 7]" 
                :key="count"
                @click="colorCount = count"
                :class="{ active: colorCount === count }"
                class="count-btn"
              >
                {{ count }}
              </button>
            </div>
          </div>
          
          <div class="tool-group">
            <label class="tool-label">
              <span class="tool-icon">📐</span>
              <span>Формат отображения</span>
            </label>
            <div class="format-toggles">
              <button 
                @click="showHex = !showHex"
                :class="{ active: showHex }"
                class="format-btn"
              >
                HEX
              </button>
              <button 
                @click="showRgb = !showRgb"
                :class="{ active: showRgb }"
                class="format-btn"
              >
                RGB
              </button>
            </div>
          </div>
          
          <!-- УДАЛЕНО: Автосохранение -->
        </div>
        
        <div class="tools-section">
          <h3 class="tools-title">🚀 Быстрые действия</h3>
          <button @click="saveCurrentPalette" class="quick-btn save">
            💾 Сохранить палитру
          </button>
          <button @click="copyAllColors" class="quick-btn copy">
            📋 Копировать все
          </button>
          <button @click="resetPalette" class="quick-btn reset">
            🔄 Сбросить
          </button>
        </div>
      </aside>

      <!-- Центральная панель - палитра -->
      <div class="palette-panel">
        <div class="palette-header">
          <h2 class="palette-title">
            <span v-if="paletteName">{{ paletteName }}</span>
            <span v-else>Текущая палитра</span>
          </h2>
        </div>
        
        <!-- Отображение палитры -->
        <div class="palette-grid">
          <div 
            v-for="(color, index) in currentPalette" 
            :key="color.id || index"
            class="color-tile glass"
            @click="copyToClipboard(color)"
            @mouseenter="hoveredColor = color.hex"
            @mouseleave="hoveredColor = null"
          >
            <div class="color-square" :style="{ backgroundColor: color.hex }"></div>
            
            <div class="color-info">
              <div class="color-hex" v-if="showHex">
                {{ color.hex }}
                <span class="copy-hint">Кликните для копирования</span>
              </div>
              <div class="color-rgb" v-if="showRgb">
                rgb({{ color.rgb }})
              </div>
            </div>
            
            <div class="color-actions">
              <button 
                @click.stop="togglePin(index)"
                :class="{ pinned: color.pinned }"
                class="pin-btn"
                :title="color.pinned ? 'Открепить' : 'Закрепить'"
              >
                {{ color.pinned ? '📌' : '📍' }}
              </button>
            </div>
            
            <!-- Индикатор копирования -->
            <transition name="fade">
              <div v-if="copiedColor === color.hex" class="copy-notification">
                <div class="notification-content">
                  <span class="check-icon">✓</span>
                  Скопировано!
                </div>
              </div>
            </transition>
          </div>
        </div>
        
        <!-- Проверка контрастности (ИЗМЕНЕНО) -->
        <div class="contrast-checker-section glass">
          <h3>👁️ Проверка контрастности</h3>
          <p class="section-subtitle">Выберите цвета для проверки читаемости текста</p>
          
          <div class="contrast-controls">
            <div class="color-selection">
              <div class="color-selector">
                <label>Цвет фона:</label>
                <div class="color-picker-wrapper">
                  <input 
                    type="color" 
                    v-model="contrastBackground" 
                    class="color-input"
                  >
                  <span class="color-value">{{ contrastBackground }}</span>
                </div>
                <div class="color-suggestions">
                  <span 
                    v-for="color in currentPalette" 
                    :key="color.hex"
                    class="suggestion-color"
                    :style="{ backgroundColor: color.hex }"
                    @click="contrastBackground = color.hex"
                    :title="color.hex"
                  ></span>
                </div>
              </div>
              
              <div class="color-selector">
                <label>Цвет текста:</label>
                <div class="color-picker-wrapper">
                  <input 
                    type="color" 
                    v-model="contrastForeground" 
                    class="color-input"
                  >
                  <span class="color-value">{{ contrastForeground }}</span>
                </div>
                <div class="color-suggestions">
                  <span 
                    v-for="color in currentPalette" 
                    :key="color.hex"
                    class="suggestion-color"
                    :style="{ backgroundColor: color.hex }"
                    @click="contrastForeground = color.hex"
                    :title="color.hex"
                  ></span>
                </div>
              </div>
              
              <button @click="swapContrastColors" class="swap-btn" title="Поменять цвета местами">
                🔄
              </button>
            </div>
          </div>
          
          <div class="contrast-result" :style="{ backgroundColor: contrastBackground, color: contrastForeground }">
            <div class="result-content">
              <div class="contrast-ratio-display">
                <div class="ratio-value">{{ contrastRatio.toFixed(2) }}:1</div>
                <div class="ratio-label">Коэффициент контрастности</div>
              </div>
              
              <div class="wcag-compliance">
                <div class="compliance-level" :class="getContrastRating(contrastRatio).class">
                  <span class="level-name">{{ getContrastRating(contrastRatio).text }}</span>
                  <span class="level-status">{{ contrastRatio >= 4.5 ? '✅' : '❌' }}</span>
                </div>
              </div>
              
              <div class="contrast-preview">
                <h4>Заголовок H4</h4>
                <p>Это пример текста, который будет отображаться с выбранным сочетанием цветов. Проверьте, насколько хорошо читается текст.</p>
                <button class="preview-btn">Пример кнопки</button>
              </div>
            </div>
          </div>
          
          <div class="contrast-tips">
            <h4>💡 Рекомендации по контрастности:</h4>
            <ul>
              <li v-if="contrastRatio >= 7">Отличный контраст! Соответствует стандарту WCAG AAA.</li>
              <li v-else-if="contrastRatio >= 4.5">Хороший контраст. Соответствует стандарту WCAG AA.</li>
              <li v-else-if="contrastRatio >= 3">Минимальный контраст. Подходит только для крупного текста.</li>
              <li v-else>❌ Контраст недостаточен для доступности.</li>
              <li>Для нормального текста рекомендуется коэффициент ≥ 4.5</li>
              <li>Для крупного текста (18px+) достаточно ≥ 3</li>
            </ul>
          </div>
        </div>
        
        <!-- Превью палитры -->
        <div class="preview-section glass">
          <div class="preview-header">
            <h3>👁️ Превью палитры ({{ colorCount }} цветов)</h3>
            <div class="preview-toggle">
              <button 
                @click="previewMode = previewMode === 'light' ? 'dark' : 'light'"
                class="preview-mode-btn"
              >
                {{ previewMode === 'light' ? '🌙 Темная тема' : '☀️ Светлая тема' }}
              </button>
            </div>
          </div>
          
          <div class="preview-content" :class="previewMode">
            <div class="preview-ui">
              <!-- Используем все цвета для превью -->
              <div class="ui-header" :style="{ backgroundColor: currentPalette[0]?.hex }">
                <h4 :style="{ color: getContrastColor(currentPalette[0]?.hex) }">
                  Заголовок (Цвет 1)
                </h4>
              </div>
              
              <div class="ui-body">
                <button 
                  class="ui-button"
                  :style="{ 
                    backgroundColor: currentPalette[1]?.hex,
                    color: getContrastColor(currentPalette[1]?.hex)
                  }"
                >
                  Кнопка (Цвет 2)
                </button>
                
                <div 
                  class="ui-card"
                  :style="{ 
                    backgroundColor: currentPalette[2]?.hex,
                    color: getContrastColor(currentPalette[2]?.hex)
                  }"
                >
                  <h5>Карточка (Цвет 3)</h5>
                  <p>Пример использования цвета в UI элементах</p>
                </div>
                
                <div class="ui-badge" :style="{ backgroundColor: currentPalette[3]?.hex }">
                  <span :style="{ color: getContrastColor(currentPalette[3]?.hex) }">
                    Бейдж (Цвет 4)
                  </span>
                </div>

                <!-- Дополнительные элементы для 5-7 цветов -->
                <div class="ui-extra" v-if="colorCount > 4">
                  <div class="ui-line" :style="{ backgroundColor: currentPalette[4]?.hex }"
                    :title="currentPalette[4]?.hex || 'Цвет 5'"></div>
                  
                  <div class="ui-dot" :style="{ backgroundColor: currentPalette[5]?.hex }"
                    :title="currentPalette[5]?.hex || 'Цвет 6'"></div>
                  
                  <div class="ui-highlight" :style="{ backgroundColor: currentPalette[6]?.hex }"
                    v-if="colorCount > 6">
                    <span :style="{ color: getContrastColor(currentPalette[6]?.hex) }">
                      Акцент (Цвет 7)
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- Футер -->
    <footer class="modern-footer">
      <div class="footer-content">
        <div class="footer-info">
          <div class="footer-logo">
            <span class="logo-icon">🎨</span>
            <span class="logo-text">ColorGen</span>
          </div>
          <p class="footer-text">Vue 3 • Практика 27 • Контрольная работа №5</p>
        </div>
        
        <div class="footer-stats">
          <div class="stat-item">
            <span class="stat-value">{{ currentPalette.length }}</span>
            <span class="stat-label">Цветов</span>
          </div>
          <div class="stat-item">
            <span class="stat-value">{{ pinnedCount }}</span>
            <span class="stat-label">Закреплено</span>
          </div>
          <div class="stat-item">
            <span class="stat-value">{{ savedPalettesCount }}</span>
            <span class="stat-label">Сохранено</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'
import './ColorPalette.css'

export default {
  name: 'ColorPaletteModern',
  
  setup() {
    // Реактивные переменные
    const colorCount = ref(5)
    const currentPalette = ref([])
    const showHex = ref(true)
    const showRgb = ref(false)
    const copiedColor = ref(null)
    const previewMode = ref('light')
    const paletteName = ref('Моя палитра')
    const hoveredColor = ref(null)
    
    // Для проверки контрастности
    const contrastBackground = ref('#ffffff')
    const contrastForeground = ref('#000000')
    
    // Вычисляемые свойства
    const pinnedCount = computed(() => 
      currentPalette.value.filter(color => color.pinned).length
    )
    
    const savedPalettesCount = computed(() => {
      try {
        const saved = localStorage.getItem('colorPalettes')
        return saved ? JSON.parse(saved).length : 0
      } catch {
        return 0
      }
    })
    
    const contrastRatio = computed(() => {
      return calculateContrastRatio(contrastBackground.value, contrastForeground.value)
    })
    
    // Генерация случайного цвета
    const generateRandomColor = () => {
      return '#' + Math.floor(Math.random() * 16777215).toString(16).padStart(6, '0')
    }
    
    // Конвертация HEX в RGB
    const hexToRgb = (hex) => {
      const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex)
      return result ? 
        `${parseInt(result[1], 16)}, ${parseInt(result[2], 16)}, ${parseInt(result[3], 16)}` 
        : '0, 0, 0'
    }
    
    // Генерация палитры с учетом закрепленных цветов
    const generateRandomPalette = () => {
      const pinnedColors = currentPalette.value.filter(color => color.pinned)
      const newColors = [...pinnedColors]
      
      const colorsToGenerate = colorCount.value - pinnedColors.length
      for (let i = 0; i < colorsToGenerate; i++) {
        const hex = generateRandomColor()
        newColors.push({
          hex,
          rgb: hexToRgb(hex),
          pinned: false,
          id: Date.now() + i
        })
      }
      
      currentPalette.value = newColors
      
      // Устанавливаем первые два цвета для проверки контрастности
      if (newColors.length >= 2) {
        contrastBackground.value = newColors[0].hex
        contrastForeground.value = newColors[1].hex
      }
      
      // Сохраняем автоматически
      saveToLocalStorage()
    }
    
    // Закрепление/открепление цвета
    const togglePin = (index) => {
      currentPalette.value[index].pinned = !currentPalette.value[index].pinned
      saveToLocalStorage()
    }
    
    // Сохранение текущей палитры
    const saveCurrentPalette = () => {
      if (currentPalette.value.length === 0) {
        alert('❌ Нет цветов для сохранения')
        return
      }
      
      const name = prompt('Введите название палитры:', `Палитра ${new Date().toLocaleDateString()}`)
      if (name && name.trim()) {
        const palette = {
          id: Date.now(),
          name: name.trim(),
          colors: [...currentPalette.value],
          date: new Date().toLocaleDateString('ru-RU'),
          tags: [`${colorCount.value} цветов`],
          favorite: false,
          createdAt: new Date().toISOString()
        }
        
        // Получаем сохраненные палитры
        let savedPalettes = []
        try {
          const saved = localStorage.getItem('colorPalettes')
          savedPalettes = saved ? JSON.parse(saved) : []
        } catch (err) {
          console.error('Ошибка загрузки палитр:', err)
        }
        
        // Добавляем новую палитру
        savedPalettes.unshift(palette)
        
        // Сохраняем
        try {
          localStorage.setItem('colorPalettes', JSON.stringify(savedPalettes))
          alert(`✅ Палитра "${name}" сохранена!`)
        } catch (err) {
          console.error('Ошибка сохранения:', err)
          alert('❌ Ошибка при сохранении палитры')
        }
      }
    }
    
    // Копирование в буфер обмена
    const copyToClipboard = async (color) => {
      try {
        await navigator.clipboard.writeText(color.hex)
        copiedColor.value = color.hex
        
        setTimeout(() => {
          copiedColor.value = null
        }, 2000)
      } catch (err) {
        // Fallback
        const textArea = document.createElement('textarea')
        textArea.value = color.hex
        document.body.appendChild(textArea)
        textArea.select()
        document.execCommand('copy')
        document.body.removeChild(textArea)
        
        copiedColor.value = color.hex
        setTimeout(() => {
          copiedColor.value = null
        }, 2000)
      }
    }
    
    // Копирование всех цветов
    const copyAllColors = async () => {
      if (currentPalette.value.length === 0) {
        alert('❌ Нет цветов для копирования')
        return
      }
      
      const colorsText = currentPalette.value.map(c => c.hex).join('\n')
      try {
        await navigator.clipboard.writeText(colorsText)
        alert('✅ Все цвета скопированы в буфер обмена!')
      } catch (err) {
        console.error('Ошибка копирования:', err)
      }
    }
    
    // Получение контрастного цвета
    const getContrastColor = (hex) => {
      if (!hex) return '#000'
      const rgb = hexToRgb(hex).split(', ').map(Number)
      const brightness = (rgb[0] * 299 + rgb[1] * 587 + rgb[2] * 114) / 1000
      return brightness < 128 ? '#ffffff' : '#000000'
    }
    
    // Расчет коэффициента контрастности
    const calculateContrastRatio = (color1, color2) => {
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
      
      const l1 = getLuminance(color1)
      const l2 = getLuminance(color2)
      const lighter = Math.max(l1, l2)
      const darker = Math.min(l1, l2)
      
      return (lighter + 0.05) / (darker + 0.05)
    }
    
    // Получение рейтинга контрастности
    const getContrastRating = (ratio) => {
      if (ratio >= 7) {
        return { class: 'aaa', text: 'AAA (Отлично)' }
      } else if (ratio >= 4.5) {
        return { class: 'aa', text: 'AA (Хорошо)' }
      } else if (ratio >= 3) {
        return { class: 'aa-large', text: 'AA Large' }
      } else {
        return { class: 'fail', text: 'Недостаточно' }
      }
    }
    
    // Поменять цвета местами
    const swapContrastColors = () => {
      const temp = contrastBackground.value
      contrastBackground.value = contrastForeground.value
      contrastForeground.value = temp
    }
    
    // Сохранение настроек
    const saveToLocalStorage = () => {
      try {
        localStorage.setItem('colorPalette', JSON.stringify(currentPalette.value))
        localStorage.setItem('paletteSettings', JSON.stringify({
          colorCount: colorCount.value,
          showHex: showHex.value,
          showRgb: showRgb.value,
          paletteName: paletteName.value
        }))
      } catch (err) {
        console.error('Ошибка сохранения:', err)
      }
    }
    
    // Загрузка
    const loadFromLocalStorage = () => {
      try {
        const savedPalette = localStorage.getItem('colorPalette')
        const savedSettings = localStorage.getItem('paletteSettings')
        
        if (savedPalette) {
          currentPalette.value = JSON.parse(savedPalette)
          // Устанавливаем цвета для проверки контрастности
          if (currentPalette.value.length >= 2) {
            contrastBackground.value = currentPalette.value[0].hex
            contrastForeground.value = currentPalette.value[1].hex
          }
        }
        
        if (savedSettings) {
          const settings = JSON.parse(savedSettings)
          colorCount.value = settings.colorCount || 5
          showHex.value = settings.showHex !== undefined ? settings.showHex : true
          showRgb.value = settings.showRgb || false
          paletteName.value = settings.paletteName || 'Моя палитра'
        }
      } catch (err) {
        console.error('Ошибка загрузки:', err)
      }
    }
    
    // Сброс палитры
    const resetPalette = () => {
      if (confirm('Очистить текущую палитру?')) {
        currentPalette.value = []
        generateRandomPalette()
      }
    }
    
    // Инициализация
    onMounted(() => {
      loadFromLocalStorage()
      if (currentPalette.value.length === 0) {
        generateRandomPalette()
      }
    })
    
    // Автосохранение при изменениях
    watch([currentPalette, colorCount, showHex, showRgb, paletteName], 
      () => {
        saveToLocalStorage()
      },
      { deep: true }
    )
    
    return {
      colorCount,
      currentPalette,
      showHex,
      showRgb,
      copiedColor,
      previewMode,
      paletteName,
      hoveredColor,
      contrastBackground,
      contrastForeground,
      contrastRatio,
      pinnedCount,
      savedPalettesCount,
      generateRandomPalette,
      togglePin,
      saveCurrentPalette,
      copyToClipboard,
      copyAllColors,
      getContrastColor,
      getContrastRating,
      swapContrastColors,
      saveToLocalStorage,
      resetPalette
    }
  }
}
</script>