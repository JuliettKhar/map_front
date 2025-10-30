<template>
  <div id="map" style="height: 100vh; width: 100vw"></div>
</template>

<script setup lang="ts">
import { onMounted, ref, watch, toRaw } from 'vue'
import L from 'leaflet'
import { useRoute } from 'vue-router'
import {
  ageGroupColorScale,
  colorScale,
  femaleColorScale,
  maleColorScale,
  nationalityColorScale,
  visaStatusColorScale,
} from '@/utils/colors.ts'

const props = defineProps({
  foreignersData: Object,
  currentFilter: Object,
})

const emit = defineEmits(['select'])
const route = useRoute()

const maxCount = ref(0)
const geojson = ref()
const map = ref()
const legendControl = ref<L.Control | null>(null)

function getColorByCount(count: number, max: number = maxCount.value) {
  const step = max / colorScale.length
  const index = Math.min(colorScale.length - 1, Math.floor(count / step))
  const currIndex = Number.isNaN(index) ? 0 : index

  if (route.params?.gender?.includes('女')) {
    // оттенки розового
    return femaleColorScale[currIndex]
  } else if (route.params?.gender?.includes('男')) {
    // оттенки синего
    return maleColorScale[currIndex]
  } else if (route.params?.visaStatus) {
    return visaStatusColorScale[currIndex]
  } else if (route.params?.ageGroup) {
    return ageGroupColorScale[currIndex]
  } else if (route.params?.nationality) {
    return nationalityColorScale[currIndex]
  } else {
    return colorScale[currIndex]
  }
}

const formatNumber = (num: number) => Math.round(num).toLocaleString('ja-JP')

const drawMap = (data: any) => {
  // Считаем глобальный максимум по всем иностранцам
  if (data.length === 0) {
    maxCount.value = 0
  } else {
    for (const pref in toRaw(data)) {
      const sum: number[] = data[pref]?.records || []
      const calculatedSum = sum.reduce((a: any, b: any) => {
        return a + b.count
      }, 0)
      if (calculatedSum > maxCount.value) maxCount.value = calculatedSum
    }
  }
  // Рисуем карту
  L.geoJSON(geojson.value, {
    style: (feature) => {
      const name = feature?.properties?.P || feature?.properties?.prefecture
      const prefItem = data.find((item: any) => item.prefecture.includes(name))
      const count = prefItem ? prefItem.records.reduce((a: number, b: any) => a + b.count, 0) : 0

      return {
        color: '#555',
        weight: 1,
        fillOpacity: 0.6,
        fillColor: getColorByCount(count),
      }
    },
    onEachFeature: (feature, layer) => {
      const name = feature?.properties?.P || feature?.properties?.prefecture
      const prefItem = data.find((item: any) => item.prefecture.includes(name))
      const total = prefItem ? prefItem.records.reduce((a: number, b: any) => a + b.count, 0) : 0

      layer.bindPopup(
        `<strong>${name}</strong><br><strong>合計: ${formatNumber(total)}人</strong><br>`,
      )

      layer.on({
        click: () => {
          const prefName = feature.properties.P || feature?.properties?.prefecture
          const prefItem = data.find((item: any) => item.prefecture.includes(name))
          const nationalities = prefItem.records.map((foreigner: any) => {
            const { nationality, count } = foreigner
            return {
              nationality,
              count,
            }
          })
          emit('select', { prefName, nationalities, records: prefItem.records })
        },
      })
    },
  }).addTo(map.value)

  if (legendControl.value) {
    map.value.removeControl(legendControl.value)
  }

  // === Легенда ===
  if (data.length) {
    legendControl.value = L.control({ position: 'bottomright' })

    legendControl.value!.onAdd = function () {
      const div = L.DomUtil.create('div', 'info legend')
      div.innerHTML = '<strong>Foreigners count</strong><br>'
      div.style.width = '60%'

      const step = Math.floor(maxCount.value / colorScale.length)

      for (let i = 0; i < colorScale.length; i++) {
        const from = i * step
        const to = i === colorScale.length - 1 ? maxCount.value : (i + 1) * step - 1
        const color = colorScale[i]

        div.innerHTML += `
      <i style="background:${color};width:12px;height:12px;display:inline-block;margin-right:5px;"></i>
      ${formatNumber(from)}–${formatNumber(to)}<br>
    `
      }

      return div
    }

    legendControl.value!.addTo(map.value)
  }
}

watch(
  () => props.foreignersData,
  (nVal) => {
    if (nVal) {
      drawMap(nVal)
    }
  },
)

onMounted(async () => {
  // Загружаем GeoJSON префектур
  const geoRes = await fetch('/prefectures.geojson')
  if (!geoRes.ok) {
    return
  }
  geojson.value = await geoRes.json()
  map.value = L.map('map').setView([37.8, 139.0], 6)

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; OpenStreetMap contributors',
  }).addTo(map.value)

  drawMap(props.foreignersData)
})
</script>
