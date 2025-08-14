<template>
    <p :class="textClass">
      {{ inStock ? 'In Stock' : 'Out of Stock' }}
    </p>
  </template>
  
  <script setup>
  import { computed } from 'vue'
  
  const props = defineProps({
    inStock: Boolean
  })
  
  const textClass = computed(() =>
    props.inStock ? 'text-green' : 'text-red'
  )
  </script>
  
  <style scoped>
  .text-green {
    color: green;
    font-weight: bold;
  }
  .text-red {
    color: red;
    font-weight: bold;
  }
  </style>