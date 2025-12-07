<template>
  <div class="export-manager">
    <header class="export-header">
      <h2>📤 Экспорт палитр</h2>
      <p>Экспортируйте ваши сохраненные палитры в различных форматах</p>
    </header>

    <div v-if="palettes.length > 0" class="export-content">
      <div class="palettes-list">
        <div class="list-header">
          <h3>Выберите палитру для экспорта</h3>
          <div class="list-actions">
            <!-- Кнопки расположены вертикально -->
            <div class="action-buttons-vertical">
              <button @click="selectAll" class="action-btn select-all">
                {{ allSelected ? 'Снять выделение' : 'Выбрать все' }}
              </button>
              <button @click="exportSelected" class="action-btn export-selected" :disabled="selectedPalettes.length === 0">
                📤 Экспорт выбранных ({{ selectedPalettes.length }})
              </button>
            </div>
          </div>
        </div>

        <div class="palettes-grid">
          <div
            v-for="palette in palettes"
            :key="palette.id"
            class="palette-export-card"
            :class="{ selected: selectedPalettes.includes(palette.id) }"
            @click="togglePaletteSelection(palette.id)"
          >
            <div class="palette-preview">
              <div
                v-for="color in palette.colors.slice(0, 6)"
                :key="color.hex"
                class="preview-color"
                :style="{ backgroundColor: color.hex }"
                :title="color.hex"
              ></div>
            </div>
            
            <div class="palette-info">
              <h4>{{ palette.name }}</h4>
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
            </div>
            
            <div class="selection-indicator">
              <div class="checkmark" v-if="selectedPalettes.includes(palette.id)">✓</div>
            </div>
          </div>
        </div>
      </div>

      <div class="export-options">
        <h3>Настройки экспорта</h3>
        
        <div class="options-grid">
          <div class="option-group">
            <label class="option-label">Формат экспорта</label>
            <div class="format-options">
              <button
                v-for="format in exportFormats"
                :key="format.value"
                @click="exportFormat = format.value"
                :class="{ active: exportFormat === format.value }"
                class="format-btn"
              >
                {{ format.icon }} {{ format.label }}
              </button>
            </div>
          </div>

          <div class="option-group">
            <label class="option-label">Режим экспорта</label>
            <div class="export-mode">
              <button
                v-for="mode in exportModes"
                :key="mode.value"
                @click="exportMode = mode.value"
                :class="{ active: exportMode === mode.value }"
                class="mode-btn"
              >
                {{ mode.icon }} {{ mode.label }}
              </button>
            </div>
          </div>

          <div class="option-group">
            <label class="option-label">Дополнительные опции</label>
            <div class="additional-options">
              <label class="checkbox-option">
                <input type="checkbox" v-model="includeMetadata">
                <span>Включить метаданные</span>
              </label>
              <label class="checkbox-option">
                <input type="checkbox" v-model="minifyOutput">
                <span>Минифицировать вывод</span>
              </label>
              <label class="checkbox-option">
                <input type="checkbox" v-model="includeComments">
                <span>Включить комментарии</span>
              </label>
            </div>
          </div>
        </div>
      </div>

      <div class="export-preview" v-if="exportPreview">
        <h3>Предпросмотр экспорта</h3>
        <div class="preview-container">
          <div class="preview-header">
            <span class="preview-title">Код экспорта</span>
            <button @click="copyExportCode" class="copy-preview-btn">
              📋 Копировать код
            </button>
          </div>
          <pre class="preview-code">{{ exportPreview }}</pre>
        </div>
      </div>
    </div>

    <div v-else class="empty-state">
      <div class="empty-icon">📤</div>
      <h3>Нет сохраненных палитр</h3>
      <p>Сохраните палитры в генераторе, чтобы экспортировать их</p>
      <button @click="$emit('go-to-generator')" class="create-btn">
        🎨 Перейти к генератору
      </button>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch } from 'vue'

