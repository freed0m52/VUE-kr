<template>
  <div class="palette-generator-modern">
    <!-- Хедер -->
    <header class="modern-header">
      <div class="header-content">
        <h1 class="title">
          <span class="title-gradient">🎨 Продвинутый генератор палитр</span>
        </h1>
        <p class="subtitle">Создавайте профессиональные цветовые схемы с полным контролем</p>
      </div>
      <div class="header-deco">
        <div class="deco-blob"></div>
        <div class="deco-blob"></div>
      </div>
    </header>

    <!-- Основной контент -->
    <main class="generator-main">
      <!-- Левая панель: инструменты -->
      <aside class="left-panel glass">
        <div class="panel-section">
          <h3 class="section-title">
            <span class="section-icon">🎯</span>
            Основные настройки
          </h3>
          
          <div class="setting-group">
            <label class="setting-label">
              <span class="label-icon">🎨</span>
              Базовый цвет
            </label>
            <div class="color-picker-wrapper">
              <input 
                type="color" 
                v-model="baseColor" 
                class="color-picker-input"
              >
              <span class="color-hex">{{ baseColor }}</span>
            </div>
          </div>

          <div class="setting-group">
            <label class="setting-label">
              <span class="label-icon">🔧</span>
              Тип палитры
            </label>
            <div class="palette-types-grid">
              <button
                v-for="type in paletteTypes"
                :key="type.value"
                @click="selectPaletteType(type.value)"
                :class="{ active: selectedType === type.value }"
                class="palette-type-btn"
              >
                <span class="type-icon">{{ type.icon }}</span>
                <span class="type-name">{{ type.label }}</span>
              </button>
            </div>
          </div>

          <div class="setting-group">
            <label class="setting-label">
              <span class="label-icon">😊</span>
              Настроение
            </label>
            <div class="mood-grid">
              <button
                v-for="mood in moods"
                :key="mood.value"
                @click="generateByMood(mood.value)"
                class="mood-btn"
                :style="{ 
                  background: mood.gradient,
                  color: mood.textColor
                }"
              >
                {{ mood.icon }} {{ mood.label }}
              </button>
            </div>
          </div>
        </div>

        <div class="panel-section">
          <h3 class="section-title">
            <span class="section-icon">⚙️</span>
            Параметры
          </h3>
          
          <div class="slider-group">
            <label class="slider-label">
              <span>Количество цветов</span>
              <span class="slider-value">{{ colorCount }}</span>
            </label>
            <input 
              type="range" 
              v-model="colorCount" 
              min="3" 
              max="12" 
              class="modern-slider"
            >
          </div>

          <div class="slider-group">
            <label class="slider-label">
              <span>Насыщенность</span>
              <span class="slider-value">{{ saturation }}%</span>
            </label>
            <input 
              type="range" 
              v-model="saturation" 
              min="0" 
              max="100" 
              class="modern-slider"
            >
          </div>

          <div class="slider-group">
            <label class="slider-label">
              <span>Яркость</span>
              <span class="slider-value">{{ lightness }}%</span>
            </label>
            <input 
              type="range" 
              v-model="lightness" 
              min="0" 
              max="100" 
              class="modern-slider"
            >
          </div>
        </div>

        <div class="panel-section">
          <h3 class="section-title">
            <span class="section-icon">🚀</span>
            Быстрые действия
          </h3>
          <button @click="saveCurrentPalette" class="action-btn save">
            💾 Сохранить палитру
          </button>
          <button @click="generateRandom" class="action-btn random">
            🎲 Случайная генерация
          </button>
          <!-- Убрана кнопка экспорта -->
        </div>
      </aside>

      <!-- Центральная панель: визуализация -->
      <div class="center-panel">
        <!-- Главная палитра -->
        <div class="main-palette glass">
          <div class="palette-header">
            <h2 class="palette-title">
              {{ paletteName }}
              <span class="palette-badge">{{ generatedPalette.length }} цветов</span>
            </h2>
            <div class="palette-actions">
              <button @click="lockAllColors" class="icon-btn" title="Заблокировать все">
                🔒
              </button>
              <button @click="unlockAllColors" class="icon-btn" title="Разблокировать все">
                🔓
              </button>
              <button @click="copyAllColors" class="icon-btn" title="Копировать все цвета">
                📋
              </button>
            </div>
          </div>

          <div class="color-display">
            <div
              v-for="(color, index) in generatedPalette"
              :key="color.hex + index"
              class="color-display-item"
              :style="{ backgroundColor: color.hex }"
              @click="selectColor(color)"
            >
              <div class="color-overlay">
                <div class="color-info">
                  <div class="color-hex-display">{{ color.hex }}</div>
                  <div class="color-name-display">{{ color.name }}</div>
                  <div class="color-stats">
                    <span class="stat-item">HSL: {{ color.hsl.h }}°</span>
                    <span class="stat-item">S: {{ color.hsl.s }}%</span>
                    <span class="stat-item">L: {{ color.hsl.l }}%</span>
                  </div>
                </div>
                
                <div class="color-controls">
                  <button 
                    @click.stop="lockColor(index)"
                    :class="{ locked: color.locked }"
                    class="control-btn lock-btn"
                    :title="color.locked ? 'Разблокировать' : 'Заблокировать'"
                  >
                    {{ color.locked ? '🔓' : '🔒' }}
                  </button>
                  <button 
                    @click.stop="copySingleColor(color)"
                    class="control-btn copy-btn"
                    title="Копировать цвет"
                  >
                    📋
                  </button>
                </div>
              </div>
              
              <!-- WCAG индикатор -->
              <div class="wcag-indicator" :class="color.wcag.class">
                {{ color.wcag.text }}
              </div>
            </div>
          </div>
        </div>

        <!-- Цветовой круг -->
        <div class="color-wheel-section glass">
          <h3 class="section-title">
            <span class="section-icon">🎡</span>
            Цветовой круг
            <span class="section-subtitle">{{ selectedTypeLabel }}</span>
          </h3>
          <div class="wheel-container">
            <div class="color-wheel" :style="wheelStyle"></div>
            <div class="wheel-center">
              <div class="center-info">
                <div class="center-title">Гармония</div>
                <div class="center-type">{{ selectedTypeLabel }}</div>
                <div class="center-colors">{{ generatedPalette.length }} цветов</div>
              </div>
            </div>
            
            <!-- Легенда цветов -->
            <div class="wheel-legend">
              <div 
                v-for="(color, index) in generatedPalette"
                :key="'legend-' + index"
                class="legend-item"
              >
                <div class="legend-color" :style="{ backgroundColor: color.hex }"></div>
                <span class="legend-hex">{{ color.hex }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Контрастность (ДОБАВЛЕНО) -->
        <div class="contrast-section glass">
          <h3 class="section-title">
            <span class="section-icon">👁️</span>
            Проверка контрастности
            <span class="section-subtitle">WCAG рекомендации</span>
          </h3>
          <div class="contrast-grid">
            <div
              v-for="(pair, index) in contrastPairs"
              :key="index"
              class="contrast-card"
              :style="{
                backgroundColor: pair.background,
                color: pair.foreground
              }"
            >
              <div class="contrast-content">
                <div class="contrast-ratio">
                  {{ pair.ratio.toFixed(2) }}:1
                </div>
                <div class="contrast-rating" :class="pair.rating.class">
                  {{ pair.rating.text }}
                </div>
                <div class="contrast-sample">
                  Пример текста
                </div>
                <div class="contrast-colors">
                  <span class="color-chip" :style="{ backgroundColor: pair.background }"></span>
                  <span class="color-chip" :style="{ backgroundColor: pair.foreground }"></span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Правая панель: библиотека -->
      <aside class="right-panel glass">
        <!-- Библиотека -->
        <div class="library-section">
          <h3 class="section-title">
            <span class="section-icon">📚</span>
            Библиотека
            <span class="library-count">{{ savedPalettes.length }} палитр</span>
          </h3>
          
          <div class="library-search">
            <input
              v-model="searchQuery"
              placeholder="Поиск палитр..."
              class="search-input"
            >
            <span class="search-icon">🔍</span>
          </div>

          <div class="saved-palettes-list">
            <div
              v-for="palette in filteredPalettes"
              :key="palette.id"
              class="saved-palette-card"
              @click="loadPalette(palette)"
            >
              <div class="palette-preview-strip">
                <div
                  v-for="color in palette.colors.slice(0, 6)"
                  :key="color.hex"
                  class="preview-strip-color"
                  :style="{ backgroundColor: color.hex }"
                ></div>
              </div>
              
              <div class="palette-card-content">
                <div class="palette-card-header">
                  <h4 class="palette-card-title">{{ palette.name }}</h4>
                  <button 
                    @click.stop="toggleFavorite(palette.id)"
                    class="favorite-btn"
                    :class="{ favorited: palette.favorite }"
                  >
                    {{ palette.favorite ? '★' : '☆' }}
                  </button>
                </div>
                
                <div class="palette-card-meta">
                  <span class="meta-item">
                    <span class="meta-icon">🎨</span>
                    {{ palette.colors.length }}
                  </span>
                  <span class="meta-item">
                    <span class="meta-icon">📅</span>
                    {{ palette.date }}
                  </span>
                </div>
                
                <div class="palette-tags">
                  <span
                    v-for="tag in palette.tags"
                    :key="tag"
                    class="tag"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>
          </div>
          
          <div class="library-empty" v-if="savedPalettes.length === 0">
            <div class="empty-icon">📚</div>
            <p>Библиотека пуста</p>
            <small>Сохраните свою первую палитру</small>
          </div>
        </div>

        <!-- Статистика -->
        <div class="export-section">
          <h3 class="section-title">
            <span class="section-icon">📊</span>
            Статистика
          </h3>
          
          <div class="stats-grid">
            <div class="stat-card">
              <div class="stat-icon">🎨</div>
              <div class="stat-content">
                <div class="stat-value">{{ totalColors }}</div>
                <div class="stat-label">Всего цветов</div>
              </div>
            </div>
            <div class="stat-card">
              <div class="stat-icon">💾</div>
              <div class="stat-content">
                <div class="stat-value">{{ savedPalettes.length }}</div>
                <div class="stat-label">Сохранено</div>
              </div>
            </div>
            <div class="stat-card">
              <div class="stat-icon">⚡</div>
              <div class="stat-content">
                <div class="stat-value">{{ totalGenerated }}</div>
                <div class="stat-label">Сгенерировано</div>
              </div>
            </div>
          </div>
        </div>
      </aside>
    </main>

    <!-- Футер -->
    <footer class="modern-footer">
      <div class="footer-content">
        <div class="footer-left">
          <div class="footer-logo">
            <span class="logo-icon">🎨</span>
            <span class="logo-text">PalettePro</span>
          </div>
          <p class="footer-description">
            Vue 3 • Практика 28 • Продвинутый генератор цветовых палитр
          </p>
        </div>
        
        <div class="footer-right">
          <div class="feature-list">
            <span class="feature-item">🎯 6 типов палитр</span>
            <span class="feature-item">👁️ Проверка контрастности</span>
            <span class="feature-item">📚 Библиотека</span>
            <span class="feature-item">⚡ Быстрый экспорт</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'
