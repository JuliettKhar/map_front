<template>
  <aside class="sidebar" :class="{ visible: visible }">
    <button class="close" aria-label="Закрыть" @click="$emit('close')">
      <svg
        xmlns="http://www.w3.org/2000/svg"
        width="20"
        height="20"
        fill="currentColor"
        viewBox="0 0 20 20"
      >
        <path
          fill-rule="evenodd"
          d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z"
          clip-rule="evenodd"
        />
      </svg>
    </button>
    <template v-if="prefecture">
      <h2 class="sidebar-title">{{ prefecture.prefName }}</h2>
      <section class="top-nations">
        <h3>上位10の国籍</h3>
        <p class="section-subtitle">*この都道府県で最も多い外国籍</p>
        <ul>
          <li v-for="(item, index) in top5Nations" :key="index">
            <div class="flag-text">
              <img
                :src="`https://flagcdn.com/w40/${item.flagCode}.png`"
                :alt="item.nationality"
                width="20"
                height="14"
                loading="lazy"
              />
              <span>{{ item.nationality }}</span>
            </div>
            <strong>{{ item.count.toLocaleString() }}人</strong>
          </li>
        </ul>
      </section>
      <section class="other-nations" v-if="donutSeries.length > 0">
        <h3>その他の国籍</h3>
        <p class="section-subtitle">*上位10位以外の構成比</p>
        <apexchart width="100%" type="pie" :options="donutOptions" :series="donutSeries" />
      </section>
      <section>
        <h3>ジェンダー構造</h3>
        <p class="section-subtitle">*男女別の人口構成比</p>
        <apexchart
          width="100%"
          type="donut"
          :options="genderChartOptions"
          :series="genderChartSeries"
        />
      </section>
      <section>
        <h3>ビザのステータス</h3>
        <p class="section-subtitle">*ビザの種類別の構成比 (%)</p>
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
        <p class="section-subtitle">*年齢グループ別の構成比 (%)</p>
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
import { countryNameToCode } from '@/utils/countries-flags'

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

function normalizeCountryName(raw: string): string {
  return raw.replace(/^\d+_\d+：?/, '').trim()
}

const top5Nations = computed(() => {
  const slicedCountries = sortedPrefData.value.slice(0, 10)
  const countriesWithFlags = slicedCountries.map((country) => {
    const code = countryNameToCode[normalizeCountryName(country.nationality)] || 'un'
    return {
      ...country,
      flagCode: code,
    }
  })

  return countriesWithFlags
})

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
      data: sorted.map(([, count]) => +((count / total) * 100).toFixed(1)),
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
    dataLabels: {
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
.sidebar {
  position: fixed;
  top: 0;
  right: 0;
  width: 340px;
  height: 100%;
  background: #ffffff;
  border-left: 1px solid #e5e7eb;
  padding: 2rem 1.5rem 3rem;
  box-shadow: -4px 0 12px rgba(0, 0, 0, 0.05);
  overflow-y: auto;
  z-index: 1001;
  transform: translateX(100%);
  opacity: 0;
  transition:
    transform 0.3s ease-in-out,
    opacity 0.3s ease-in-out;
  font-family: 'Inter', sans-serif;

  &.visible {
    transform: translateX(0%);
    opacity: 1;
  }

  section {
    background: #f9fafb;
    border-radius: 0.75rem;
    padding: 1rem 1.25rem;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
    margin-bottom: 1.5rem;

    h3 {
      font-size: 1.1rem;
      font-weight: 600;
      margin-bottom: 0.75rem;
      color: #1f2937;
    }
  }

  .sidebar-title {
    font-size: 1.6rem;
    font-weight: 700;
    color: #111827;
    margin-bottom: 1.5rem;
    border-bottom: 2px solid #f3f4f6;
    padding-bottom: 0.5rem;
  }

  .top-nations ul {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  .top-nations li {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0.5rem 0;
    border-bottom: 1px dashed #e5e7eb;
    font-size: 0.95rem;
    color: #374151;

    span {
      flex: 1;
    }

    strong {
      font-family: 'Roboto Mono', monospace; // подключи Google Fonts
      text-align: right;
      display: inline-block;
      min-width: 80px;
      font-weight: 600;
      color: #111827;
      white-space: nowrap;
    }
  }

  .close {
    position: absolute;
    top: 12px;
    right: 14px;
    background: none;
    font-size: 1.75rem;
    font-weight: 400;
    border: none;
    cursor: pointer;
    color: #6b7280;
    transition: color 0.2s ease;
    padding: 0;
    line-height: 1;

    &:hover {
      color: #111827;
    }
  }

  /* Optional scrollbar styling */
  &::-webkit-scrollbar {
    width: 8px;
  }

  &::-webkit-scrollbar-thumb {
    background-color: rgba(0, 0, 0, 0.1);
    border-radius: 4px;
  }

  &::-webkit-scrollbar-track {
    background: transparent;
  }
}
.section-subtitle {
  font-size: 0.65rem;
  color: #6b7280;
  margin-bottom: 1rem;
}

.flag-text {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
</style>
