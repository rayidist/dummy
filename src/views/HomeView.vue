<script setup>
</script>

<template>
  <div class="home-view">
    <h2>مرحبًا بك في معالج الكلمات العربية</h2>
    <p>
      هذا التطبيق يوفر أداة متكاملة لمعالجة النصوص العربية. يمكنك استخدام المحرر لكتبة
      وتحرير النصوص العربية بسهولة.
    </p>
    <div class="features">
      <h3>المميزات:</h3>
      <ul>
        <li>دعم كامل للغة العربية</li>
        <li>واجهة مستخدم سهلة الاستخدام</li>
        <li>معالجة النصوص المتقدمة</li>
        <li>تخزين البيانات في قاعدة بيانات PostgreSQL</li>
        <li>نصوص مخصصة باستخدام Python</li>
      </ul>
    </div>
    <RouterLink to="/editor" class="cta-button">
      اذهب إلى المحرر
    </RouterLink>
  </div>
</template>

<style scoped>
.home-view {
  max-width: 800px;
  margin: 0 auto;
}

.home-view h2 {
  font-size: 2rem;
  color: #333;
  margin-bottom: 1rem;
}

.home-view p {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #666;
  margin-bottom: 2rem;
}

.features {
  background: #f8f9fa;
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 2rem;
}

.features h3 {
  margin-bottom: 1rem;
  color: #333;
}

.features ul {
  list-style-type: none;
  padding: 0;
}

.features li {
  padding: 0.5rem 0;
  border-bottom: 1px solid #e9ecef;
  color: #555;
}

.features li:last-child {
  border-bottom: none;
}

.cta-button {
  display: inline-block;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 0.8rem 1.5rem;
  border-radius: 4px;
  text-decoration: none;
  font-size: 1.1rem;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.cta-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}
</style>
