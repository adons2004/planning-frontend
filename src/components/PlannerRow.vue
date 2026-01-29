<template>
  <tr>
    <td class="name-cell" v-if="row.showSku" :rowspan="row.skuRowspan" :style="{ color: row.skuColor }">{{ row.skuName }}</td>
    <td class="name-cell" v-if="row.showSkuSub" :rowspan="row.skuSubRowspan" :style="{ color: row.subSkuColor }">{{ row.skuSubName }}</td>
    <td class="name-cell" :style="{ color: row.subSkuColor }">{{ row.valueType }}</td>
    <td class="name-cell" :class="{'font-bold': row.level < 2}" :style="{ color: row.historyColor }">{{ format(row.historyY0, row.valueType) }}</td>
    <td class="name-cell">
      <input
          v-if="row.isEditable"
          type="text"
          v-model.number="row.planningY1"
          @blur="updateValue"
          :style="{ color: row.planningColor }"
      />
      <span v-else :class="{'font-bold': row.level < 2}" :style="{ color: row.planningColor }">{{ format(row.planningY1, row.valueType) }}</span>
    </td>
    <td class="name-cell" :class="{'font-bold': row.level < 2}" :style="{ color: row.growthColor }">{{ formatPercent(row.contributionGrowth) }}</td>
  </tr>
</template>

<script setup>
import axios from 'axios'

const props = defineProps({
  row: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['refresh'])

const updateValue = async () => {
  try {
    const vtLower = props.row.valueType.toLowerCase()
    await axios.patch(`http://localhost:3000/api/planner`, {
      subSkuUid: props.row.uid,
      [vtLower]: props.row.planningY1
    })
    emit('refresh')
  } catch (e) {
    console.error('Ошибка сохранения:', e)
  }
}

const format = (v, valueType) => {
  if (v === null || v === undefined || v === '') return '—'
  const num = Number(v)
  const isPrice = valueType === 'PRICE'
  const parts = num.toFixed(isPrice ? 2 : 0).split('.')
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, ' ')
  return parts.join('.')
}

const formatPercent = (v) => {
  if (v === null || v === undefined || v === '') return '—'
  return Number(v).toFixed(1) + '%'
}
</script>
