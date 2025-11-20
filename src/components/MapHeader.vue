<template>
  <div class="map-header">
    <select v-model="gender">
      <option value="">性別: すべて</option>
      <option v-for="(item, i) in availableFilters.genders" :value="item" :key="`genders${i}`">
        {{ item }}
      </option>
    </select>

    <select v-model="ageGroup">
      <option value="">年齢: すべて</option>
      <option v-for="(item, i) in availableFilters.ageGroups" :value="item" :key="`ageGroups${i}`">
        {{ item }}
      </option>
    </select>

    <select v-model="visaStatus">
      <option value="">ビザ: すべて</option>
      <option v-for="(item, i) in availableFilters.statuses" :value="item" :key="`statuses${i}`">
        {{ item }}
      </option>
    </select>

    <select v-model="nationality">
      <option value="">国籍: すべて</option>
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
  z-index: 1001;
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 1rem 1.5rem;
  top: 1%;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.8);
  border-bottom: 1px solid #ddd;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);

  select {
    padding: 0.5rem 1rem;
    border: 1px solid #ccc;
    border-radius: 0.5rem;
    background-color: #fff;
    font-size: 0.95rem;
    color: #333;
    max-width: 130px;
    cursor: pointer;
    transition: border-color 0.2s ease;

    &:hover {
      border-color: #999;
    }

    &:focus {
      outline: none;
      border-color: #007bff;
      box-shadow: 0 0 0 2px rgba(0, 123, 255, 0.2);
    }
  }

  @media (max-width: 600px) {
    flex-direction: column;
    align-items: stretch;

    select {
      width: 100%;
    }
  }
}
</style>