export default {
  name: 'ExportManager',
  
  props: {
    palettes: {
      type: Array,
      default: () => []
    }
  },
  
  emits: ['go-to-generator'],
  
  setup(props) {
    // Реактивные переменные
    const selectedPalettes = ref([])
    const exportFormat = ref('css')
    const exportMode = ref('single')
    const includeMetadata = ref(true)
    const minifyOutput = ref(false)
    const includeComments = ref(true)
    
    // Форматы экспорта
    const exportFormats = [
      { value: 'css', label: 'CSS Variables', icon: '🎨' },
      { value: 'scss', label: 'SCSS Variables', icon: '⚡' },
      { value: 'json', label: 'JSON', icon: '📊' },
      { value: 'svg', label: 'SVG Градиент', icon: '🖼️' },
      { value: 'tailwind', label: 'Tailwind Config', icon: '🌊' }
    ]
    
    // Режимы экспорта
    const exportModes = [
      { value: 'single', label: 'Отдельные файлы', icon: '📄' },
      { value: 'combined', label: 'Объединенный файл', icon: '📚' }
    ]
    
    // Вычисляемые свойства
    const allSelected = computed(() => {
      return props.palettes.length > 0 && 
             selectedPalettes.value.length === props.palettes.length
    })
    
    const selectedPalettesData = computed(() => {
      return props.palettes.filter(p => selectedPalettes.value.includes(p.id))
    })
    
    const exportPreview = computed(() => {
      if (selectedPalettesData.value.length === 0) return null
      
      if (exportMode.value === 'single' && selectedPalettesData.value.length > 1) {
        return `/* Экспорт ${selectedPalettesData.value.length} палитр */\n\nВыбрано несколько палитр. В режиме "Отдельные файлы" каждая палитра будет экспортирована в отдельный файл.`
      }
      
      const palette = selectedPalettesData.value[0]
      
      switch (exportFormat.value) {
        case 'css':
          let css = includeComments.value ? `/* CSS Variables для "${palette.name}" */\n` : ''
          css += `:root {\n`
          palette.colors.forEach((color, i) => {
            const comment = includeComments.value ? ` /* Цвет ${i + 1} */` : ''
            css += `  --${palette.name.toLowerCase().replace(/\s+/g, '-')}-color-${i + 1}: ${color.hex};${comment}\n`
          })
          css += `}`
          
          if (includeMetadata.value) {
            css += `\n\n/* Метаданные */\n`
            css += `/* Название: ${palette.name} */\n`
            css += `/* Количество цветов: ${palette.colors.length} */\n`
            css += `/* Дата создания: ${palette.date} */`
          }
          
          return minifyOutput.value ? css.replace(/\n\s*/g, ' ') : css
        
        case 'scss':
          let scss = includeComments.value ? `/* SCSS Variables для "${palette.name}" */\n` : ''
          palette.colors.forEach((color, i) => {
            const comment = includeComments.value ? ` // Цвет ${i + 1}` : ''
            scss += `$${palette.name.toLowerCase().replace(/\s+/g, '-')}-color-${i + 1}: ${color.hex};${comment}\n`
          })
          
          if (includeMetadata.value) {
            scss += `\n// Метаданные\n`
            scss += `// Название: ${palette.name}\n`
            scss += `// Количество цветов: ${palette.colors.length}\n`
            scss += `// Дата создания: ${palette.date}`
          }
          
          return minifyOutput.value ? scss.replace(/\n\s*/g, ' ') : scss
        
        case 'json':
          const jsonData = {
            palette: {
              name: palette.name,
              colors: palette.colors,
              metadata: includeMetadata.value ? {
                colorCount: palette.colors.length,
                created: palette.date,
                tags: palette.tags || []
              } : undefined
            }
          }
          
          return minifyOutput.value 
            ? JSON.stringify(jsonData) 
            : JSON.stringify(jsonData, null, 2)
        
        case 'svg':
          const colors = palette.colors.map(c => c.hex)
          const percentage = 100 / (colors.length - 1)
          
          let svg = `<svg width="800" height="100" viewBox="0 0 800 100" xmlns="http://www.w3.org/2000/svg">\n`
          svg += `  <defs>\n`
          svg += `    <linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="0%">\n`
          colors.forEach((color, i) => {
            svg += `      <stop offset="${i * percentage}%" stop-color="${color}" />\n`
          })
          svg += `    </linearGradient>\n`
          svg += `  </defs>\n`
          svg += `  <rect width="800" height="100" fill="url(#gradient)" rx="8"/>\n`
          
          if (includeComments.value && includeMetadata.value) {
            svg += `  <!-- ${palette.name} - ${palette.colors.length} цветов -->\n`
          }
          
          svg += `</svg>`
          
          return minifyOutput.value ? svg.replace(/\n\s*/g, ' ') : svg
        
        case 'tailwind':
          let tailwind = `// tailwind.config.js\n`
          tailwind += `module.exports = {\n`
          tailwind += `  theme: {\n`
          tailwind += `    extend: {\n`
          tailwind += `      colors: {\n`
          tailwind += `        '${palette.name.toLowerCase().replace(/\s+/g, '-')}': {\n`
          palette.colors.forEach((color, i) => {
            const comment = includeComments.value ? ` // Цвет ${i + 1}` : ''
            tailwind += `          ${i + 1}: '${color.hex}',${comment}\n`
          })
          tailwind += `        }\n`
          tailwind += `      }\n`
          tailwind += `    }\n`
          tailwind += `  }\n`
          tailwind += `}\n`
          
          return minifyOutput.value ? tailwind.replace(/\n\s*/g, ' ') : tailwind
        
        default:
          return ''
      }
    })
    
    // Методы
    const togglePaletteSelection = (paletteId) => {
      const index = selectedPalettes.value.indexOf(paletteId)
      if (index > -1) {
        selectedPalettes.value.splice(index, 1)
      } else {
        selectedPalettes.value.push(paletteId)
      }
    }
    
    const selectAll = () => {
      if (allSelected.value) {
        selectedPalettes.value = []
      } else {
        selectedPalettes.value = props.palettes.map(p => p.id)
      }
    }
    
    const exportSelected = () => {
      if (selectedPalettesData.value.length === 0) {
        alert('❌ Выберите хотя бы одну палитру для экспорта')
        return
      }
      
      if (exportMode.value === 'single') {
        // Экспорт каждой палитры в отдельный файл
        selectedPalettesData.value.forEach(palette => {
          const content = generateExportContent(palette)
          downloadFile(content, `${palette.name}.${exportFormat.value}`)
        })
        alert(`✅ Экспортировано ${selectedPalettesData.value.length} палитр`)
      } else {
        // Экспорт всех палитр в один файл
        const content = generateCombinedExport()
        downloadFile(content, `palettes-export.${exportFormat.value}`)
        alert('✅ Все палитры экспортированы в один файл')
      }
    }
    
    const generateExportContent = (palette) => {
      // Генерация контента для одной палитры
      switch (exportFormat.value) {
        case 'css':
          return `/* ${palette.name} */\n:root {\n${palette.colors.map((c, i) => `  --color-${i + 1}: ${c.hex};`).join('\n')}\n}`
        case 'scss':
          return `// ${palette.name}\n${palette.colors.map((c, i) => `$color-${i + 1}: ${c.hex};`).join('\n')}`
        case 'json':
          return JSON.stringify({ name: palette.name, colors: palette.colors }, null, 2)
        case 'svg':
          return `<svg>${palette.colors.map(c => c.hex).join(';')}</svg>`
        default:
          return ''
      }
    }
    
    const generateCombinedExport = () => {
      // Генерация контента для всех палитр
      switch (exportFormat.value) {
        case 'css':
          return selectedPalettesData.value.map(p => 
            `/* ${p.name} */\n:root {\n${p.colors.map((c, i) => `  --${p.name.toLowerCase()}-color-${i + 1}: ${c.hex};`).join('\n')}\n}`
          ).join('\n\n')
        case 'json':
          return JSON.stringify(
            selectedPalettesData.value.map(p => ({ name: p.name, colors: p.colors })), 
            null, 2
          )
        default:
          return selectedPalettesData.value.map(p => `/* ${p.name} */\n${p.colors.map(c => c.hex).join(', ')}`).join('\n\n')
      }
    }
    
    const downloadFile = (content, filename) => {
      const blob = new Blob([content], { 
        type: exportFormat.value === 'json' ? 'application/json' : 'text/plain' 
      })
      const url = URL.createObjectURL(blob)
      const a = document.createElement('a')
      a.href = url
      a.download = filename
      document.body.appendChild(a)
      a.click()
      document.body.removeChild(a)
      URL.revokeObjectURL(url)
    }
    
    const copyExportCode = async () => {
      if (!exportPreview.value) {
        alert('❌ Нет данных для копирования')
        return
      }
      
      try {
        await navigator.clipboard.writeText(exportPreview.value)
        alert('✅ Код экспорта скопирован в буфер обмена!')
      } catch (err) {
        console.error('Ошибка копирования:', err)
        alert('❌ Ошибка при копировании')
      }
    }
    
    // Следим за изменениями выбранных палитр
    watch(selectedPalettesData, () => {
      // Если выбрана только одна палитра, показываем превью
      if (selectedPalettesData.value.length !== 1) {
        // Можно скрыть превью или показать общее сообщение
      }
    })
    
    return {
      selectedPalettes,
      exportFormat,
      exportMode,
      includeMetadata,
      minifyOutput,
      includeComments,
      exportFormats,
      exportModes,
      allSelected,
      selectedPalettesData,
      exportPreview,
      togglePaletteSelection,
      selectAll,
      exportSelected,
      copyExportCode
    }
  }
}
</script>

