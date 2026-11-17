<template>
  <div class="batch">
    <div class="card">
      <label>Paste reviews (one per line)</label>
      <textarea v-model="texts" rows="6"></textarea>
      <button class="btn" @click="analyze" :disabled="loading">{{ loading ? 'Analyzing...' : 'Run batch analysis' }}</button>
    </div>
    <div v-if="result" class="card stats">
      <strong>{{ result.total }}</strong> reviews analyzed · <strong>{{ result.flagged_count }}</strong> flagged suspicious
      <div v-if="result.flagged.length" class="list">
        <div v-for="item in result.flagged" :key="item.index" class="row">
          <div class="txt">{{ item.text }}</div>
          <div class="meta">
            <span :class="['lbl', item.label]">{{ item.label }}</span>
            <span class="conf">{{ (item.confidence*100).toFixed(0) }}%</span>
          </div>
        </div>
      </div>
      <div v-else class="none">No suspicious reviews detected.</div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const texts = ref(`Absolutely amazing product!!! Best purchase ever, changed my life. Must buy!
Bought this for my dad, he uses it daily. Solid sound for the price.
Good product ok, fast delivery fine, satisfied works
Terrible, broke in a day, do not buy
Best earbuds ever!!! Must buy now!!! Amazing!!!
Love the noise cancellation. Perfect for commuting.`)
const loading = ref(false)
const result = ref(null)

async function analyze() {
  const lines = texts.value.split('\n').filter(l => l.trim())
  if (!lines.length) return
  loading.value = true
  try {
    const { data } = await axios.post(`${API}/predict_batch`, { reviews: lines })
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
textarea { width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 8px; font-size: 14px; margin-bottom: 10px; box-sizing: border-box; }
.btn { background: #000; color: #fff; border: none; padding: 10px 20px; border-radius: 8px; font-size: 14px; cursor: pointer; }
.stats { font-size: 14px; }
.list { margin-top: 12px; }
.row { display: flex; justify-content: space-between; align-items: flex-start; padding: 10px 0; border-bottom: 1px solid #eee; }
.row:last-child { border-bottom: none; }
.txt { flex: 1; font-size: 13px; color: #444; padding-right: 12px; }
.meta { text-align: right; white-space: nowrap; }
.lbl { display: inline-block; padding: 3px 10px; border-radius: 4px; font-size: 11px; font-weight: 500; }
.lbl.fake { background: #fde8e8; color: #c53030; }
.lbl.genuine { background: #e6ffed; color: #276749; }
.conf { font-size: 12px; color: #888; margin-left: 6px; }
.none { color: #888; margin-top: 10px; font-size: 13px; }
</style>
