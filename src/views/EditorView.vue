<script setup>
import { ref, nextTick } from 'vue'

const text = ref('')
const textareaRef = ref(null)

// Font attribute states
const isBold = ref(false)
const isItalic = ref(false)
const isUnderline = ref(false)
const isStrikeout = ref(false)

// Alignment states
const alignment = ref('right') // Default to right for Arabic

// List states
const isBulletList = ref(false)
const isNumberList = ref(false)

// Indentation
const indentLevel = ref(0)

// Font size
const fontSize = ref('14pt')
const fontSizes = ['8pt', '9pt', '10pt', '11pt', '12pt', '14pt', '16pt', '18pt', '20pt', '24pt', '28pt', '32pt']

// Font color
const fontColor = ref('#000000')

// Toggle functions
const toggleBold = () => { isBold.value = !isBold.value }
const toggleItalic = () => { isItalic.value = !isItalic.value }
const toggleUnderline = () => { isUnderline.value = !isUnderline.value }
const toggleStrikeout = () => { isStrikeout.value = !isStrikeout.value }

const setAlignment = (align) => {
  alignment.value = align
}

const toggleBulletList = () => {
  isBulletList.value = !isBulletList.value
  if (isBulletList.value) isNumberList.value = false
}

const toggleNumberList = () => {
  isNumberList.value = !isNumberList.value
  if (isNumberList.value) isBulletList.value = false
}

const increaseIndent = () => {
  indentLevel.value = Math.min(indentLevel.value + 1, 4)
}

const decreaseIndent = () => {
  indentLevel.value = Math.max(indentLevel.value - 1, 0)
}

const clearText = () => {
  text.value = ''
}

// Handle tab key
const handleKeydown = (e) => {
  if (e.key === 'Tab') {
    e.preventDefault()
    increaseIndent()
  }
}

// Handle font size change
const setFontSize = (size) => {
  fontSize.value = size
}

// Handle color change
const setFontColor = (color) => {
  fontColor.value = color
}

// Compute text area style based on all attributes
const textAreaStyle = () => {
  const style = {
    fontFamily: '"Arabic Typesetting", serif',
    fontSize: fontSize.value,
    fontWeight: isBold.value ? 'bold' : 'normal',
    fontStyle: isItalic.value ? 'italic' : 'normal',
    textDecoration: [],
    color: fontColor.value,
    textAlign: alignment.value,
    paddingLeft: `${indentLevel.value * 30}px`,
    fontVariantLigatures: 'common-ligatures',
    fontKerning: 'normal'
  }
  
  if (isUnderline.value) style.textDecoration.push('underline')
  if (isStrikeout.value) style.textDecoration.push('line-through')
  
  if (style.textDecoration.length > 0) {
    style.textDecoration = style.textDecoration.join(' ')
  }
  
  return style
}

// Format selected text
const formatSelection = (format) => {
  if (!textareaRef.value) return
  
  const textarea = textareaRef.value
  const start = textarea.selectionStart
  const end = textarea.selectionEnd
  const selectedText = text.value.substring(start, end)
  
  let formattedText = ''
  
  switch(format) {
    case 'bullet':
      formattedText = selectedText.split('\n').map(line => `• ${line}`).join('\n')
      break
    case 'number':
      formattedText = selectedText.split('\n').map((line, i) => `${i + 1}. ${line}`).join('\n')
      break
    default:
      formattedText = selectedText
  }
  
  text.value = text.value.substring(0, start) + formattedText + text.value.substring(end)
  
  // Restore selection
  nextTick(() => {
    textarea.selectionStart = start
    textarea.selectionEnd = start + formattedText.length
  })
}
</script>

