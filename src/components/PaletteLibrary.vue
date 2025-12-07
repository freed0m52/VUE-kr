<template>
  <div class="palette-library">
    <div class="library-header">
      <h3>📚 Библиотека палитр</h3>
      <div class="header-actions">
        <div class="search-box">
          <input
            v-model="searchQuery"
            placeholder="Поиск по названию или тегу..."
            class="search-input"
            type="text"
          >
          <button class="clear-search" @click="clearSearch" v-if="searchQuery">
            ✕
          </button>
        </div>
        
        <div class="filter-controls">
          <select v-model="sortBy" class="filter-select">
            <option value="date">По дате</option>
            <option value="name">По названию</option>
            <option value="colors">По количеству цветов</option>
          </select>
          
          <select v-model="filterByType" class="filter-select">
            <option value="all">Все типы</option>
            <option value="analogous">Аналогичные</option>
            <option value="monochromatic">Монохромные</option>
            <option value="triadic">Триады</option>
            <option value="complementary">Комплементарные</option>
          </select>
        </div>
      </div>
    </div>
    
    <div class="palettes-grid" v-if="filteredPalettes.length > 0">
      <div
        v-for="palette in filteredPalettes"
        :key="palette.id"
        class="palette-card"
        :class="{ 'favorite': palette.favorite }"
      >
        <div class="palette-preview" @click="selectPalette(palette)">
          <div
            v-for="color in palette.colors.slice(0, 6)"
            :key="color.hex"
            class="preview-color"
            :style="{ backgroundColor: color.hex }"
            :title="color.hex"
          ></div>
          <div v-if="palette.colors.length > 6" class="more-colors">
            +{{ palette.colors.length - 6 }}
          </div>
        </div>
        
        <div class="palette-info">
          <div class="palette-title">
            <h4>{{ palette.name }}</h4>
            <button 
              @click="toggleFavorite(palette.id)"
              class="favorite-btn"
              :title="palette.favorite ? 'Удалить из избранного' : 'Добавить в избранное'"
            >
              {{ palette.favorite ? '★' : '☆' }}
            </button>
          </div>
          
          <div class="palette-meta">
            <span class="meta-item">
              <span class="meta-icon">🎨</span>
              {{ palette.colors.length }} цветов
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
              @click="searchByTag(tag)"
            >
              {{ tag }}
            </span>
          </div>
          
          <div class="palette-actions">
            <button @click="selectPalette(palette)" class="action-btn" title="Применить">
              🔧
            </button>
            <button @click="duplicatePalette(palette)" class="action-btn" title="Дублировать">
              📋
            </button>
            <button @click="deletePalette(palette.id)" class="action-btn delete" title="Удалить">
              🗑️
            </button>
          </div>
        </div>
      </div>
    </div>
    
    <div v-else class="empty-state">
      <div class="empty-icon">🎨</div>
      <h4>Библиотека пуста</h4>
      <p>Сохраните свою первую палитру, чтобы увидеть её здесь</p>
      <button @click="$emit('create-first')" class="create-btn">
        Создать первую палитру
      </button>
    </div>
    
    <!-- Экспорт модалка -->
    <div v-if="exportingPalette" class="modal-overlay" @click="closeExportModal">
      <div class="modal-content export-modal" @click.stop>
        <div class="modal-header">
          <h3>📤 Экспорт палитры</h3>
          <button @click="closeExportModal" class="close-modal">×</button>
        </div>
        
        <div class="modal-body">
          <div class="export-options">
            <div class="format-options">
              <button
                v-for="format in exportFormats"
                :key="format.value"
                @click="selectedFormat = format.value"
                :class="{ active: selectedFormat === format.value }"
                class="format-btn"
              >
                {{ format.label }}
              </button>
            </div>
            
            <div class="export-code">
              <pre>{{ exportCode }}</pre>
              <button @click="copyExportCode" class="copy-code-btn">
                📋 Копировать код
              </button>
            </div>
            
            <div class="export-actions">
              <button @click="downloadExport" class="download-btn">
                ⬇️ Скачать файл
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import './PaletteLibrary.css'

