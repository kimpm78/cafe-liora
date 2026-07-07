<script setup lang="ts">
import { onBeforeUnmount, onMounted } from 'vue'
import HeroSection from '@/components/sections/HeroSection.vue'
import ConceptSection from '@/components/sections/ConceptSection.vue'
import MenuSection from '@/components/sections/MenuSection.vue'
import GallerySection from '@/components/sections/GallerySection.vue'
import AccessSection from '@/components/sections/AccessSection.vue'
import ContactSection from '@/components/sections/ContactSection.vue'

let revealObserver: IntersectionObserver | undefined
let revealFallbackTimer: ReturnType<typeof window.setTimeout> | undefined

onMounted(() => {
  const targets = document.querySelectorAll<HTMLElement>('.scroll-reveal')

  if (!('IntersectionObserver' in window)) {
    targets.forEach((target) => target.classList.add('is-visible'))
    return
  }

  revealObserver = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          revealObserver?.unobserve(entry.target)
        }
      })
    },
    {
      rootMargin: '0px 0px -8% 0px',
      threshold: 0.04,
    },
  )

  targets.forEach((target) => revealObserver?.observe(target))

  revealFallbackTimer = window.setTimeout(() => {
    targets.forEach((target) => {
      if (!target.classList.contains('is-visible')) {
        target.classList.add('is-visible')
      }
    })
  }, 1200)
})

onBeforeUnmount(() => {
  revealObserver?.disconnect()
  if (revealFallbackTimer) {
    window.clearTimeout(revealFallbackTimer)
  }
})
</script>

<template>
  <main>
    <HeroSection />
    <ConceptSection />
    <MenuSection />
    <GallerySection />
    <AccessSection />
    <ContactSection />
  </main>
</template>
