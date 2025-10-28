<script setup>
import { CheckCircleIcon } from '@heroicons/vue/24/solid'
import { ClockIcon, ListBulletIcon, ChartBarIcon } from '@heroicons/vue/24/outline'

const navItems = ['timeline', 'activites', 'progress']
</script>

<template>
  <header class="sticky top-0 z-20 flex items-center justify-between border-b bg-white p-3">
    <a href="#" class="flex">
      <img src="./assets/logo.png" alt="logo" width="25" height="25" />
      <h1 class="text-xl font-bold">TrackTime</h1>
    </a>
    <a href="#">
      <div v-if="true" class="flex items-center gap-1">
        Day complete!
        <CheckCircleIcon class="h-6 w-6 text-green-500" />
      </div>
      <div v-else class="flex items-center gap-1">
        <div>Progress: <span class="font-mono">20%</span></div>
        <div class="h-3 w-3 rounded-full bg-red-500"></div>
      </div>
    </a>
  </header>

  <main class="flex flex-grow flex-col"></main>

  <nav class="sticky bottom-0 z-10 bg-white">
    <ul class="flex items-center justify-around border-t">
      <li v-for="page in navItems" :key="page" class="flex-1">
        <a :href="`#${page}`" class="flex flex-col items-center p-2 text-xs capitalize">
          <ClockIcon v-if="page === 'timeline'" class="h-6 w-6" />
          <ListBulletIcon v-else-if="page === 'activites'" class="h-6 w-6" />
          <ChartBarIcon v-else class="h-6 w-6" /> {{ page }}
        </a>
      </li>

      <!--      <li class="flex-1">-->
      <!--        <a class="flex flex-col items-center p-2 text-xs capitalize" href="#timeline">-->
      <!--          <ClockIcon class="h-6 w-6" /> timeline-->
      <!--        </a>-->
      <!--      </li>-->
      <!--      <li class="flex-1">-->
      <!--        <a class="flex flex-col items-center p-2 text-xs capitalize" href="#activites">-->
      <!--          <ListBulletIcon class="h-6 w-6" /> activites-->
      <!--        </a>-->
      <!--      </li>-->
      <!--      <li class="flex-1">-->
      <!--        <a class="flex flex-col items-center p-2 text-xs capitalize" href="#progress">-->
      <!--          <ChartBarIcon class="h-6 w-6" /> progress-->
      <!--        </a>-->
      <!--      </li>-->
    </ul>
  </nav>
</template>
