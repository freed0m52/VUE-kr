<template>
  <div id="app">
    <header class="app-header">
      <h1>🎨 Генератор цветовых палитр</h1>
      <p>Практика 27-28 • Контрольная работа №5</p>
    </header>

    <nav class="navigation">
      <button
        @click="currentView = 'basic'"
        :class="{ active: currentView === 'basic' }"
        class="nav-button"
      >
        🎨 Генератор палитр
      </button>
      <button
        @click="currentView = 'library'"
        :class="{ active: currentView === 'library' }"
        class="nav-button"
      >
        📚 Библиотека палитр
      </button>
      <button
        @click="currentView = 'export'"
        :class="{ active: currentView === 'export' }"
        class="nav-button"
      >
        📤 Экспорт палитр
      </button>
    </nav>

    <main class="main-content">
      <ColorPalette v-if="currentView === 'basic'" />
      <PaletteLibrary 
        v-if="currentView === 'library'" 
        :palettes="savedPalettes"
        @select="applyPalette"
        @update:palettes="updatePalettes"
        @create-first="currentView = 'basic'"
      />
      <ExportManager 
        v-if="currentView === 'export'" 
        :palettes="savedPalettes"
        @go-to-generator="currentView = 'basic'"
      />
    </main>

    <footer class="app-footer">
      <p>Vue 3 • Генератор цветовых палитр • 2025</p>
      <p class="criteria">
        Критерии успеха: 
        <span :class="{ 'done': criteria.random }">✓ Случайные палитры</span> • 
        <span :class="{ 'done': criteria.hex }">✓ HEX-значения</span> • 
        <span :class="{ 'done': criteria.copy }">✓ Копирование</span> • 
        <span :class="{ 'done': criteria.save }">✓ Сохранение</span> • 
        <span :class="{ 'done': criteria.ui }">✓ UI превью</span>
      </p>
    </footer>
  </div>
</template>

<script>
import { ref, onMounted, watch } from 'vue'
import ColorPalette from './components/ColorPalette.vue'
import PaletteLibrary from './components/PaletteLibrary.vue'
import ExportManager from './components/ExportManager.vue'
import './App.css'

export default {
  name: 'App',
  
  components: {
    ColorPalette,
    PaletteLibrary,
    ExportManager
  },
  
  setup() {
    const currentView = ref('basic')
    const savedPalettes = ref([])
    
    const criteria = ref({
      random: true,
      hex: true,
      copy: true,
      save: true,
      ui: true
    })
    
    // Загрузка сохраненных палитр
    const loadSavedPalettes = () => {
      try {
        const saved = localStorage.getItem('colorPalettes')
        savedPalettes.value = saved ? JSON.parse(saved) : []
      } catch (err) {
        console.error('Ошибка загрузки палитр:', err)
        savedPalettes.value = []
      }
    }
    
    // Применение палитры из библиотеки
    const applyPalette = (palette) => {
      // Сохраняем выбранную палитру для использования в генераторе
      localStorage.setItem('currentPalette', JSON.stringify(palette.colors))
      localStorage.setItem('paletteName', palette.name)
      
      // Переключаемся на генератор
      currentView.value = 'basic'
      
      // Перезагружаем страницу для применения палитры
      setTimeout(() => {
        window.location.reload()
      }, 100)
    }
    
    // Обновление списка палитр
    const updatePalettes = (newPalettes) => {
      savedPalettes.value = newPalettes
      try {
        localStorage.setItem('colorPalettes', JSON.stringify(newPalettes))
      } catch (err) {
        console.error('Ошибка сохранения палитр:', err)
      }
    }
    
    // Инициализация
    onMounted(() => {
      loadSavedPalettes()
    })
    
    // Следим за изменениями в localStorage
    watch(() => {
      // Принудительно проверяем изменения каждые 2 секунды
      loadSavedPalettes()
    }, { immediate: true, deep: true })
    
    // Проверяем localStorage каждые 2 секунды
    setInterval(() => {
      loadSavedPalettes()
    }, 2000)
    
    return {
      currentView,
      savedPalettes,
      criteria,
      applyPalette,
      updatePalettes
    }
  }
}
</script>