import './PaletteGenerator.css'

export default {
  name: 'PaletteGeneratorModern',
  
  setup() {
    // Реактивные переменные
    const baseColor = ref('#667eea')
    const selectedType = ref('analogous')
    const colorCount = ref(5)
    const saturation = ref(70)
    const lightness = ref(60)
    const generatedPalette = ref([])
    const savedPalettes = ref([])
    const searchQuery = ref('')
    const paletteName = ref('Моя палитра')
    const totalGenerated = ref(0)
    
    // Типы палитр с иконками
    const paletteTypes = [
      { value: 'analogous', label: 'Аналогичная', icon: '🔄' },
      { value: 'monochromatic', label: 'Монохромная', icon: '🎨' },
      { value: 'triadic', label: 'Триада', icon: '🔺' },
      { value: 'complementary', label: 'Комплементарная', icon: '⚡' },
      { value: 'splitComplementary', label: 'Раздельно-комплем.', icon: '✨' },
      { value: 'tetradic', label: 'Тетрада', icon: '⬢' }
    ]
    
    // Настроения с градиентами
    const moods = [
      { 
        value: 'calm', 
        label: 'Спокойные', 
        icon: '🌿',
        gradient: 'linear-gradient(135deg, #4ecdc4, #44a08d)',
        textColor: 'white'
      },
      { 
        value: 'energetic', 
        label: 'Энергичные', 
        icon: '🔥',
        gradient: 'linear-gradient(135deg, #ff6b6b, #ff8e53)',
        textColor: 'white'
      },
      { 
        value: 'professional', 
        label: 'Профессиональные', 
        icon: '💼',
        gradient: 'linear-gradient(135deg, #667eea, #764ba2)',
        textColor: 'white'
      },
      { 
        value: 'warm', 
        label: 'Теплые', 
        icon: '☀️',
        gradient: 'linear-gradient(135deg, #ffa726, #ff9800)',
        textColor: 'black'
      },
      { 
        value: 'cool', 
        label: 'Холодные', 
        icon: '❄️',
        gradient: 'linear-gradient(135deg, #29b6f6, #0288d1)',
        textColor: 'white'
      },
      { 
        value: 'vibrant', 
        label: 'Яркие', 
        icon: '🌈',
        gradient: 'linear-gradient(135deg, #ff4081, #e91e63)',
        textColor: 'white'
      }
    ]
    
    // Вычисляемые свойства
    const selectedTypeLabel = computed(() => {
      const type = paletteTypes.find(t => t.value === selectedType.value)
      return type ? type.label : ''
    })
    
    const filteredPalettes = computed(() => {
      if (!searchQuery.value) return savedPalettes.value
      return savedPalettes.value.filter(palette =>
        palette.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
        palette.tags?.some(tag => tag.toLowerCase().includes(searchQuery.value.toLowerCase()))
      )
    })
    
    const totalColors = computed(() => {
      return savedPalettes.value.reduce((total, palette) => 
        total + palette.colors.length, 0
      )
    })
    
    // Цветовой круг
    const wheelStyle = computed(() => {
      if (generatedPalette.value.length < 2) {
        return { background: '#e2e8f0' }
      }
      
      const colors = generatedPalette.value.map(color => color.hex)
      const percentage = 100 / colors.length
      const stops = colors.map((color, index) => 
        `${color} ${index * percentage}%, ${color} ${(index + 1) * percentage}%`
      ).join(', ')
      
      return {
        background: `conic-gradient(from 0deg, ${stops})`
      }
    })
    
    const contrastPairs = computed(() => {
      const pairs = []
      if (generatedPalette.value.length >= 2) {
        // Создаем пары из первых 4 цветов
        const colors = generatedPalette.value.slice(0, 4)
        for (let i = 0; i < colors.length; i++) {
          for (let j = i + 1; j < colors.length; j++) {
            const ratio = calculateContrastRatio(colors[i].hex, colors[j].hex)
            pairs.push({
              background: colors[i].hex,
              foreground: colors[j].hex,
              ratio,
              rating: getContrastRating(ratio)
            })
          }
        }
      }
      return pairs.slice(0, 4)
    })

    // Методы
    const generatePalette = () => {
      const baseHsl = hexToHsl(baseColor.value)
      const colors = []
      
      for (let i = 0; i < colorCount.value; i++) {
        let h = baseHsl.h
        let s = saturation.value
        let l = lightness.value
        
        // Регулировка оттенка по типу палитры
        switch (selectedType.value) {
          case 'analogous':
            h = (baseHsl.h + (i - Math.floor(colorCount.value / 2)) * 30) % 360
            break
          case 'monochromatic':
            l = 20 + (i * (80 / colorCount.value))
            break
          case 'triadic':
            h = (baseHsl.h + i * 120) % 360
            break
          case 'complementary':
            h = i === 0 ? baseHsl.h : (baseHsl.h + 180) % 360
            break
          case 'splitComplementary':
            h = i === 0 ? baseHsl.h : 
                i === 1 ? (baseHsl.h + 150) % 360 : 
                (baseHsl.h + 210) % 360
            break
          case 'tetradic':
            h = (baseHsl.h + i * 90) % 360
            break
        }
        
        // Добавляем разнообразия
        s = Math.max(20, Math.min(100, s + (i % 3 === 0 ? 10 : -5)))
        l = Math.max(20, Math.min(80, l + (i % 2 === 0 ? 5 : -10)))
        
        const hex = hslToHex(h, s, l)
        colors.push({
          hex,
          hsl: { h, s, l },
          name: generateColorName(hex, i),
          locked: false,
          wcag: calculateWCAG(hex)
        })
      }
      
      generatedPalette.value = colors
      totalGenerated.value++
    }
    
    const generateByMood = (mood) => {
      const moodColors = {
        calm: { h: 180, s: 60, l: 60 },
        energetic: { h: 0, s: 80, l: 60 },
        professional: { h: 240, s: 70, l: 50 },
        warm: { h: 30, s: 80, l: 60 },
        cool: { h: 200, s: 70, l: 60 },
        vibrant: { h: 330, s: 90, l: 50 }
      }
      
      const moodColor = moodColors[mood]
      baseColor.value = hslToHex(moodColor.h, moodColor.s, moodColor.l)
      generatePalette()
    }
    
    const generateRandom = () => {
      // Генерируем случайный цвет
      const randomColor = '#' + Math.floor(Math.random() * 16777215).toString(16).padStart(6, '0')
      baseColor.value = randomColor
      
      // Выбираем случайный тип палитры
      const types = paletteTypes.map(t => t.value)
      selectedType.value = types[Math.floor(Math.random() * types.length)]
      
      generatePalette()
    }
    
    const selectPaletteType = (type) => {
      selectedType.value = type
      generatePalette()
    }
    
    const saveCurrentPalette = () => {
      const name = prompt('Введите название палитры:', `Палитра ${new Date().toLocaleDateString()}`)
      if (name) {
        const palette = {
          id: Date.now(),
          name,
          colors: [...generatedPalette.value],
          date: new Date().toLocaleDateString('ru-RU'),
          tags: [selectedType.value, `${colorCount.value} цветов`],
          favorite: false,
          createdAt: new Date().toISOString()
        }
        
        savedPalettes.value.unshift(palette)
        saveToLocalStorage()
        
        alert(`✅ Палитра "${name}" сохранена!`)
      }
    }
    
    const loadPalette = (palette) => {
      generatedPalette.value = palette.colors
      baseColor.value = palette.colors[0].hex
      colorCount.value = palette.colors.length
      paletteName.value = palette.name
      selectedType.value = palette.tags?.find(tag => 
        paletteTypes.some(pt => pt.value === tag)
      ) || 'analogous'
    }
    
    const toggleFavorite = (paletteId) => {
      const updatedPalettes = savedPalettes.value.map(palette => 
        palette.id === paletteId 
          ? { ...palette, favorite: !palette.favorite }
          : palette
      )
      savedPalettes.value = updatedPalettes
      saveToLocalStorage()
    }
    
    const copyAllColors = async () => {
      const colorsText = generatedPalette.value.map(c => `${c.hex} - ${c.name}`).join('\n')
      try {
        await navigator.clipboard.writeText(colorsText)
        alert('✅ Все цвета скопированы!')
      } catch (err) {
        console.error('Ошибка копирования:', err)
      }
    }
    
    const copySingleColor = async (color) => {
      try {
        await navigator.clipboard.writeText(color.hex)
        alert(`✅ Цвет ${color.hex} скопирован!`)
      } catch (err) {
        console.error('Ошибка копирования:', err)
      }
    }
    
    const lockColor = (index) => {
      generatedPalette.value[index].locked = !generatedPalette.value[index].locked
    }
    
    const lockAllColors = () => {
      generatedPalette.value.forEach(color => color.locked = true)
    }
    
    const unlockAllColors = () => {
      generatedPalette.value.forEach(color => color.locked = false)
    }
    
    const selectColor = (color) => {
      baseColor.value = color.hex
      generatePalette()
    }
    
    // Вспомогательные функции
    const hexToHsl = (hex) => {
      let r = 0, g = 0, b = 0
      
      if (hex.length === 4) {
        r = parseInt(hex[1] + hex[1], 16)
        g = parseInt(hex[2] + hex[2], 16)
        b = parseInt(hex[3] + hex[3], 16)
      } else if (hex.length === 7) {
        r = parseInt(hex.slice(1, 3), 16)
        g = parseInt(hex.slice(3, 5), 16)
        b = parseInt(hex.slice(5, 7), 16)
      }
      
      r /= 255
      g /= 255
      b /= 255
      
      const max = Math.max(r, g, b)
      const min = Math.min(r, g, b)
      let h, s, l = (max + min) / 2
      
      if (max === min) {
        h = s = 0
      } else {
        const d = max - min
        s = l > 0.5 ? d / (2 - max - min) : d / (max + min)
        
        switch (max) {
          case r: h = (g - b) / d + (g < b ? 6 : 0); break
          case g: h = (b - r) / d + 2; break
          case b: h = (r - g) / d + 4; break
        }
        
        h /= 6
      }
      
      return {
        h: Math.round(h * 360),
        s: Math.round(s * 100),
        l: Math.round(l * 100)
      }
    }
    
    const hslToHex = (h, s, l) => {
      h /= 360
      s /= 100
      l /= 100
      
      let r, g, b
      
      if (s === 0) {
        r = g = b = l
      } else {
        const hue2rgb = (p, q, t) => {
          if (t < 0) t += 1
          if (t > 1) t -= 1
          if (t < 1/6) return p + (q - p) * 6 * t
          if (t < 1/2) return q
          if (t < 2/3) return p + (q - p) * (2/3 - t) * 6
          return p
        }
        
        const q = l < 0.5 ? l * (1 + s) : l + s - l * s
        const p = 2 * l - q
        
        r = hue2rgb(p, q, h + 1/3)
        g = hue2rgb(p, q, h)
        b = hue2rgb(p, q, h - 1/3)
      }
      
      const toHex = (x) => {
        const hex = Math.round(x * 255).toString(16)
        return hex.length === 1 ? '0' + hex : hex
      }
      
      return `#${toHex(r)}${toHex(g)}${toHex(b)}`
    }
    
    const generateColorName = (hex, index) => {
      const names = [
        'Основной', 'Акцентный', 'Фоновый', 'Текстовый', 'Выделение',
        'Вторичный', 'Третичный', 'Нейтральный', 'Яркий', 'Приглушенный',
        'Теплый', 'Холодный', 'Пастельный', 'Насыщенный'
      ]
      const colorNum = parseInt(hex.slice(1, 3), 16)
      return names[(colorNum + index) % names.length]
    }
    
    const calculateWCAG = (hex) => {
      const rgb = hex.replace('#', '').match(/.{2}/g)
      const brightness = (parseInt(rgb[0], 16) * 299 + 
                         parseInt(rgb[1], 16) * 587 + 
                         parseInt(rgb[2], 16) * 114) / 1000
      
      if (brightness > 180) {
        return { class: 'aaa', text: 'AAA' }
      } else if (brightness > 128) {
        return { class: 'aa', text: 'AA' }
      } else if (brightness > 80) {
        return { class: 'aaa-large', text: 'AAA Large' }
      } else {
        return { class: 'fail', text: 'Требуется улучшение' }
      }
    }
    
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
    
    const saveToLocalStorage = () => {
      try {
        localStorage.setItem('advancedPalettes', JSON.stringify(savedPalettes.value))
        localStorage.setItem('generatorStats', JSON.stringify({
          totalGenerated: totalGenerated.value,
          lastGenerated: new Date().toISOString()
        }))
      } catch (err) {
        console.error('Ошибка сохранения:', err)
      }
    }
    
    const loadFromLocalStorage = () => {
      try {
        const saved = localStorage.getItem('advancedPalettes')
        const stats = localStorage.getItem('generatorStats')
        
        if (saved) {
          savedPalettes.value = JSON.parse(saved)
        }
        
        if (stats) {
          const statsData = JSON.parse(stats)
          totalGenerated.value = statsData.totalGenerated || 0
        }
      } catch (err) {
        console.error('Ошибка загрузки:', err)
      }
    }
    
    // Инициализация
    onMounted(() => {
      loadFromLocalStorage()
      generatePalette()
    })
    
    // Наблюдатели
    watch([baseColor, selectedType, colorCount, saturation, lightness], generatePalette)
    
    return {
      // Данные
      baseColor,
      selectedType,
      colorCount,
      saturation,
      lightness,
      generatedPalette,
      savedPalettes,
      searchQuery,
      paletteName,
      totalGenerated,
      
      // Константы
      paletteTypes,
      moods,
      
      // Вычисляемые свойства
      selectedTypeLabel,
      filteredPalettes,
      totalColors,
      wheelStyle,
      contrastPairs,
      
      // Методы
      generatePalette,
      generateByMood,
      generateRandom,
      selectPaletteType,
      saveCurrentPalette,
      loadPalette,
      toggleFavorite,
      copyAllColors,
      copySingleColor,
      lockColor,
      lockAllColors,
      unlockAllColors,
      selectColor
    }
  }
}
</script>