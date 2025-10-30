<template>
  <aside class="sidebar" :class="{ visible: visible }">
    <button class="close" @click="$emit('close')" aria-label="Закрыть сайдбар">×</button>

    <template v-if="prefecture">
      <h2 class="sidebar-title">{{ prefecture.prefName }}</h2>
      <section class="top-nations">
        <h3>上位10の国籍</h3>
        <ul>
          <li v-for="(item, index) in top5Nations" :key="index">
            <span>{{ item.nationality }}</span>
            <strong>{{ item.count.toLocaleString() }}人</strong>
          </li>
        </ul>
      </section>
      <section class="other-nations" v-if="donutSeries.length > 0">
        <h3>その他の国籍</h3>
        <apexchart width="100%" type="pie" :options="donutOptions" :series="donutSeries" />
      </section>
      <section>
        <h3>ジェンダー構造</h3>
        <apexchart
          width="100%"
          type="donut"
          :options="genderChartOptions"
          :series="genderChartSeries"
        />
      </section>
      <section>
        <h3>ビザのステータス</h3>
        <apexchart
          height="300"
          width="100%"
          type="bar"
          :options="visaChartOptions"
          :series="visaChartSeries"
        />
      </section>
      <section>
        <h3>年齢層</h3>
        <apexchart
          width="100%"
          height="300"
          type="bar"
          :options="ageChartOptions"
          :series="ageChartSeries"
        />
      </section>
    </template>
  </aside>
</template>

<script setup lang="ts">
import { computed, onMounted, toRefs } from 'vue'
import { ageGroupColorScale, nationalityColorScale, visaStatusColorScale } from '@/utils/colors.ts'

const props = defineProps({
  visible: Boolean,
  prefecture: Object,
})

defineEmits(['close'])
const { prefecture } = toRefs(props)

const sortedPrefData = computed(() => {
  const mappedNation = new Map()

  for (const nation of prefecture.value?.nationalities || []) {
    if (mappedNation.get(nation.nationality)) {
      const existing = mappedNation.get(nation.nationality)
      existing.push(nation.count)
    } else {
      mappedNation.set(nation.nationality, [nation.count])
    }
  }

  return Array.from(mappedNation.entries())
    .map((item) => ({
      nationality: item[0].replace(/^\d+_\d+：/, ''),
      count: item[1].reduce((a: number, b: number) => a + b, 0),
    }))
    .sort((a, b) => b.count - a.count)
})

const top5Nations = computed(() => sortedPrefData.value.slice(0, 10))

const otherNationalities = computed(
  () => sortedPrefData.value.slice(10), // Всё после топ‑10
)

const donutSeries = computed(() =>
  otherNationalities.value.filter((item) => Boolean(item.count)).map((n) => n.count),
)

const donutOptions = computed(() => ({
  labels: otherNationalities.value.map((n) => n.nationality),
  tooltip: {
    theme: 'dark',
    enabled: true,
    fillSeriesColor: false,
    y: {
      formatter: (val) => {
        return `${val.toLocaleString()} 人`
      },
    },
  },
  legend: {
    show: false,
  },
  colors: nationalityColorScale,
  plotOptions: {
    pie: {
      donut: {
        labels: {
          show: true,
          total: {
            show: true,
            label: '合計',
            formatter: () => {
              return donutSeries.value.reduce((a, b) => a + b, 0).toLocaleString()
            },
          },
        },
      },
    },
  },
}))

const aggregatedByPrefecture = computed(() => {
  const map = {
    gender: {},
    status: {},
    age_group: {},
  }
  for (const r of prefecture?.value?.records) {
    const genderName = r.gender.split('：')[1] ?? r.gender
    map.gender[genderName] = (map.gender[genderName] || 0) + r.count

    const ageGroup = r.age_group
    map.age_group[ageGroup] = (map.age_group[ageGroup] || 0) + r.count

    const status = r.status
    map.status[status] = (map.status[status] || 0) + r.count
  }

  return map
})

const genderChartSeries = computed(() => Object.values(aggregatedByPrefecture.value.gender))
const genderChartOptions = computed(() => ({
  labels: Object.keys(aggregatedByPrefecture.value.gender),
  tooltip: {
    theme: 'dark',
    enabled: true,
    fillSeriesColor: false,
    y: {
      formatter: (val) => {
        return `${val.toLocaleString()} 人`
      },
    },
  },
  chart: {
    type: 'donut',
  },
  legend: {
    show: false,
  },
  colors: ['#5e7eb3', '#ec407a'],
  plotOptions: {
    pie: {
      donut: {
        labels: {
          show: true,
          total: {
            show: true,
            label: '合計',
            formatter: () => {
              return genderChartSeries.value.reduce((a, b) => a + b, 0).toLocaleString()
            },
          },
        },
      },
    },
  },
}))