export default {
  name: 'PaletteLibrary',
  
  props: {
    palettes: {
      type: Array,
      default: () => []
    }
  },
  
  emits: ['select', 'update:palettes', 'create-first'],
  
  setup(props, { emit }) {
    // Реактивные переменные
    const searchQuery = ref('')
    const sortBy = ref('date')
    const filterByType = ref('all')
    const exportingPalette = ref(null)
    const selectedFormat = ref('css')
    
    // Форматы экспорта
    const exportFormats = [
      { value: 'css', label: 'CSS Variables' },
      { value: 'scss', label: 'SCSS Variables' },
      { value: 'tailwind', label: 'Tailwind Config' },
      { value: 'json', label: 'JSON' },
      { value: 'svg', label: 'SVG Градиент' }
    ]
    
    // Фильтрация палитр
    const filteredPalettes = computed(() => {
      let result = [...props.palettes]
      
      // Фильтрация по поисковому запросу
      if (searchQuery.value) {
        const query = searchQuery.value.toLowerCase()
        result = result.filter(palette =>
          palette.name.toLowerCase().includes(query) ||
          palette.description?.toLowerCase().includes(query) ||
          palette.tags?.some(tag => tag.toLowerCase().includes(query))
        )
      }
      
      // Фильтрация по типу
      if (filterByType.value !== 'all') {
        result = result.filter(palette =>
          palette.tags?.includes(filterByType.value)
        )
      }
      
      // Сортировка
      result.sort((a, b) => {
        switch (sortBy.value) {
          case 'name':
            return a.name.localeCompare(b.name)
          case 'colors':
            return b.colors.length - a.colors.length
          case 'date':
          default:
            return new Date(b.createdAt || b.date) - new Date(a.createdAt || a.date)
        }
      })
      
      return result
    })
    
    // Код для экспорта
    const exportCode = computed(() => {
      if (!exportingPalette.value) return ''
      
      const palette = exportingPalette.value
      
      switch (selectedFormat.value) {
        case 'css':
          return `/* CSS Variables for ${palette.name} */\n:root {\n${palette.colors.map((color, i) => `  --color-${i + 1}: ${color.hex};`).join('\n')}\n}`
        
        case 'scss':
          return `/* SCSS Variables for ${palette.name} */\n${palette.colors.map((color, i) => `$color-${i + 1}: ${color.hex};`).join('\n')}`
        
        case 'tailwind':
          return `// Tailwind Config for ${palette.name}\nmodule.exports = {\n  theme: {\n    extend: {\n      colors: {\n${palette.colors.map((color, i) => `        '${palette.name.toLowerCase()}-${i + 1}': '${color.hex}',`).join('\n')}\n      }\n    }\n  }\n}`
        
        case 'json':
          return JSON.stringify({
            name: palette.name,
            description: palette.description,
            colors: palette.colors,
            tags: palette.tags,
            createdAt: palette.createdAt || palette.date
          }, null, 2)
        
        case 'svg':
          const colors = palette.colors.map(c => c.hex).join('; ')
          return `<svg width="800" height="100" xmlns="http://www.w3.org/2000/svg">\n  <defs>\n    <linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="0%">\n${palette.colors.map((color, i) => `      <stop offset="${(i * 100) / (palette.colors.length - 1)}%" stop-color="${color.hex}" />`).join('\n')}\n    </linearGradient>\n  </defs>\n  <rect width="800" height="100" fill="url(#gradient)" />\n</svg>`
        
        default:
          return ''
      }
    })
    
    // Методы
    const selectPalette = (palette) => {
      emit('select', palette)
    }
    
    const toggleFavorite = (paletteId) => {
      const updatedPalettes = props.palettes.map(palette => 
        palette.id === paletteId 
          ? { ...palette, favorite: !palette.favorite }
          : palette
      )
      emit('update:palettes', updatedPalettes)
      saveToLocalStorage(updatedPalettes)
    }
    
    const duplicatePalette = (palette) => {
      const duplicate = {
        ...palette,
        id: Date.now(),
        name: `${palette.name} (копия)`,
        date: new Date().toLocaleDateString('ru-RU'),
        createdAt: new Date().toISOString(),
        favorite: false
      }
      
      const updatedPalettes = [duplicate, ...props.palettes]
      emit('update:palettes', updatedPalettes)
      saveToLocalStorage(updatedPalettes)
      
      alert(`Палитра "${palette.name}" успешно скопирована!`)
    }
    
    const deletePalette = (paletteId) => {
      if (confirm('Вы уверены, что хотите удалить эту палитру?')) {
        const updatedPalettes = props.palettes.filter(p => p.id !== paletteId)
        emit('update:palettes', updatedPalettes)
        saveToLocalStorage(updatedPalettes)
      }
    }
    
    const copyExportCode = async () => {
      try {
        await navigator.clipboard.writeText(exportCode.value)
        alert('Код успешно скопирован в буфер обмена!')
      } catch (err) {
        console.error('Ошибка копирования:', err)
      }
    }
    
    const downloadExport = () => {
      if (!exportingPalette.value) return
      
      const blob = new Blob([exportCode.value], { type: 'text/plain' })
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = `${exportingPalette.value.name.toLowerCase().replace(/\s+/g, '-')}.${selectedFormat.value}`
      document.body.appendChild(a)
      a.click()
      document.body.removeChild(a)
      URL.revokeObjectURL(url)
    }
    
    const searchByTag = (tag) => {
      searchQuery.value = tag
    }
    
    const clearSearch = () => {
      searchQuery.value = ''
    }
    
    const closeExportModal = () => {
      exportingPalette.value = null
    }
    
    const saveToLocalStorage = (palettes) => {
      try {
        localStorage.setItem('paletteLibrary', JSON.stringify(palettes))
      } catch (err) {
        console.error('Ошибка сохранения:', err)
      }
    }
    
    return {
      searchQuery,
      sortBy,
      filterByType,
      exportingPalette,
      selectedFormat,
      exportFormats,
      filteredPalettes,
      exportCode,
      selectPalette,
      toggleFavorite,
      duplicatePalette,
      deletePalette,
      copyExportCode,
      downloadExport,
      searchByTag,
      clearSearch,
      closeExportModal
    }
  }
}
</script>