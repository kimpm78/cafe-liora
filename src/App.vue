<script setup lang="ts">
import { RouterView } from 'vue-router'
import AppHeader from '@/components/layout/AppHeader.vue'
import AppFooter from '@/components/layout/AppFooter.vue'
import ScrollTopButton from '@/components/ui/ScrollTopButton.vue'
import MobileBottomCta from '@/components/ui/MobileBottomCta.vue'
</script>

<template>
  <div class="site-shell">
    <AppHeader />
    <RouterView />
    <AppFooter />
    <ScrollTopButton />
    <MobileBottomCta />
  </div>
</template>
