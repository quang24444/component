<template>
  <q-page class="q-pa-md bg-slate-900">
    <div class="row q-col-gutter-md">
      <div class="col-12">
        <h1 class="text-h5 text-white text-weight-bold q-my-sm">Môi trường Test Component</h1>
        
        <div class="q-gutter-sm q-mb-md">
          <q-btn color="purple" label="Test bằng tuyenId" @click="useId" />
          <q-btn color="teal" label="Test bằng maTuyen" @click="useMa" />
        </div>
      </div>

      <div class="col-12">
        <CableDiagramComponent :tuyen-id="currentId" :ma-tuyen="currentMa" />
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'
import CableDiagramComponent from 'components/DiagramComponent.vue'

const currentId = ref('f40a5c05b3224ad2a8d0beceb2b21054')
const currentMa = ref('')

const useId = () => {
  currentMa.value = ''
  currentId.value = 'f40a5c05b3224ad2a8d0beceb2b21054'
}

const useMa = () => {
  currentId.value = ''
  currentMa.value = '2.124019-106007'
}
</script>

<style scoped>
.bg-slate-900 { background: #0f172a; min-height: 100vh; }
</style>