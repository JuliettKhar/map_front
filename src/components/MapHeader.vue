<template>
  <div class="map-header">
    <select v-model="gender">
      <option value="">Пол: Все</option>
      <option v-for="(item, i) in availableFilters.genders" :value="item" :key="`genders${i}`">
        {{ item }}
      </option>
    </select>

    <select v-model="ageGroup">
      <option value="">Возраст: Все</option>
      <option v-for="(item, i) in availableFilters.ageGroups" :value="item" :key="`ageGroups${i}`">
        {{ item }}
      </option>
    </select>

    <select v-model="visaStatus">
      <option value="">Виза: Все</option>
      <option v-for="(item, i) in availableFilters.statuses" :value="item" :key="`statuses${i}`">
        {{ item }}
      </option>
    </select>

    <select v-model="nationality">
      <option value="">Nation: Все</option>
      <option
        v-for="(item, i) in availableFilters.nationalities"
        :value="item"
        :key="`nationalities${i}`"
      >
        {{ item }}
      </option>
    </select>
  </div>
</template>

<script setup lang="ts">
import { defineEmits, onMounted, ref, watch } from 'vue'

defineProps({
  filters: Object,
})

const gender = ref('')
const ageGroup = ref('')
const visaStatus = ref('')
const nationality = ref('')
const availableFilters = ref({
  genders: [],
  ageGroups: [],
  statuses: [],
  nationalities: [],
})

const emit = defineEmits(['update:filters'])

watch([gender, ageGroup, visaStatus, nationality], () => {
  emit('update:filters', {
    gender: gender.value,
    ageGroup: ageGroup.value,
    visaStatus: visaStatus.value,
    nationality: nationality.value,
  })
})

const getAvailableFilters = async () => {
  try {
    const response = await fetch(`http://localhost:8080/filters`)
    availableFilters.value = await response.json()
  } catch (e) {
    console.error(e)
  }
}

onMounted(() => getAvailableFilters())
</script>

<style scoped lang="scss">
.map-header {
  position: fixed;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 1rem;
  padding: 1rem;
  //background: #f3f4f6;
  border-bottom: 1px solid #ccc;
  top: 0;
  background: white;
  z-index: 1001;

  select {
    max-width: 100px;
  }
}
</style>
