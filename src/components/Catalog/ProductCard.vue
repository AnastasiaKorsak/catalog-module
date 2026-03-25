<template>
  <div class="product-card">
    <img :src="product.image" :alt="product.name" />
    <h3>{{ product.name }}</h3>
    <p class="price">{{ product.price }} ₽</p>
    <p class="category">{{ product.category }}</p>
    <p class="description">{{ product.description }}</p>
  </div>
</template>

<script setup>
defineProps({ product: { type: Object, required: true } })
</script>

<style scoped>
.product-card {
  border: 1px solid #ddd;
  padding: 1rem;
  border-radius: 8px;
  max-width: 250px;
}
.product-card img { width: 100%; height: auto; }
</style>