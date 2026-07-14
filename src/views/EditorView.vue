<script setup>
import { ref } from 'vue'

const text = ref('')

// Font attribute states
const isBold = ref(false)
const isItalic = ref(false)
const isUnderline = ref(false)
const isStrikeout = ref(false)

const toggleBold = () => { isBold.value = !isBold.value }
const toggleItalic = () => { isItalic.value = !isItalic.value }
const toggleUnderline = () => { isUnderline.value = !isUnderline.value }
const toggleStrikeout = () => { isStrikeout.value = !isStrikeout.value }

const clearText = () => {
  text.value = ''
}

// Compute text area style based on font attributes
const textAreaStyle = () => {
  const style = {
    fontFamily: '"Arabic Typesetting", serif',
    fontSize: '14pt',
    fontWeight: isBold.value ? 'bold' : 'normal',
    fontStyle: isItalic.value ? 'italic' : 'normal',
    textDecoration: []
  }
  
  if (isUnderline.value) style.textDecoration.push('underline')
  if (isStrikeout.value) style.textDecoration.push('line-through')
  
  if (style.textDecoration.length > 0) {
    style.textDecoration = style.textDecoration.join(' ')
  }
  
  // Enable kerning, ligatures, and diacritics support
  style.fontVariantLigatures = 'common-ligatures'
  style.fontKerning = 'normal'
  
  return style
}
</script>

<template>
  <div class="editor-page">
    <!-- Toolbar: Full width, above header -->
    <div class="page-toolbar">
      <div class="toolbar">
        <button @click="toggleBold" :class="{ active: isBold }" class="toolbar-button" title="Bold">B</button>
        <button @click="toggleItalic" :class="{ active: isItalic }" class="toolbar-button" title="Italic">I</button>
        <button @click="toggleUnderline" :class="{ active: isUnderline }" class="toolbar-button" title="Underline">U</button>
        <button @click="toggleStrikeout" :class="{ active: isStrikeout }" class="toolbar-button" title="Strikeout">S</button>
        <button @click="clearText" class="toolbar-button clear" title="Clear">×</button>
      </div>
    </div>

    <!-- Header: 15px high, page-wide (1920px), Simplified Arabic 12pt normal dark blue -->
    <header class="editor-header">
      <span class="header-text">معالج الكلمات العربية</span>
    </header>
    
    <div class="editor-middle">
      <!-- Left gutter: 150px wide, Simplified Arabic 12pt normal dark blue -->
      <aside class="left-gutter">
        <div class="gutter-content">
          <span class="gutter-text">الأدوات</span>
        </div>
      </aside>
      
      <!-- Main edit area: 1620px wide (1920-150-150), 980px high -->
      <main class="main-edit-area">
        <!-- Single text area for word processing -->
        <textarea 
          v-model="text" 
          placeholder="ادخل النص العربي هنا..."
          class="text-area"
          :style="textAreaStyle()"
          dir="rtl"
        ></textarea>
      </main>
      
      <!-- Right gutter: 150px wide, Simplified Arabic 12pt normal dark blue -->
      <aside class="right-gutter">
        <div class="gutter-content">
          <span class="gutter-text">المعلومات</span>
        </div>
      </aside>
    </div>
    
    <!-- Footer: page-wide (1920px), Simplified Arabic 12pt normal dark blue -->
    <footer class="editor-footer">
      <span class="footer-text">© 2024 معالج الكلمات العربية</span>
    </footer>
  </div>
</template>

<style scoped>
/* Full HD: 1920x1080 */
.editor-page {
  position: fixed;
  width: 1920px;
  height: 1080px;
  top: 0;
  left: 0;
  display: flex;
  flex-direction: column;
  direction: rtl;
  text-align: right;
  margin: 0;
  padding: 0;
  overflow: hidden;
}

/* Page toolbar: Full width, above header */
.page-toolbar {
  width: 1920px;
  height: auto;
  background-color: #f0f0f0;
  flex-shrink: 0;
  direction: ltr;
  padding: 5px 10px;
}

/* Toolbar for font attributes */
.toolbar {
  display: flex;
  gap: 5px;
  justify-content: flex-start;
}

.toolbar-button {
  padding: 5px 10px;
  border: 1px solid #ddd;
  border-radius: 3px;
  background-color: #f8f9fa;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.2s ease;
}

.toolbar-button:hover {
  background-color: #e9ecef;
}

.toolbar-button.active {
  background-color: #667eea;
  color: white;
  border-color: #667eea;
}

.toolbar-button.clear {
  font-weight: normal;
  font-size: 1.2em;
}

/* Header: 15px high, page-wide */
.editor-header {
  width: 1920px;
  height: 15px;
  background-color: #667eea;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding-right: 10px;
}

.header-text {
  font-family: 'Simplified Arabic', 'Traditional Arabic', sans-serif;
  font-size: 12pt;
  font-weight: normal;
  color: #00008b; /* Dark blue */
  direction: rtl;
}

/* Middle section: contains gutters and main area */
.editor-middle {
  display: flex;
  width: 1920px;
  flex: 1;
  min-height: 0;
}

/* Left gutter: 150px wide */
.left-gutter {
  width: 150px;
  background-color: #e9ecef;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding-right: 10px;
}

/* Right gutter: 150px wide */
.right-gutter {
  width: 150px;
  background-color: #e9ecef;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  padding-left: 10px;
}

.gutter-content {
  width: 100%;
  text-align: right;
}

.gutter-text {
  font-family: 'Simplified Arabic', 'Traditional Arabic', sans-serif;
  font-size: 12pt;
  font-weight: normal;
  color: #00008b; /* Dark blue */
  direction: rtl;
  display: block;
}

/* Main edit area: 1620px wide (1920-150-150), 980px high */
.main-edit-area {
  width: 1620px;
  height: 980px;
  padding: 0;
  background-color: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

/* Single text area for word processing */
.text-area {
  width: 100%;
  height: 100%;
  padding: 20px;
  border: none;
  resize: none;
  direction: rtl;
  text-align: right;
  /* Font attributes will be applied via :style binding */
  font-family: 'Arabic Typesetting', serif;
  font-size: 14pt;
  font-weight: normal;
  font-style: normal;
  font-variant-ligatures: common-ligatures;
  font-kerning: normal;
  outline: none;
}

.text-area:focus {
  border: none;
  box-shadow: none;
}

/* Footer: page-wide (1920px) */
.editor-footer {
  width: 1920px;
  height: 15px;
  background-color: #667eea;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding-right: 10px;
}

.footer-text {
  font-family: 'Simplified Arabic', 'Traditional Arabic', sans-serif;
  font-size: 12pt;
  font-weight: normal;
  color: #00008b; /* Dark blue */
  direction: rtl;
}
</style>
