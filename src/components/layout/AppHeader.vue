<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const navItems = ['Home', 'Concept', 'Menu', 'Gallery', 'Access', 'Contact']
const isMenuOpen = ref(false)
const activeSection = ref('home')

let sectionObserver: IntersectionObserver | undefined

const handleNavClick = (section: string) => {
  activeSection.value = section
  isMenuOpen.value = false
}

onMounted(() => {
  const sections = document.querySelectorAll<HTMLElement>('main > section[id]')

  if (!('IntersectionObserver' in window)) {
    return
  }

  sectionObserver = new IntersectionObserver(
    (entries) => {
      const visibleEntries = entries
        .filter((entry) => entry.isIntersecting)
        .sort((a, b) => b.intersectionRatio - a.intersectionRatio)

      const currentSection = visibleEntries[0]?.target.id
      if (currentSection) {
        activeSection.value = currentSection
      }
    },
    {
      rootMargin: '-35% 0px -50% 0px',
      threshold: [0.08, 0.18, 0.32],
    },
  )

  sections.forEach((section) => sectionObserver?.observe(section))
})

onBeforeUnmount(() => {
  sectionObserver?.disconnect()
})
</script>

<template>
  <header class="site-header" :class="{ 'site-header--open': isMenuOpen }">
    <a class="brand" href="#home" aria-label="Cafe Liora home" @click="isMenuOpen = false">
      Cafe Liora
    </a>
    <button
      class="menu-toggle"
      type="button"
      :aria-expanded="isMenuOpen"
      aria-controls="primary-navigation"
      aria-label="メニューを開閉"
      @click="isMenuOpen = !isMenuOpen"
    >
      <span></span>
      <span></span>
      <span></span>
    </button>
    <nav id="primary-navigation" class="nav" aria-label="Primary navigation">
      <a
        v-for="item in navItems"
        :key="item"
        :href="`#${item.toLowerCase()}`"
        :class="{ 'is-active': activeSection === item.toLowerCase() }"
        :aria-current="activeSection === item.toLowerCase() ? 'true' : undefined"
        @click="handleNavClick(item.toLowerCase())"
      >
        {{ item }}
      </a>
    </nav>
  </header>
</template>
