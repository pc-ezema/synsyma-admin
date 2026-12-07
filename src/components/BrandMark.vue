<script setup lang="ts">
import logoLight from '@/assets/images/logo.png'
import logoDark from '@/assets/images/logo-dark.png'

withDefaults(defineProps<{ size?: number; variant?: 'light' | 'dark' }>(), {
  size: 36,
  variant: 'light', // light logo for dark backgrounds
})
</script>

<template>
  <img :src="variant === 'dark' ? logoDark : logoLight" :height="size" alt="Synsyma" />
</template>