<template>
  <div class="catalog">
    <Filters
      v-model:min="filterPriceMin"
      v-model:max="filterPriceMax"
      v-model:category="filterCategory"
      @reset="resetFilters"
    />
    <Sorting v-model="sortBy" />
    <div v-if="loading">Загрузка...</div>
    <div v-else-if="error">Ошибка: {{ error }}</div>
    <ProductList v-else :products="displayedProducts" />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import Filters from './Filters.vue'
import Sorting from './Sorting.vue'
import ProductList from './ProductList.vue'

const allProducts = ref([])
const filterPriceMin = ref('')
const filterPriceMax = ref('')
const filterCategory = ref('all')
const sortBy = ref('name-asc')
const loading = ref(true)
const error = ref(null)

// Моковые данные 
const mockProducts = [
  {
    id: 1,
    name: 'Смартфон X',
    price: 29999,
    category: 'electronics',
    description: 'Современный смартфон с отличной камерой',
    image: 'https://via.placeholder.com/200'
  },
  {
    id: 2,
    name: 'Ноутбук Y',
    price: 55000,
    category: 'electronics',
    description: 'Мощный ноутбук для работы и игр',
    image: 'https://via.placeholder.com/200'
  },
  {
    id: 3,
    name: 'Футболка',
    price: 1500,
    category: 'clothing',
    description: 'Хлопковая футболка',
    image: 'https://via.placeholder.com/200'
  }
]

// Функция загрузки данных
const fetchProducts = async () => {
  try {
    await new Promise(resolve => setTimeout(resolve, 500))
    allProducts.value = mockProducts
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

onMounted(fetchProducts)

// Вычисляемый список с фильтрацией и сортировкой
const displayedProducts = computed(() => {
  let result = [...allProducts.value]

  if (filterPriceMin.value) {
    result = result.filter(p => p.price >= Number(filterPriceMin.value))
  }
  if (filterPriceMax.value) {
    result = result.filter(p => p.price <= Number(filterPriceMax.value))
  }
  if (filterCategory.value !== 'all') {
    result = result.filter(p => p.category === filterCategory.value)
  }

  switch (sortBy.value) {
    case 'price-asc':
      result.sort((a, b) => a.price - b.price)
      break
    case 'price-desc':
      result.sort((a, b) => b.price - a.price)
      break
    case 'name-asc':
      result.sort((a, b) => a.name.localeCompare(b.name))
      break
    case 'name-desc':
      result.sort((a, b) => b.name.localeCompare(a.name))
      break
  }
  return result
})

// Сброс всех фильтров и сортировки
const resetFilters = () => {
  filterPriceMin.value = ''
  filterPriceMax.value = ''
  filterCategory.value = 'all'
  sortBy.value = 'name-asc'
}
</script>

<style scoped>
.catalog { padding: 1rem; }
</style>