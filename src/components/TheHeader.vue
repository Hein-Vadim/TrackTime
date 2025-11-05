<script setup>
import { isPageValid } from '../validators.js'
import { PAGE_TIMELINE, PAGE_PROGRESS } from '../constants'
import TheHeaderProgress from './TheHeaderProgress.vue'
import TheLogo from './TheLogo.vue'

const emit = defineEmits({
  navigate: isPageValid
})
</script>

<template>
  <header class="sticky top-0 z-20 flex items-center justify-between border-b bg-white p-3">
    <TheLogo class="gap-2" @click="emit('navigate', PAGE_TIMELINE)" />
    <TheHeaderProgress @click="emit('navigate', PAGE_PROGRESS)" />
  </header>
</template>
