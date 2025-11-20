<script setup lang="ts">
import MapView from '@/components/MapView.vue'
import PrefectureSidebar from '@/components/PrefectureSidebar.vue'
import { onMounted, ref, provide } from 'vue'
import MapHeader from '@/components/MapHeader.vue'
import { useRouter } from 'vue-router'

const foreignersData = ref([])
provide('foreignersData', foreignersData)
const router = useRouter()

const selectedPrefecture = ref<string | null>(null)
const sidebarVisible = ref(false)
const currentFilter = ref({
  gender: null,
  ageGroup: null,
  status: null,
  nationality: null,
  year: '2024',
})
const allPrefectureData = ref([]) // полный набор данных
const filteredData = ref([])
const activeFilter = ref()
const paramsString = ref('')

function handleCloseSidebar() {
  sidebarVisible.value = false
  selectedPrefecture.value = null
}

function pickPrefecture(prefecture: string) {
  selectedPrefecture.value = prefecture
  sidebarVisible.value = true
  // console.log(prefecture, 'pickPrefecture')
}

function applyFilter(filters: Record<string, string | null>) {
  const params = new URLSearchParams()
  Object.entries(filters).forEach(([key, value]) => {
    if (value) params.set(key, value)
  })
  router.push({ params: filters })
  paramsString.value = params.toString()
  getstatsRecords()
}

const getstatsRecords = async () => {
  try {
    const response = await fetch(`http://localhost:8080/records?${paramsString.value.toString()}`)
    foreignersData.value = await response.json()
  } catch (e) {
    console.error(e)
  }
}

onMounted(async () => {
  applyFilter(currentFilter.value)
})
</script>

<template>
  <header>
    <MapHeader :filters="currentFilter" @update:filters="applyFilter" />
  </header>
  <main>
    <PrefectureSidebar
      :visible="sidebarVisible"
      :prefecture="selectedPrefecture"
      @close="handleCloseSidebar"
    />
    <MapView
      :foreigners-data="foreignersData"
      :currentFilter="currentFilter"
      @select="pickPrefecture"
    />
  </main>
</template>
