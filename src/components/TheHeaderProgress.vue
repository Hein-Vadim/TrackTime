<script setup>
import { HUNDRED_PERCENT, PAGE_PROGRESS } from '../constants'
import { ICON_CHECK_CIRCLE } from '@/icons.js'
import { navigate } from '@/router.js'
import { useTotalProgress } from '../composables/total-progress'
import BaseIcon from './BaseIcon.vue'

const { colorClass, percentage } = useTotalProgress()
</script>

<template>
  <a :href="`#${PAGE_PROGRESS}`" @click="navigate(PAGE_PROGRESS)">
    <div v-if="percentage < HUNDRED_PERCENT" class="flex items-center gap-1">
        Progress: <span class="font-mono">{{ percentage }}%</span>
      <div :class="`h-3 w-3 rounded-full ${colorClass}`" />
    </div>
    <div v-else class="flex items-center gap-1">
        Day complete!
        <BaseIcon :name="ICON_CHECK_CIRCLE" class="h-6 text-green-500" />
    </div>
  </a>
</template>
