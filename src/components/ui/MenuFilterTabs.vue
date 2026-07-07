<script setup lang="ts">
type MenuFilterTab = {
  label: string
  value: string
}

defineProps<{
  tabs: MenuFilterTab[]
  activeValue: string
}>()

const emit = defineEmits<{
  select: [value: string]
}>()
</script>

<template>
  <div class="menu-filter-tabs" role="tablist" aria-label="定番メニューカテゴリー">
    <button
      v-for="tab in tabs"
      :key="tab.value"
      class="menu-filter-tabs__button"
      :class="{ 'is-active': activeValue === tab.value }"
      type="button"
      role="tab"
      :aria-selected="activeValue === tab.value"
      @click="emit('select', tab.value)"
    >
      {{ tab.label }}
    </button>
  </div>
</template>
