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
  <div class="editor-view">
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
  </div>
</template>

<style scoped>
.editor-view {
  max-width: 1000px;
  margin: 0 auto;
}

.editor-view h2 {
  font-size: 2rem;
  color: #333;
  margin-bottom: 1.5rem;
}

.editor-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

.input-section, .output-section {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.input-section h3, .output-section h3 {
  margin-bottom: 1rem;
  color: #444;
  font-size: 1.2rem;
}

.text-area {
  width: 100%;
  min-height: 300px;
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  resize: vertical;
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
  gap: 1rem;
  margin-top: 1rem;
}

.button {
  padding: 0.6rem 1.2rem;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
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

.output-box {
  min-height: 300px;
  padding: 1rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: #f8f9fa;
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

@media (max-width: 768px) {
  .editor-container {
    grid-template-columns: 1fr;
  }
}
</style>
