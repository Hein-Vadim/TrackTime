<script setup>
import { PAGE_TIMELINE } from '../constants'
import { currentPage, navigate } from '@/router.js'
import { scrollToCurrentHour } from '@/timeline-items.js'

function handleClick() {
  currentPage.value === PAGE_TIMELINE ? scrollToCurrentHour(true) : navigate(PAGE_TIMELINE)
}
</script>
<template>
  <a :href="`#${PAGE_TIMELINE}`" class="flex" @click="handleClick">
    <img src="../assets/img/logo.png" alt="logo" width="25" height="25" />
    <h1 class="text-xl font-bold">TrackTime</h1>
  </a>
</template>