const visaChartSeries = computed(() => {
  const entries = Object.entries(aggregatedByPrefecture.value.status)
  const total = entries.reduce((acc, [, val]) => acc + val, 0)

  // Отсортируем по количеству по возрастанию
  const sorted = entries.sort((a, b) => a[1] - b[1])

  return [
    {
      name: '構成比',
      data: sorted.map(([, count]) => +((count / total) * 100).toFixed(1))
    },
  ]
})

const visaChartOptions = computed(() => {
  const labels = Object.entries(aggregatedByPrefecture.value.status)
    .sort((a, b) => a[1] - b[1])
    .map(([status]) => status)

  return {
    chart: {
      type: 'bar',
      toolbar: { show: false },
    },
    plotOptions: {
      bar: {
        barHeight: '100%',
        distributed: true,
        horizontal: true,
        dataLabels: {
          position: 'right',
        },
      },
    },
    colors: visaStatusColorScale,
    dataLabels:
      enabled: true,
      formatter: (val, opts) => {
        const label = opts.w.globals.labels[opts.dataPointIndex]
        return `${label}`
      },
      style: {
        colors: ['#6e8192'],
      },
    },
    xaxis: {
      categories: labels,
      labels: { show: false },
    },
    yaxis: {
      labels: { show: false },
    },
    tooltip: {
      theme: 'dark',
      y: {
        formatter: (val) => {
          return `${val.toFixed(1)}%`
        },
      },
    },
    legend: { show: false },
  }

})

const ageChartSeries = computed(() => {
  const entries = Object.entries(aggregatedByPrefecture.value.age_group).sort(([a], [b]) => {
    const getAgeStart = (s) => parseInt(s.match(/\d+/)?.[0] ?? '0')
    return getAgeStart(a) - getAgeStart(b)
  })

  const total = entries.reduce((sum, [, count]) => sum + count, 0)

  return [
    {
      data: entries.map(([_, count]) => +((count / total) * 100).toFixed(1)).filter(Boolean),
    },
  ]
})

const ageChartOptions = computed(() => {
  const sortedCategories = Object.entries(aggregatedByPrefecture.value.age_group)
    .sort(([a], [b]) => {
      const getAgeStart = (s) => parseInt(s.match(/\d+/)?.[0] ?? '0')
      return getAgeStart(a) - getAgeStart(b)
    })
    .map(([ageGroup]) => ageGroup)

  return {
    chart: {
      type: 'bar',
      height: 800,
      toolbar: { show: false },
    },
    plotOptions: {
      bar: {
        barHeight: '100%',
        distributed: true,
        horizontal: true,
        dataLabels: {
          position: 'right',
        },
      },
    },
    colors: ageGroupColorScale,
    dataLabels: {
      enabled: true,
      textAnchor: 'start',
      style: {
        colors: ['#6e8192'],
      },
      formatter: function (val, opt) {
        return opt.w.globals.labels[opt.dataPointIndex]
      },
      offsetX: 0,
    },
    xaxis: {
      categories: sortedCategories,
      labels: {
        show: false,
      },
    },
    yaxis: {
      labels: {
        show: false,
      },
    },
    tooltip: {
      theme: 'dark',
      y: {
        formatter: (val) => {
          return `${val.toFixed(1)}%`
        },
      },
    },
    legend: {
      show: false,
    },
  }
})

onMounted(() => {})
</script>

<style scoped lang="scss">
.close {
  position: absolute;
  top: 10px;
  right: 12px;
  background: none;
  font-size: 24px;
  border: none;
  cursor: pointer;
  color: #6b7280;
  transition: color 0.2s ease;

  &:hover {
    color: #111827;
  }
}

.sidebar {
  position: fixed;
  top: 0;
  right: 0;
  width: 320px;
  height: 100%;
  background: white;
  border-left: 1px solid #ccc;
  padding: 1rem;
  box-shadow: -2px 0 5px rgba(0, 0, 0, 0.1);
  overflow-y: auto;
  z-index: 1001;
  transform: translateX(100%);
  opacity: 0;
  transition:
    transform 0.3s ease-in-out,
    opacity 0.3s ease-in-out;

  //&:after {
  //  content: '';
  //  position: absolute;
  //  bottom: 0;
  //  left: 0;
  //  right: 0;
  //  height: 16px;
  //  background: linear-gradient(to bottom, rgba(255, 255, 255, 0), #f9fafb);
  //}
}

.sidebar.visible {
  transform: translateX(0%);
  opacity: 1;
}

.sidebar-title {
  font-size: 1.5rem;
  font-weight: 600;
  color: #111827; /* dark gray */
  margin-bottom: 1rem;
}

.top-nations h3 {
  font-size: 1.1rem;
  color: #374151;
  margin-bottom: 0.5rem;
}

.top-nations ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.top-nations li {
  display: flex;
  justify-content: space-between;
  padding: 0.3rem 0;
  border-bottom: 1px dashed #e5e7eb;
  font-size: 0.95rem;
}

.nation-select {
  width: 100%;
  padding: 0.5rem;
  font-size: 1rem;
  margin-bottom: 0.5rem;
}

.nation-details {
  font-size: 1rem;
  color: #111827;
}
</style>
