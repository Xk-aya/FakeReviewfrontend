<template>
  <div class="predict">
    <div class="card">
      <label>Review text</label>
      <textarea v-model="text" rows="4" placeholder="Paste a product review..."></textarea>
      <div class="row-inputs">
        <input v-model="rating" type="number" min="1" max="5" placeholder="Rating (1-5)" />
        <input v-model="category" placeholder="Category" />
        <select v-model="useEnsemble">
          <option :value="true">Multi-Signal Ensemble</option>
          <option :value="false">Baseline (TF-IDF only)</option>
        </select>
      </div>
      <button class="btn" @click="analyze" :disabled="loading">{{ loading ? 'Analyzing...' : 'Analyze review' }}</button>
    </div>

    <div v-if="result" class="card result">
      <div class="verdict">
        <span :class="['badge', result.label]">{{ result.label === 'fake' ? '⚠ Likely fake' : '✓ Likely genuine' }}</span>
        <span class="conf">Confidence: {{ (result.confidence * 100).toFixed(1) }}%</span>
      </div>

      <div v-if="result.signals && result.use_ensemble" class="signals">
        <strong>Signal contributions:</strong>
        <div class="signal-bar"><span>SVC signal</span><div class="bar"><div :style="{width: (result.signals.svc_signal*100).toFixed(0)+'%'}"></div></div><span>{{ (result.signals.svc_signal*100).toFixed(0) }}%</span></div>
        <div class="signal-bar"><span>LR signal</span><div class="bar"><div :style="{width: (result.signals.lr_signal*100).toFixed(0)+'%'}"></div></div><span>{{ (result.signals.lr_signal*100).toFixed(0) }}%</span></div>
      </div>

      <div v-if="result.reasons?.length" class="reasons">
        <strong>Reason tags:</strong>
        <span v-for="r in result.reasons" :key="r" class="tag">{{ r }}</span>
      </div>

      <div class="model-info">
        <span>Model: {{ result.use_ensemble ? 'Multi-Signal Ensemble' : 'Baseline TF-IDF' }}</span>
        <span>F1 on test: {{ result.use_ensemble ? '0.9449' : '0.9489' }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const text = ref('Absolutely amazing product!!! Best purchase ever, changed my life. Must buy!')
const rating = ref('')
const category = ref('')
const useEnsemble = ref(true)
const loading = ref(false)
const result = ref(null)

async function analyze() {
  if (!text.value.trim()) return
  loading.value = true
  try {
    const { data } = await axios.post(`${API}/predict`, {
      text: text.value,
      rating: rating.value ? parseFloat(rating.value) : null,
      category: category.value || null,
      use_ensemble: useEnsemble.value,
    })
    result.value = data
  } catch (e) {
    alert('Error: ' + (e.response?.data?.detail || e.message))
  }
  loading.value = false
}
</script>

<style scoped>
.card { border: 1px solid #e5e5e5; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
label { display: block; font-size: 12px; color: #888; margin-bottom: 6px; }
textarea, input, select { width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 8px; font-size: 14px; margin-bottom: 10px; box-sizing: border-box; }
.row-inputs { display: flex; gap: 10px; }
.row-inputs > * { flex: 1; }
.btn { background: #000; color: #fff; border: none; padding: 10px 20px; border-radius: 8px; font-size: 14px; cursor: pointer; }
.verdict { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
.badge { padding: 8px 16px; border-radius: 6px; font-weight: 500; font-size: 15px; }
.badge.fake { background: #fde8e8; color: #c53030; }
.badge.genuine { background: #e6ffed; color: #276749; }
.conf { font-size: 14px; color: #555; }
.signals { margin: 12px 0; }
.signal-bar { display: flex; align-items: center; gap: 8px; margin: 6px 0; font-size: 13px; }
.signal-bar .bar { flex: 1; height: 8px; background: #eee; border-radius: 4px; overflow: hidden; }
.signal-bar .bar > div { height: 100%; background: #333; border-radius: 4px; }
.reasons { margin-top: 12px; }
.tag { display: inline-block; background: #fffbeb; color: #92400e; padding: 4px 10px; border-radius: 4px; font-size: 12px; margin: 3px 4px 3px 0; }
.model-info { margin-top: 12px; font-size: 12px; color: #888; display: flex; gap: 16px; }
</style>
