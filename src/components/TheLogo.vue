<script setup>
import { PAGE_TIMELINE } from '../constants'
import { navigate } from '@/router.js'
</script>
<template>
  <a :href="`#${PAGE_TIMELINE}`" class="flex" @click="navigate(PAGE_TIMELINE)">
    <img src="../assets/img/logo.png" alt="logo" width="25" height="25" />
    <h1 class="text-xl font-bold">TrackTime</h1>
  </a>
</template>
