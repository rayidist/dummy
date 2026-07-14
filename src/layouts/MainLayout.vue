<script setup>
import { RouterView } from 'vue-router'
</script>

<template>
  <div class="app-layout">
    <!-- Header with Arabic text -->
    <header class="header">
      <div class="header-content">
        <h1>معالج الكلمات العربية</h1>
        <nav class="nav">
          <RouterLink to="/" class="nav-link">الرئيسية</RouterLink>
          <RouterLink to="/editor" class="nav-link">المحرر</RouterLink>
          <RouterLink to="/about" class="nav-link">من نحن</RouterLink>
        </nav>
      </div>
    </header>

    <!-- Main content area -->
    <main class="main-content">
      <RouterView />
    </main>

    <!-- Footer -->
    <footer class="footer">
      <p>© 2024 معالج الكلمات العربية. جميع الحقوق محفوظة.</p>
    </footer>
  </div>
</template>

<style scoped>
.app-layout {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  direction: rtl;
  text-align: right;
}

.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 1.5rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header h1 {
  margin: 0;
  font-size: 1.8rem;
}

.nav {
  display: flex;
  gap: 1.5rem;
}

.nav-link {
  color: white;
  text-decoration: none;
  font-size: 1.1rem;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: background-color 0.3s ease;
}

.nav-link:hover {
  background-color: rgba(255, 255, 255, 0.2);
}

.nav-link.router-link-exact-active {
  background-color: rgba(255, 255, 255, 0.3);
  font-weight: bold;
}

.main-content {
  flex: 1;
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.footer {
  background: #f8f9fa;
  padding: 1rem;
  text-align: center;
  border-top: 1px solid #e9ecef;
  direction: rtl;
}
</style>
