<script setup lang="ts">
import { Flame, Waves, Wheat } from '@lucide/vue'

const featureItems = [
  {
    title: '伝統的な製法',
    text: '発酵を急がず、生地の香りと食感を丁寧に育てます。',
    icon: Waves,
  },
  {
    title: '石窯による焼成',
    text: '高温の石窯で焼き上げ、外は香ばしく中はしっとりと。',
    icon: Flame,
  },
  {
    title: '厳選された素材',
    text: '小麦、バター、コーヒー豆まで、顔の見える素材を選びます。',
    icon: Wheat,
  },
]
</script>

<template>
  <section id="concept" class="concept section-anchor scroll-reveal">
    <div class="section-grid">
      <div class="image-stack" aria-label="Cafe Liora craft photos">
        <img
          class="image-stack__main"
          src="https://images.unsplash.com/photo-1608198093002-ad4e005484ec?auto=format&fit=crop&w=900&q=85"
          alt="職人がパン生地をこねている様子"
        />
        <img
          class="image-stack__small"
          src="https://images.unsplash.com/photo-1442512595331-e89e73853f31?auto=format&fit=crop&w=500&q=85"
          alt="焙煎されたコーヒー豆"
        />
      </div>
      <div class="copy-block">
        <p class="eyebrow">Our Story</p>
        <h2>街角に、ほっとできる場所を。</h2>
        <p>
          Cafe Lioraは、忙しい毎日の中で少しだけ立ち止まれる場所です。
          焼きたてのパンと香り高いコーヒー、季節ごとの小さな楽しみを用意しています。
        </p>
        <p>素材の表情を活かしながら、一皿ずつ、手仕事の温度が伝わる時間を届けます。</p>
      </div>
    </div>

    <div class="craft">
      <div class="section-heading">
        <p class="eyebrow">Craft</p>
        <h2>職人のこだわり</h2>
        <p>時間に寄り添い、素材の一番良い表情を引き出します。</p>
      </div>
      <div class="feature-list">
        <article v-for="item in featureItems" :key="item.title">
          <component
            :is="item.icon"
            class="feature-icon"
            :size="38"
            :stroke-width="1.6"
            aria-hidden="true"
          />
          <h3>{{ item.title }}</h3>
          <p>{{ item.text }}</p>
        </article>
      </div>
    </div>
  </section>
</template>
