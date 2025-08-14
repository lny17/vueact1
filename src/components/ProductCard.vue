<template>
    <div :class="cardClass" class="product-card">
      <h2>{{ title }}</h2>
      <p><strong>Category:</strong> {{ category }}</p>
      <p><strong>Price:</strong> {{ formattedPrice }}</p>
      <StockBadge :inStock="inStock" />
    </div>
  </template>
  
  <script setup>
  import { computed } from 'vue'
  import StockBadge from './StockBadge.vue'
  
  const props = defineProps({
    title: String,
    price: Number,
    inStock: Boolean,
    category: String
  })
  
 
  const formattedPrice = computed(() => `$${props.price.toFixed(2)}`)
  

  const cardClass = computed(() => ({
    'bg-lightblue': props.price > 100,
    'bg-white': props.price <= 100,
    'border-green': props.inStock,
    'border-gray': !props.inStock
  }))
  </script>
  
  <style scoped>
  .product-card {
    border: 2px solid;
    padding: 1rem;
    border-radius: 6px;
    width: 200px;
    color: black;
  }
  .bg-lightblue {
    background-color: lightblue;
  }
  .bg-white {
    background-color: white;
  }
  .border-green {
    border-color: green;
  }
  .border-gray {
    border-color: gray;
  }
  </style>
  