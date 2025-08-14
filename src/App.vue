
<template>
  <div class="app">
    
    <div class="product-grid">
      <ProductCard
        v-for="(product, index) in products"
        :key="index"
        :title="product.title"
        :price="product.price"
        :inStock="product.inStock"
        :category="product.category"
      />
    </div>
  </div>
</template>

<script setup>
import ProductCard from './components/ProductCard.vue'

const products = [
  { title: 'Mouse', price: 50.5, inStock: true, category: 'Electronics' },
  { title: 'Laptop', price: 30000, inStock: false, category: 'Computers' },
  { title: 'Speaker', price: 75, inStock: true, category: 'Audio' },
  { title: 'Monitor', price: 220, inStock: false, category: 'Displays' },
  { title: 'USB Cable', price: 100, inStock: true, category: 'Accessories' }
]
</script>

<style scoped>
.app {
  padding: 2rem;
}
.product-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
</style>