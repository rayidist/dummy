<script setup>
import { ref } from 'vue'

const text = ref('')
const processedText = ref('')

// Font attribute states
const isBold = ref(false)
const isItalic = ref(false)
const isUnderline = ref(false)
const isStrikeout = ref(false)

const toggleBold = () => { isBold.value = !isBold.value }
const toggleItalic = () => { isItalic.value = !isItalic.value }
const toggleUnderline = () => { isUnderline.value = !isUnderline.value }
const toggleStrikeout = () => { isStrikeout.value = !isStrikeout.value }

const processText = () => {
  processedText.value = text.value
}

const clearText = () => {
  text.value = ''
  processedText.value = ''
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
        <div class="editor-container">
          <div class="input-section">
            <h3>النص الأصلي</h3>
            <textarea 
              v-model="text" 
              placeholder="ادخل النص العربي هنا..."
              class="text-area"
              :style="textAreaStyle()"
              dir="rtl"
            ></textarea>
            <div class="button-group">
              <button @click="processText" class="button process">معالجة النص</button>
              <button @click="clearText" class="button clear">مسح</button>
            </div>
          </div>
          <div class="output-section">
            <h3>النص المعالج</h3>
            <div class="output-box" :style="textAreaStyle()">
              <p v-if="processedText" dir="rtl">{{ processedText }}</p>
              <p v-else class="placeholder">سيظهر النص المعالج هنا</p>
            </div>
          </div>
        </div>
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
  padding: 20px;
  background-color: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

/* Editor container: split into input and output */
.editor-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  height: calc(980px - 20px - 20px); /* 980px height - 20px padding top - 20px padding bottom */
}

.input-section, .output-section {
  background: white;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 4px;
  overflow: auto;
}

.input-section h3, .output-section h3 {
  margin-bottom: 10px;
  color: #444;
  font-size: 1.1rem;
  font-family: 'Simplified Arabic', 'Traditional Arabic', sans-serif;
}

.text-area {
  width: 100%;
  height: calc(100% - 60px);
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14pt;
  resize: none;
  direction: rtl;
  text-align: right;
  /* Font attributes will be applied via :style binding */
  font-family: 'Arabic Typesetting', serif;
  font-weight: normal;
  font-style: normal;
  font-variant-ligatures: common-ligatures;
  font-kerning: normal;
}

.text-area:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 2px rgba(102, 126, 234, 0.2);
}

.button-group {
  display: flex;
  gap: 10px;
  margin-top: 10px;
}

.button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 4px;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.button.process {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.button.process:hover {
  opacity: 0.9;
  transform: translateY(-1px);
}

.button.clear {
  background: #f8f9fa;
  color: #666;
  border: 1px solid #ddd;
}

.button.clear:hover {
  background: #e9ecef;
}

.output-section {
  height: 100%;
}

.output-box {
  height: calc(100% - 35px);
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: #f8f9fa;
  overflow: auto;
  font-family: 'Arabic Typesetting', serif;
  font-size: 14pt;
  direction: rtl;
  text-align: right;
  font-variant-ligatures: common-ligatures;
  font-kerning: normal;
}

.output-box p {
  margin: 0;
  font-size: 14pt;
  line-height: 1.6;
  color: #333;
}

.placeholder {
  color: #999;
  font-style: italic;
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