<style scoped>
.export-manager {
  padding: 2rem;
  background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
  min-height: 100vh;
}

.export-header {
  text-align: center;
  margin-bottom: 3rem;
}

.export-header h2 {
  font-size: 2.5rem;
  color: #2d3748;
  margin-bottom: 1rem;
}

.export-header p {
  color: #718096;
  font-size: 1.1rem;
}

.list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.list-header h3 {
  color: #2d3748;
  font-size: 1.5rem;
}

/* Вертикальное расположение кнопок */
.action-buttons-vertical {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  min-width: 250px;
}

.action-btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  width: 100%;
}

.action-btn.select-all {
  background: #edf2f7;
  color: #4a5568;
  border: 2px solid #e2e8f0;
}

.action-btn.export-selected {
  background: linear-gradient(135deg, #48bb78 0%, #38a169 100%);
  color: white;
  border: none;
}

.action-btn.export-selected:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.action-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.1);
}

.action-btn.select-all:hover {
  background: #e2e8f0;
  border-color: #cbd5e0;
}

.palettes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.palette-export-card {
  background: white;
  border-radius: 16px;
  padding: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2px solid #e2e8f0;
  position: relative;
}

.palette-export-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.1);
  border-color: #cbd5e0;
}

.palette-export-card.selected {
  border-color: #48bb78;
  background: #f0fff4;
}

