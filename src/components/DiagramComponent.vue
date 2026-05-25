<template>
  <div class="network-component-wrapper">
    <div class="network-card">
      <div class="network-wrapper">
        <div class="legend-panel">
          <div class="route-info q-mb-md" v-if="tuyenId || maTuyen">
            <div class="text-caption text-grey-5 text-uppercase text-weight-bold">Tuyến đang xem</div>
            <div class="text-subtitle2 text-amber text-weight-bold ellipsis" style="max-width: 180px;">
              {{ maTuyen || 'Đang dùng ID' }}
            </div>
            <div class="text-caption text-grey-6 ellipsis" style="max-width: 180px;" v-if="tuyenId">
              ID: {{ tuyenId }}
            </div>
          </div>
          
          <q-separator dark class="q-my-sm" v-if="tuyenId || maTuyen" />

          <h3 class="legend-title">Chú thích</h3>
          <div class="legend-items">
            <div class="legend-item">
              <q-icon name="apartment" color="amber" size="22px" />
              <span>Trạm Bắt Đầu</span>
            </div>
            <div class="legend-item">
              <q-icon name="hub" color="blue" size="22px" />
              <span>Măng xông</span>
            </div>
            <div class="legend-item">
              <q-icon name="person" color="grey-4" size="22px" />
              <span>Khách hàng</span>
            </div>
          </div>
        </div>

        <div ref="networkContainer" class="network-canvas"></div>

        <q-inner-loading :showing="loading" dark color="primary">
          <q-spinner-cube size="50px" />
          <div class="q-mt-sm text-grey-4">Đang tải cấu trúc tuyến...</div>
        </q-inner-loading>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import { Network } from 'vis-network'
import { DataSet } from 'vis-data'
import axios from 'axios'

const props = defineProps({
  tuyenId: {
    type: String,
    default: ''
  },
  maTuyen: {
    type: String,
    default: ''
  }
})

const networkContainer = ref(null)
let networkInstance = null
const loading = ref(false)

const fontOption = { color: '#f1f5f9', size: 12, strokeWidth: 2, strokeColor: '#0f172a' }
const iconFace = "'Material Icons'"

const mapNodeStyle = (rawNode) => {
  const type = rawNode.customData?.type || 'Khách hàng'
  let iconConfig = { face: iconFace, code: '\ue7fd', color: '#e2e8f0', size: 30 }

  if (type.includes('Trạm')) {
    iconConfig = { face: iconFace, code: '\uea40', color: '#f59e0b', size: 45 }
  } else if (type.includes('Măng xông')) {
    iconConfig = { face: iconFace, code: '\ue9f4', color: '#3b82f6', size: 38 }
  }

  return {
    ...rawNode,
    shape: 'icon',
    icon: iconConfig,
    font: { ...fontOption, vadjust: iconConfig.size === 45 ? 40 : 35 }
  }
}

const loadDiagramData = async () => {
  const apiParams = {}
  
  if (props.tuyenId && props.tuyenId.trim() !== '') {
    apiParams.tuyen_id = props.tuyenId
  } else if (props.maTuyen && props.maTuyen.trim() !== '') {
    apiParams.ma_tuyen = props.maTuyen
  } else {
    return
  }

  loading.value = true
  try {
    await document.fonts.load('12px "Material Icons"')

    const response = await axios.get('/api/v1/routing/diagram', {
      params: apiParams,
      headers: { 'accept': 'application/json' }
    })
    
    const apiResponse = response.data 
    if (!apiResponse || !apiResponse.success || !apiResponse.data) {
      console.error("Dữ liệu không đúng cấu trúc hoặc success=false")
      return
    }

    const actualData = apiResponse.data
    const formattedNodes = (actualData.nodes || []).map(node => mapNodeStyle(node))
    
    const nodes = new DataSet(formattedNodes)
    const edges = new DataSet(actualData.edges || [])

    const options = {
      nodes: { physics: true },
      edges: {
        color: { color: '#22c55e', highlight: '#4ade80' },
        width: 2,
        font: { color: '#94a3b8', size: 10, align: 'top' },
        smooth: { type: 'curvedCW', roundness: 0.2 }
      },
      physics: {
        enabled: true,
        solver: 'forceAtlas2Based',
        forceAtlas2Based: { gravitationalConstant: -150, springLength: 150, springConstant: 0.05, damping: 0.4, avoidOverlap: 1 },
        stabilization: { iterations: 100 }
      },
      interaction: { hover: true, zoomView: true, dragNodes: true } 
    }

    if (networkInstance) {
      networkInstance.destroy()
      networkInstance = null
    }
    
    networkInstance = new Network(networkContainer.value, { nodes, edges }, options)

    networkInstance.on('hoverNode', () => { document.body.style.cursor = 'pointer' })
    networkInstance.on('hoverEdge', () => { document.body.style.cursor = 'alias' })
    networkInstance.on('blurNode', () => { document.body.style.cursor = 'default' })
    networkInstance.on('blurEdge', () => { document.body.style.cursor = 'default' })

    setTimeout(() => {
      if (networkInstance) networkInstance.fit()
    }, 300)

  } catch (error) {
    console.error("Lỗi tải sơ đồ cho tuyến cáp:", error)
  } finally {
    loading.value = false
  }
}

watch([() => props.tuyenId, () => props.maTuyen], () => {
  loadDiagramData()
})

onMounted(() => {
  loadDiagramData()
})

onBeforeUnmount(() => {
  if (networkInstance) {
    networkInstance.destroy()
    networkInstance = null
  }
})
</script>

<style scoped>
.network-component-wrapper { width: 100%; height: 100%; padding: 4px; background: #0f172a; }
.network-card { background: rgba(30, 41, 59, 0.4); border: 1px solid #334155; border-radius: 16px; overflow: hidden; width: 100%; }
.network-wrapper { position: relative; width: 100%; height: 74vh; }
.network-canvas { width: 100%; height: 100%; min-height: 450px; }
.legend-panel { position: absolute; left: 20px; top: 20px; z-index: 10; background: rgba(15, 23, 42, 0.9); border: 1px solid #334155; border-radius: 12px; padding: 16px; backdrop-filter: blur(8px); }
.legend-title { font-size: 0.75rem; font-weight: 800; color: #94a3b8; margin: 0 0 12px 0; text-transform: uppercase; letter-spacing: 1px; }
.legend-items { display: flex; flex-direction: column; gap: 12px; }
.legend-item { display: flex; align-items: center; gap: 12px; font-size: 0.9rem; color: #cbd5e1; }
</style>