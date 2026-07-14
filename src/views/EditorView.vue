<script setup>
import { ref, nextTick, watch, computed } from 'vue'

const text = ref('')
const textareaRef = ref(null)

// File state
const currentFile = ref(null)
const isModified = ref(false)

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

// File Operations
const newFile = () => {
  if (isModified.value && !confirm('You have unsaved changes. Create new file anyway?')) {
    return
  }
  text.value = ''
  currentFile.value = null
  isModified.value = false
  resetFormatting()
}

const openFile = async () => {
  const input = document.createElement('input')
  input.type = 'file'
  input.accept = '.txt,.rtf,.docx,.md'
  
  input.addEventListener('change', async (event) => {
    const file = event.target.files[0]
    if (!file) return
    
    try {
      const content = await file.text()
      text.value = content
      currentFile.value = file
      isModified.value = false
    } catch (error) {
      alert('Error opening file: ' + error.message)
    }
  })
  
  input.click()
}

const saveFile = async () => {
  if (!currentFile.value) {
    saveFileAs()
    return
  }
  
  try {
    const blob = new Blob([text.value], { type: 'text/plain;charset=utf-8' })
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = currentFile.value.name
    document.body.appendChild(a)
    a.click()
    document.body.removeChild(a)
    URL.revokeObjectURL(url)
    isModified.value = false
  } catch (error) {
    alert('Error saving file: ' + error.message)
  }
}

const saveFileAs = async () => {
  const fileName = prompt('Enter file name:', currentFile.value?.name || 'document.txt')
  if (!fileName) return
  
  try {
    const blob = new Blob([text.value], { type: 'text/plain;charset=utf-8' })
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = fileName
    document.body.appendChild(a)
    a.click()
    document.body.removeChild(a)
    URL.revokeObjectURL(url)
    
    currentFile.value = { name: fileName }
    isModified.value = false
  } catch (error) {
    alert('Error saving file: ' + error.message)
  }
}

const exitEditor = () => {
  if (isModified.value && !confirm('You have unsaved changes. Exit anyway?')) {
    return
  }
  window.location.hash = '/'
}

// Toggle functions
const toggleBold = () => { isBold.value = !isBold.value; markModified() }
const toggleItalic = () => { isItalic.value = !isItalic.value; markModified() }
const toggleUnderline = () => { isUnderline.value = !isUnderline.value; markModified() }
const toggleStrikeout = () => { isStrikeout.value = !isStrikeout.value; markModified() }

const setAlignment = (align) => {
  alignment.value = align
  markModified()
}

const toggleBulletList = () => {
  isBulletList.value = !isBulletList.value
  if (isBulletList.value) isNumberList.value = false
  markModified()
}

const toggleNumberList = () => {
  isNumberList.value = !isNumberList.value
  if (isNumberList.value) isBulletList.value = false
  markModified()
}

const increaseIndent = () => {
  indentLevel.value = Math.min(indentLevel.value + 1, 4)
  markModified()
}

const decreaseIndent = () => {
  indentLevel.value = Math.max(indentLevel.value - 1, 0)
  markModified()
}

const clearText = () => {
  text.value = ''
  markModified()
}

const setFontSize = (size) => {
  fontSize.value = size
  markModified()
}

const setFontColor = (color) => {
  fontColor.value = color
  markModified()
}

const resetFormatting = () => {
  isBold.value = false
  isItalic.value = false
  isUnderline.value = false
  isStrikeout.value = false
  alignment.value = 'right'
  isBulletList.value = false
  isNumberList.value = false
  indentLevel.value = 0
  fontSize.value = '14pt'
  fontColor.value = '#000000'
}

const markModified = () => {
  isModified.value = true
}

// Handle tab key
const handleKeydown = (e) => {
  if (e.key === 'Tab') {
    e.preventDefault()
    increaseIndent()
  }
  isModified.value = true
}

// Compute text area style
const textAreaStyle = computed(() => {
  const style = {
    fontFamily: '"Arabic Typesetting", serif',
    fontSize: fontSize.value,
    fontWeight: isBold.value ? 'bold' : 'normal',
    fontStyle: isItalic.value ? 'italic' : 'normal',
    color: fontColor.value,
    textAlign: alignment.value,
    paddingLeft: `${indentLevel.value * 30}px`,
    fontVariantLigatures: 'common-ligatures',
    fontKerning: 'normal'
  }
  
  const textDecorations = []
  if (isUnderline.value) textDecorations.push('underline')
  if (isStrikeout.value) textDecorations.push('line-through')
  
  if (textDecorations.length > 0) {
    style.textDecoration = textDecorations.join(' ')
  }
  
  return style
})

// Watch for text changes
watch(text, () => {
  if (currentFile.value) {
    isModified.value = true
  }
}, { deep: true })
</script>

<template>
  <div class="editor-page">
    <!-- Toolbar: Full width, above header -->
    <div class="page-toolbar">
      <div class="toolbar">
        <!-- File Operations -->
        <button @click="newFile" class="toolbar-button" title="New File (Ctrl+N)">New</button>
        <button @click="openFile" class="toolbar-button" title="Open File (Ctrl+O)">Open</button>
        <button @click="saveFile" class="toolbar-button" :disabled="!text" title="Save (Ctrl+S)">Save</button>
        <button @click="saveFileAs" class="toolbar-button" :disabled="!text" title="Save As">Save As</button>
        <button @click="exitEditor" class="toolbar-button" title="Exit">Exit</button>
        
        <!-- Separator -->
        <div class="toolbar-divider"></div>
        
        <!-- Font attributes -->
        <button @click="toggleBold" :class="{ active: isBold }" class="toolbar-button" title="Bold (Ctrl+B)">B</button>
        <button @click="toggleItalic" :class="{ active: isItalic }" class="toolbar-button" title="Italic (Ctrl+I)">I</button>
        <button @click="toggleUnderline" :class="{ active: isUnderline }" class="toolbar-button" title="Underline (Ctrl+U)">U</button>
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
      
      <!-- Status bar showing current file and modification status -->
      <div class="status-bar">
        <span class="status-text">
          {{ currentFile?.name || 'Untitled' }} - {{ isModified ? 'Modified' : 'Saved' }}
        </span>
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
          :style="textAreaStyle"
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

.toolbar-button:hover:not(:disabled) {
  background-color: #e9ecef;
}

.toolbar-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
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

/* Status bar */
.status-bar {
  width: 100%;
  padding: 3px 10px;
  background-color: #e9ecef;
  border-top: 1px solid #ddd;
  font-size: 0.8em;
  color: #666;
  direction: ltr;
  text-align: left;
}

.status-text {
  font-family: 'Simplified Arabic', 'Traditional Arabic', sans-serif;
  font-size: 10pt;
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
