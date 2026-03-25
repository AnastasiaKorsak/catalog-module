<template>
  <div class="filters">
    <input type="number" placeholder="Цена от" :value="min" @input="$emit('update:min', $event.target.value)" />
    <input type="number" placeholder="Цена до" :value="max" @input="$emit('update:max', $event.target.value)" />
    <select :value="category" @change="$emit('update:category', $event.target.value)">
      <option value="all">Все категории</option>
      <option value="electronics">Электроника</option>
      <option value="clothing">Одежда</option>
      <option value="books">Книги</option>
    </select>
    <button @click="$emit('reset')">Сбросить</button>
  </div>
</template>

<script setup>
defineProps({ min: [String, Number], max: [String, Number], category: String })
defineEmits(['update:min', 'update:max', 'update:category', 'reset'])
</script>