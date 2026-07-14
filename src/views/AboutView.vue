<script setup>
</script>

<template>
  <div class="about-view">
    <h2>من نحن</h2>
    <div class="about-content">
      <p>
        <strong>معالج الكلمات العربية</strong> هو تطبيق ويب متكامل مصمم لتقديم حلول متقدمة
        لمعالجة النصوص العربية. تم تطوير هذا التطبيق باستخدام:
      </p>
      
      <div class="tech-stack">
        <h3>التقنيات المستخدمة:</h3>
        <div class="tech-grid">
          <div class="tech-card">
            <h4>Vue.js 3</h4>
            <p>إطار العمل الأمامي</p>
          </div>
          <div class="tech-card">
            <h4>PostgreSQL</h4>
            <p>قاعدة البيانات</p>
          </div>
          <div class="tech-card">
            <h4>Python</h4>
            <p>الخلفية والنصوص المخصصة</p>
          </div>
        </div>
      </div>

      <div class="project-info">
        <h3>معلومات المشروع</h3>
        <p>
          هذا المشروع هو جزء من مبادرة لتطوير أدوات رقمية تدعم اللغة العربية.
          هدفنا هو توفير تجربة مستخدم سلسة ومتكاملة لمعالجة النصوص العربية.
        </p>
      </div>

      <div class="contact">
        <h3>تواصل معنا</h3>
        <p>
          إذا كان لديك أي استفسارات أو اقتراحات، لا تتردد في التواصل معنا.
        </p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.about-view {
  max-width: 800px;
  margin: 0 auto;
}

.about-view h2 {
  font-size: 2rem;
  color: #333;
  margin-bottom: 1.5rem;
}

.about-content {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.about-content p {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #555;
  margin-bottom: 1.5rem;
}

.tech-stack {
  margin: 2rem 0;
}

.tech-stack h3 {
  color: #333;
  margin-bottom: 1rem;
}

.tech-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.tech-card {
  background: #f8f9fa;
  padding: 1.5rem;
  border-radius: 8px;
  text-align: center;
}

.tech-card h4 {
  color: #667eea;
  margin-bottom: 0.5rem;
}

.tech-card p {
  font-size: 0.9rem;
  color: #666;
}

.project-info, .contact {
  margin: 2rem 0;
}

.project-info h3, .contact h3 {
  color: #333;
  margin-bottom: 1rem;
}
</style>
