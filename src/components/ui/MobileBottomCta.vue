<script setup lang="ts">
import { MessageCircle, Utensils } from '@lucide/vue'
</script>

<template>
  <div class="mobile-bottom-cta" aria-label="Quick actions">
    <a class="mobile-bottom-cta__link" href="#menu">
      <Utensils :size="18" :stroke-width="2" aria-hidden="true" />
      <span>メニュー</span>
    </a>
    <a class="mobile-bottom-cta__link mobile-bottom-cta__link--primary" href="#contact">
      <MessageCircle :size="18" :stroke-width="2" aria-hidden="true" />
      <span>お問い合わせ</span>
    </a>
  </div>
</template>