.palette-preview {
  display: flex;
  height: 60px;
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 1rem;
}

.preview-color {
  flex: 1;
}

.palette-info h4 {
  font-size: 1.1rem;
  color: #2d3748;
  margin-bottom: 0.5rem;
}

.palette-meta {
  display: flex;
  gap: 1rem;
  font-size: 0.875rem;
  color: #718096;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.selection-indicator {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: #48bb78;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: bold;
}

.export-options {
  background: white;
  border-radius: 20px;
  padding: 2rem;
  margin-bottom: 2rem;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.05);
}

.export-options h3 {
  color: #2d3748;
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
}

.options-grid {
  display: grid;
  gap: 2rem;
}

.option-group {
  margin-bottom: 1.5rem;
}

.option-label {
  display: block;
  font-weight: 600;
  color: #4a5568;
  margin-bottom: 1rem;
}

.format-options, .export-mode {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.format-btn, .mode-btn {
  padding: 0.75rem 1.25rem;
  background: #edf2f7;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.875rem;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.format-btn:hover, .mode-btn:hover {
  background: #e2e8f0;
  border-color: #cbd5e0;
}

.format-btn.active, .mode-btn.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: transparent;
}

.additional-options {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.checkbox-option {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  color: #4a5568;
}

.checkbox-option input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.export-preview {
  background: white;
  border-radius: 20px;
  padding: 2rem;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.05);
}

.export-preview h3 {
  color: #2d3748;
  margin-bottom: 1.5rem;
  font-size: 1.3rem;
}

.preview-container {
  background: #1a202c;
  border-radius: 12px;
  overflow: hidden;
}

.preview-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 1.5rem;
  background: rgba(0, 0, 0, 0.2);
  border-bottom: 1px solid #2d3748;
}

.preview-title {
  font-weight: 600;
  color: #e2e8f0;
  font-size: 0.875rem;
}

.copy-preview-btn {
  padding: 0.5rem 1rem;
  background: #4299e1;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  font-size: 0.75rem;
  transition: all 0.3s ease;
}

.copy-preview-btn:hover {
  background: #3182ce;
  transform: translateY(-2px);
}

.preview-code {
  padding: 1.5rem;
  margin: 0;
  color: #e2e8f0;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.875rem;
  line-height: 1.6;
  overflow-x: auto;
  max-height: 300px;
  overflow-y: auto;
}

.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 20px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.05);
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 1.5rem;
  opacity: 0.5;
}

.empty-state h3 {
  color: #2d3748;
  margin-bottom: 0.5rem;
  font-size: 1.5rem;
}

.empty-state p {
  color: #718096;
  margin-bottom: 2rem;
}

.create-btn {
  padding: 1rem 2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.create-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(102, 126, 234, 0.3);
}

/* Адаптивность */
@media (max-width: 768px) {
  .list-header {
    flex-direction: column;
    align-items: stretch;
    text-align: center;
  }
  
  .action-buttons-vertical {
    width: 100%;
  }
  
  .palettes-grid {
    grid-template-columns: 1fr;
  }
  
  .format-options, .export-mode {
    flex-direction: column;
  }
  
  .format-btn, .mode-btn {
    width: 100%;
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .export-manager {
    padding: 1rem;
  }
  
  .export-header h2 {
    font-size: 2rem;
  }
  
  .action-btn {
    padding: 0.75rem 1rem;
    font-size: 0.875rem;
  }
}
</style>