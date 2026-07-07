<script setup lang="ts">
const navItems = ['Home', 'Concept', 'Menu', 'Gallery', 'Access', 'Contact']
</script>

<template>
  <footer class="footer">
    <h2>Cafe Liora</h2>
    <p>心ほどける、街角のベーカリーカフェ</p>
    <nav aria-label="Footer navigation">
      <a v-for="item in navItems" :key="item" :href="`#${item.toLowerCase()}`">{{ item }}</a>
    </nav>
    <small>© 2026 Cafe Liora. All rights reserved.</small>
  </footer>
</template>
