<script setup lang="ts">
const galleryImages = [
  {
    label: 'Bread & Pastry',
    image:
      'https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=1100&q=85',
  },
  {
    label: 'Coffee Craft',
    image:
      'https://images.unsplash.com/photo-1517701604599-bb29b565090c?auto=format&fit=crop&w=900&q=85',
  },
  {
    label: 'Interior',
    image:
      'https://images.unsplash.com/photo-1554118811-1e0d58224f24?auto=format&fit=crop&w=900&q=85',
  },
  {
    label: 'Handmade',
    image:
      'https://images.unsplash.com/photo-1509440159596-0249088772ff?auto=format&fit=crop&w=900&q=85',
  },
  {
    label: 'Showcase',
    image:
      'https://images.unsplash.com/photo-1559925393-8be0ec4767c8?auto=format&fit=crop&w=1100&q=85',
  },
]
</script>

<template>
  <section id="gallery" class="gallery section-anchor scroll-reveal">
    <div class="gallery__intro">
      <p class="eyebrow">Our Visual Narrative</p>
      <h2>Gallery</h2>
      <p>小麦粉と火、そして店内に流れる静かな時間を映したビジュアルアンソロジー。</p>
    </div>
    <div class="gallery-grid">
      <figure v-for="item in galleryImages" :key="item.label">
        <img :src="item.image" :alt="item.label" />
        <figcaption>{{ item.label }}</figcaption>
      </figure>
    </div>
  </section>
</template>