<template>
  <div class="editor-page">
    <!-- Toolbar: Full width, above header -->
    <div class="page-toolbar">
      <div class="toolbar">
        <!-- Font attributes -->
        <button @click="toggleBold" :class="{ active: isBold }" class="toolbar-button" title="Bold">B</button>
        <button @click="toggleItalic" :class="{ active: isItalic }" class="toolbar-button" title="Italic">I</button>
        <button @click="toggleUnderline" :class="{ active: isUnderline }" class="toolbar-button" title="Underline">U</button>
        <button @click="toggleStrikeout" :class="{ active: isStrikeout }" class="toolbar-button" title="Strikeout">S</button>
        
        <!-- Font size dropdown -->
        <select v-model="fontSize" @change="setFontSize(fontSize)" class="toolbar-select" title="Font Size">
          <option v-for="size in fontSizes" :value="size">{{ size }}</option>
        </select>
        
        <!-- Font color picker -->
        <input type="color" v-model="fontColor" @input="setFontColor(fontColor)" class="toolbar-color" title="Font Color">
        
        <!-- Separator -->
        <div class="toolbar-divider"></div>
        
        <!-- Alignment -->
        <button @click="setAlignment('left')" :class="{ active: alignment === 'left' }" class="toolbar-button" title="Align Left">≡</button>
        <button @click="setAlignment('center')" :class="{ active: alignment === 'center' }" class="toolbar-button" title="Align Center">≡</button>
        <button @click="setAlignment('right')" :class="{ active: alignment === 'right' }" class="toolbar-button" title="Align Right">≡</button>
        <button @click="setAlignment('justify')" :class="{ active: alignment === 'justify' }" class="toolbar-button" title="Justify">≡</button>
        
        <!-- Separator -->
        <div class="toolbar-divider"></div>
        
        <!-- Lists -->
        <button @click="toggleBulletList" :class="{ active: isBulletList }" class="toolbar-button" title="Bullet List">• List</button>
        <button @click="toggleNumberList" :class="{ active: isNumberList }" class="toolbar-button" title="Number List">1. List</button>
        
        <!-- Separator -->
        <div class="toolbar-divider"></div>
        
        <!-- Indentation -->
        <button @click="decreaseIndent" class="toolbar-button" title="Decrease Indent">←</button>
        <button @click="increaseIndent" class="toolbar-button" title="Increase Indent (Tab)">→</button>
        
        <!-- Separator -->
        <div class="toolbar-divider"></div>
        
        <!-- Clear -->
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
          ref="textareaRef"
          v-model="text" 
          placeholder="ادخل النص العربي هنا..."
          class="text-area"
          :style="textAreaStyle()"
          dir="rtl"
          @keydown="handleKeydown"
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
  border-bottom: 1px solid #ddd;
}

/* Toolbar for font attributes */
.toolbar {
  display: flex;
  gap: 5px;
  justify-content: flex-start;
  align-items: center;
  flex-wrap: wrap;
}

.toolbar-button {
  padding: 5px 10px;
  border: 1px solid #ddd;
  border-radius: 3px;
  background-color: #f8f9fa;
  cursor: pointer;
  font-weight: bold;
  transition: all 0.2s ease;
  min-width: 30px;
  text-align: center;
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

.toolbar-select {
  padding: 5px;
  border: 1px solid #ddd;
  border-radius: 3px;
  background-color: white;
  cursor: pointer;
  font-size: 0.9em;
}

.toolbar-color {
  width: 30px;
  height: 30px;
  padding: 2px;
  border: 1px solid #ddd;
  border-radius: 3px;
  cursor: pointer;
  background: none;
}

.toolbar-color::-webkit-color-swatch-wrapper {
  padding: 0;
}

.toolbar-color::-webkit-color-swatch {
  border: none;
  border-radius: 2px;
}

.toolbar-divider {
  width: 1px;
  height: 24px;
  background-color: #ddd;
  margin: 0 5px;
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
  /* Font attributes will be applied via :style binding */
  font-family: 'Arabic Typesetting', serif;
  font-size: 14pt;
  font-weight: normal;
  font-style: normal;
  font-variant-ligatures: common-ligatures;
  font-kerning: normal;
  outline: none;
  line-height: 1.5;
  white-space: pre-wrap;
  word-wrap: break-word;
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
