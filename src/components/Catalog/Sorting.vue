<template>
  <div class="sorting">
    <label><input type="radio" value="name-asc" v-model="sortBy" /> Название (А-Я)</label>
    <label><input type="radio" value="name-desc" v-model="sortBy" /> Название (Я-А)</label>
    <label><input type="radio" value="price-asc" v-model="sortBy" /> Цена (по возрастанию)</label>
    <label><input type="radio" value="price-desc" v-model="sortBy" /> Цена (по убыванию)</label>
  </div>
</template>

<script setup>
const sortBy = defineModel({ type: String, default: 'name-asc' })
</script>