<template>
  <div class="products-page">
    <NewProductModal @product-created="handleProductCreated" />
    <Product ref="productComponent" />
  </div>
</template>

<script setup>
import Product from '../../components/Product.vue'
import NewProductModal from '../../components/NewProductModal.vue'
import { ref } from 'vue'

const productComponent = ref(null)

const handleProductCreated = () => {
  // Refresh the product list when a new product is created
  if (productComponent.value && productComponent.value.fetchProducts) {
    productComponent.value.fetchProducts()
  }
}
</script>

<style scoped>
.products-page {
  min-height: 100vh;
  background: linear-gradient(135deg,rgb(26, 56, 102) 0%, #c3cfe2 100%);
}
</style> 
