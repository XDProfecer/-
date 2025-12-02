<template>
  <div>
    <input v-model="searchText" placeholder="Поиск товара" />
    
    <div v-if="loading">Загрузка...</div>
    
    <div v-else>
      <div v-for="product in products" :key="product.id">
        {{ product.title }} - {{ product.price }} руб.
      </div>
      
      <div>
        <button @click="prevPage" :disabled="currentPage === 1">Назад</button>
        
        <button 
          v-for="page in pages" 
          :key="page"
          @click="goToPage(page)"
          :class="{ active: page === currentPage }"
        >
          {{ page }}
        </button>
        
        <button @click="nextPage" :disabled="currentPage === totalPages">Вперёд</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const allProducts = ref([])
const products = ref([])
const loading = ref(true)
const searchText = ref('')

const itemsPerPage = 10

const currentPage = computed(() => {
  return parseInt(route.query.page) || 1
})

const filteredProducts = computed(() => {
  if (!searchText.value) return allProducts.value
  return allProducts.value.filter(p => 
    p.title.toLowerCase().includes(searchText.value.toLowerCase())
  )
})

const totalPages = computed(() => {
  return Math.ceil(filteredProducts.value.length / itemsPerPage)
})

const pages = computed(() => {
  const arr = []
  for (let i = 1; i <= totalPages.value; i++) {
    arr.push(i)
  }
  return arr
})

function generateProducts() {
  const items = []
  for (let i = 1; i <= 150; i++) {
    items.push({
      id: i,
      title: `Товар ${i}`,
      price: 50 + i * 10,
    })
  }
  allProducts.value = items
}

function updateProducts() {
  loading.value = true
  
  const start = (currentPage.value - 1) * itemsPerPage
  const end = start + itemsPerPage
  
  products.value = filteredProducts.value.slice(start, end)
  
  setTimeout(() => {
    loading.value = false
  }, 300)
}

function goToPage(page) {
  router.push({ 
    query: { 
      ...route.query, 
      page: page 
    } 
  })
}

function prevPage() {
  if (currentPage.value > 1) {
    goToPage(currentPage.value - 1)
  }
}

function nextPage() {
  if (currentPage.value < totalPages.value) {
    goToPage(currentPage.value + 1)
  }
}

watch([currentPage, searchText], () => {
  updateProducts()
  
  router.push({ 
    query: { 
      page: currentPage.value,
      search: searchText.value || undefined
    } 
  })
})

watch(() => route.query.search, (newSearch) => {
  if (newSearch !== undefined) {
    searchText.value = newSearch
  } else {
    searchText.value = ''
  }
})

onMounted(() => {
  generateProducts()
  
  if (route.query.search) {
    searchText.value = route.query.search
  }
  
  updateProducts()
})
</script>