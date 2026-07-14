<script setup>
import { ref } from 'vue'

const text = ref('')
const processedText = ref('')

const processText = () => {
  // Placeholder for text processing logic
  // This will later connect to your Python backend
  processedText.value = text.value.toUpperCase()
}

const clearText = () => {
  text.value = ''
  processedText.value = ''
}
</script>

<template>
  <div class="editor-page">
    <!-- Header: 15px high, page-wide (1920px) -->
    <header class="editor-header"></header>
    
    <div class="editor-middle">
      <!-- Left gutter: 150px wide -->
      <aside class="left-gutter"></aside>
      
      <!-- Main edit area: 1620px wide (1920-150-150), 980px high -->
      <main class="main-edit-area">
        <h2>المحرر</h2>
        <div class="editor-container">
          <div class="input-section">
            <h3>النص الأصلي</h3>
            <textarea 
              v-model="text" 
              placeholder="ادخل النص العربي هنا..."
              class="text-area"
              dir="rtl"
            ></textarea>
            <div class="button-group">
              <button @click="processText" class="button process">معالجة النص</button>
              <button @click="clearText" class="button clear">مسح</button>
            </div>
          </div>
          <div class="output-section">
            <h3>النص المعالج</h3>
            <div class="output-box">
              <p v-if="processedText" dir="rtl">{{ processedText }}</p>
              <p v-else class="placeholder">سيظهر النص المعالج هنا</p>
            </div>
          </div>
        </div>
      </main>
      
      <!-- Right gutter: 150px wide -->
      <aside class="right-gutter"></aside>
    </div>
    
    <!-- Footer: page-wide (1920px) -->
    <footer class="editor-footer"></footer>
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
  font-family: 'Amiri', 'Traditional Arabic', serif;
  background-color: #f8f9fa;
  overflow: hidden;
}

/* Header: 15px high, page-wide */
.editor-header {
  width: 1920px;
  height: 15px;
  background-color: #667eea;
  flex-shrink: 0;
}

/* Middle section: contains gutters and main area */
.editor-middle {
  display: flex;
  width: 1920px;
  flex: 1;
  min-height: 0; /* Important for flex children to respect height */
}

/* Left gutter: 150px wide */
.left-gutter {
  width: 150px;
  background-color: #e9ecef;
  flex-shrink: 0;
}

/* Right gutter: 150px wide */
.right-gutter {
  width: 150px;
  background-color: #e9ecef;
  flex-shrink: 0;
}

/* Main edit area: 1620px wide (1920-150-150), 980px high */
.main-edit-area {
  width: 1620px;
  height: 980px;
  padding: 20px;
  background-color: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  overflow: auto;
}

.main-edit-area h2 {
  font-size: 1.8rem;
  color: #333;
  margin-bottom: 1rem;
}

/* Editor container: split into input and output */
.editor-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  height: calc(980px - 40px); /* 980px height - 20px padding top - 20px padding bottom */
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
}

.text-area {
  width: 100%;
  height: calc(100% - 60px); /* Height minus h3 and button group */
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  resize: none;
  font-family: 'Amiri', 'Traditional Arabic', serif;
  direction: rtl;
  text-align: right;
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
  height: calc(100% - 35px); /* Height minus h3 margin and padding */
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: #f8f9fa;
  overflow: auto;
}

.output-box p {
  margin: 0;
  font-size: 1rem;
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
}
</style>
