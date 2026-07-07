<script setup lang="ts">
import { ChevronUp } from 'lucide-vue-next'
import { onBeforeUnmount, onMounted, ref } from 'vue'

const isVisible = ref(false)

const handleScroll = () => {
  isVisible.value = window.scrollY > 500
}

const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: 'smooth',
  })
}

onMounted(() => {
  handleScroll()
  window.addEventListener('scroll', handleScroll)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <button
    v-show="isVisible"
    class="scroll-top-button"
    type="button"
    aria-label="ページ上部へ戻る"
    @click="scrollToTop"
  >
    <ChevronUp :size="24" :stroke-width="2" />
  </button>
</template>
