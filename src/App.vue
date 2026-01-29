<template>
  <div>
    <h1>Planner</h1>

    <div v-if="loading">Загрузка...</div>
    <div v-if="error">{{ error }}</div>

    <table v-if="rows.length > 0">
      <thead>
      <tr>
        <th>SKU</th>
        <th>Sub SKU</th>
        <th>Тип значения</th>
        <th>History Y0</th>
        <th>Planning Y1</th>
        <th>Contribution Growth</th>
      </tr>
      </thead>
      <tbody>
      <PlannerRow
          v-for="(row, index) in rows"
          :key="index"
          :row="row"
          @refresh="loadData"
      />
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
import PlannerRow from './components/PlannerRow.vue'

const rows = ref([])
const loading = ref(false)
const error = ref(null)

const loadData = async () => {
  loading.value = true
  error.value = null
  try {
    const res = await axios.get('http://localhost:3000/api/planner')
    rows.value = normalizeRows(res.data.data, res.data.metadata)
  } catch (e) {
    error.value = e.response?.data?.message || e.message
  } finally {
    loading.value = false
  }
}

const normalizeRows = (data, metadata = []) => {
  const result = []

  const metadataMap = {}
  const flattenMetadata = (nodes) => {
    nodes.forEach(node => {
      metadataMap[node.uid] = node
      if (node.children) flattenMetadata(node.children)
    })
  }
  flattenMetadata(metadata)

  const processNode = (node, level = 0, parentName = '', parentMetadata = null) => {
    const metadataNode = metadataMap[node.uid]

    if (node.children && node.children.length > 0) {
      node.children.forEach((child) => {
        processNode(child, level + 1, level === 1 ? node.name : parentName, level === 1 ? metadataNode : parentMetadata)
      })
    }

    if(!node.historyY0 || !node.planningY1){
      return;
    }

    const valueTypes = metadataNode.valueTypes.map(vt => vt.toLowerCase())
    let skuName = ''
    let skuSubName = ''

    if(metadataNode.type == "TotalSku"){
      skuName = 'TOTAL'
      skuSubName = 'ВСЕГО'
    }
    else if ( metadataNode.type == "Sku" ){
      skuName = node.name
      skuSubName = 'ИТОГО SKU'
    }
    else if ( metadataNode.type == "SubSku" ){
      skuName = parentName
      skuSubName = node.name
    }

    valueTypes.forEach((valueType) => {
      const vtLower = valueType.toLowerCase()
      const vtUpper = valueType.toUpperCase()
      const mPlanning = metadataNode?.planningY1?.[vtLower]
      const mHistory = metadataNode?.historyY0?.[vtLower]
      const mGrowth = metadataNode?.contributionGrowth
      const mName = metadataNode?.name
      const mParentName = parentMetadata?.name

      result.push({
        uid: node.uid,
        level,
        skuName,
        skuSubName,
        valueType: vtUpper,
        historyY0: node.historyY0[vtLower],
        planningY1: node.planningY1[vtLower],
        contributionGrowth: (node.contributionGrowth != null && node.contributionGrowth > 0 && vtUpper == "AMOUNT") ? node.contributionGrowth : null,
        isEditable: mPlanning?.isEditable || false,
        skuColor: mParentName?.color,
        subSkuColor: mName?.color,
        historyColor: mHistory?.color,
        planningColor: mPlanning?.color,
        growthColor: mGrowth?.color,
      })
    })
  }

  data.forEach((item) => processNode(item, 0))

  // Calculate rowspans
  const withRowspans = []
  const skuMap = {}

  result.forEach((r) => {
    const key = r.skuName
    if (!skuMap[key]) skuMap[key] = []
    skuMap[key].push(r)
  })

  Object.values(skuMap).forEach((skuRows) => {
    const skuRowspan = skuRows.length
    let firstSku = true

    const subMap = {}
    skuRows.forEach((r) => {
      const subKey = r.skuSubName || '_empty_'
      if (!subMap[subKey]) subMap[subKey] = []
      subMap[subKey].push(r)
    })

    Object.values(subMap).forEach((subRows) => {
      const subRowspan = subRows.length
      let firstSub = true

      subRows.forEach((r) => {
        withRowspans.push({
          ...r,
          showSku: firstSku,
          skuRowspan: firstSku ? skuRowspan : 0,
          showSkuSub: firstSub,
          skuSubRowspan: firstSub ? subRowspan : 0,
        })
        firstSku = false
        firstSub = false
      })
    })
  })

  return withRowspans
}

onMounted(loadData)
</script>

<style scoped>
</style>
