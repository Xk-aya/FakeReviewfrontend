<template>
  <div class="url-analysis">
    <div class="card">
      <label>Product URL (Amazon)</label>
      <input v-model="url" placeholder="https://www.amazon.com/dp/B08N5WRWNW" />
      <p class="hint">Paste an Amazon product URL. The system extracts ASIN and analyzes all reviews.</p>
      <button class="btn" @click="analyze" :disabled="loading">{{ loading ? 'Fetching & Analyzing...' : 'Analyze product reviews' }}</button>
    </div>

    <div v-if="result" class="card result">
      <div class="product-header">
        <h3>{{ result.product_name }}</h3>
        <span class="asin">ASIN: {{ result.asin }}</span>
      </div>

      <div class="summary">
        <div class="stat-box">
          <div class="num">{{ result.total_reviews }}</div>
          <div class="label">Total reviews</div>
        </div>
        <div class="stat-box flagged">
          <div class="num">{{ result.flagged_count }}</div>
          <div class="label">Flagged suspicious</div>
        </div>
        <div class="stat-box pct">
          <div class="num">{{ result.suspicious_pct }}%</div>
          <div class="label">Suspicious rate</div>
        </div>
      </div>

      <div v-if="result.flagged.length" class="flagged-section">
        <strong>Flagged reviews:</strong>
        <div v-for="item in result.flagged" :key="item.index" class="flag-row">
          <div class="flag-text">{{ item.text }}</div>
          <div class="flag-meta">
            <span :class="['lbl', item.label]">{{ item.label }}</span>
            <span class="conf">{{ (item.confidence*100).toFixed(0) }}%</span>
          </div>
          <div class="flag-reasons">
            <span v-for="r in item.reasons" :key="r" class="mini-tag">{{ r }}</span>
          </div>
        </div>
      </div>

      <div v-if="result.message" class="demo-note">{{ result.message }}</div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const url = ref('https://www.amazon.com/dp/B08N5WRWNW')
const loading = ref(false)
const result = ref(null)

async function analyze() {
  if (!url.value.trim()) return
  loading.value = true
  try {
    const { data } = await axios.post(`${API}/analyze_url`, { url: url.value })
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
input { width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 8px; font-size: 14px; margin-bottom: 6px; box-sizing: border-box; }
.hint { font-size: 12px; color: #999; margin-bottom: 12px; }
.btn { background: #000; color: #fff; border: none; padding: 10px 20px; border-radius: 8px; font-size: 14px; cursor: pointer; }
.product-header { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 16px; }
.product-header h3 { margin: 0; font-size: 18px; }
.asin { font-size: 12px; color: #888; }
.summary { display: flex; gap: 12px; margin-bottom: 16px; }
.stat-box { flex: 1; border: 1px solid #eee; border-radius: 10px; padding: 14px; text-align: center; }
.stat-box .num { font-size: 28px; font-weight: 500; }
.stat-box .label { font-size: 12px; color: #888; margin-top: 4px; }
.stat-box.flagged .num { color: #c53030; }
.stat-box.pct .num { color: #b7791f; }
.flagged-section { margin-top: 16px; }
.flag-row { padding: 12px 0; border-bottom: 1px solid #eee; }
.flag-row:last-child { border-bottom: none; }
.flag-text { font-size: 13px; color: #444; margin-bottom: 6px; }
.flag-meta { display: flex; gap: 8px; align-items: center; margin-bottom: 4px; }
.lbl { padding: 2px 10px; border-radius: 4px; font-size: 11px; font-weight: 500; }
.lbl.fake { background: #fde8e8; color: #c53030; }
.conf { font-size: 12px; color: #888; }
.mini-tag { display: inline-block; background: #fffbeb; color: #92400e; padding: 2px 6px; border-radius: 3px; font-size: 11px; margin: 2px 3px 2px 0; }
.demo-note { font-size: 12px; color: #888; margin-top: 12px; font-style: italic; }
</style>
