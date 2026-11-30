<template>
  <div class="url-check">
    <div class="card">
      <label>Paste an Amazon product link</label>
      <input v-model="url" placeholder="https://www.amazon.com/dp/B08N5WRWNW" />
      <p class="hint">We'll scan the reviews and flag suspicious ones.</p>
      <button class="btn" @click="analyze" :disabled="loading">{{ loading ? 'Scanning...' : 'Analyze product' }}</button>
    </div>

    <div v-if="result" class="card result">
      <div class="product-header">
        <h4>{{ result.product_name }}</h4>
        <span :class="['trust-badge', trustClass]">{{ trustText }}</span>
      </div>

      <div class="summary">
        <div class="stat-box">
          <div class="num">{{ result.total_reviews }}</div>
          <div class="label">Total reviews</div>
        </div>
        <div class="stat-box flagged">
          <div class="num">{{ result.flagged_count }}</div>
          <div class="label">Suspicious</div>
        </div>
        <div class="stat-box pct">
          <div class="num">{{ result.suspicious_pct }}%</div>
          <div class="label">Fake rate</div>
        </div>
      </div>

      <div v-if="result.flagged.length" class="flagged-section">
        <div class="section-title">Suspicious reviews found:</div>
        <div v-for="item in result.flagged.slice(0, 5)" :key="item.index" class="flag-row">
          <div class="flag-text">{{ item.text }}</div>
          <div class="flag-meta">
            <span class="conf">{{ (item.confidence * 100).toFixed(0) }}% confidence</span>
          </div>
          <div class="flag-tags">
            <span v-for="r in item.reasons" :key="r" class="mini-tag">{{ r }}</span>
          </div>
        </div>
        <p v-if="result.flagged.length > 5" class="more">+ {{ result.flagged.length - 5 }} more flagged reviews</p>
      </div>

      <div v-if="result.message" class="demo-note">{{ result.message }}</div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const url = ref('https://www.amazon.com/dp/B08N5WRWNW')
const loading = ref(false)
const result = ref(null)

const trustClass = computed(() => {
  if (!result.value) return ''
  const pct = result.value.suspicious_pct
  if (pct < 15) return 'high'
  if (pct < 30) return 'medium'
  return 'low'
})

const trustText = computed(() => {
  if (!result.value) return ''
  const pct = result.value.suspicious_pct
  if (pct < 15) return 'Highly Trusted'
  if (pct < 30) return 'Mixed'
  return 'Suspicious'
})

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
.card { border: 1px solid var(--border); border-radius: 12px; padding: 16px; margin-bottom: 16px; background: var(--card); }
label { display: block; font-size: 13px; color: var(--text-soft); margin-bottom: 8px; font-weight: 500; }
input { width: 100%; padding: 10px; border: 1px solid var(--border); border-radius: 8px; font-size: 14px; box-sizing: border-box; }
input:focus { outline: none; border-color: var(--color-2); }
.hint { font-size: 12px; color: var(--text-soft); margin-bottom: 12px; }
.btn { background: var(--grad); color: #fff; border: none; padding: 10px 20px; border-radius: 8px; font-size: 14px; cursor: pointer; margin-top: 8px; }
.btn:disabled { opacity: 0.6; }

.product-header { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 16px; }
.product-header h4 { margin: 0; font-size: 18px; }
.trust-badge { font-size: 12px; padding: 4px 12px; border-radius: 4px; font-weight: 500; }
.trust-badge.high { background: #e6ffed; color: #276749; }
.trust-badge.medium { background: #fffbeb; color: #92400e; }
.trust-badge.low { background: #fde8e8; color: #c53030; }

.summary { display: flex; gap: 12px; margin-bottom: 16px; }
.stat-box { flex: 1; border: 1px solid #eee; border-radius: 10px; padding: 14px; text-align: center; }
.stat-box .num { font-size: 28px; font-weight: 500; }
.stat-box .label { font-size: 12px; color: #888; margin-top: 4px; }
.stat-box.flagged .num { color: #c53030; }
.stat-box.pct .num { color: #b7791f; }

.flagged-section { margin-top: 16px; padding-top: 16px; border-top: 1px solid #eee; }
.section-title { font-size: 13px; font-weight: 500; margin-bottom: 10px; color: #444; }
.flag-row { padding: 10px 0; border-bottom: 1px solid #f0f0f0; }
.flag-row:last-child { border-bottom: none; }
.flag-text { font-size: 13px; color: #444; margin-bottom: 6px; line-height: 1.5; }
.flag-meta { margin-bottom: 4px; }
.conf { font-size: 12px; color: #888; }
.flag-tags { display: flex; gap: 6px; flex-wrap: wrap; }
.mini-tag { display: inline-block; background: #fffbeb; color: #92400e; padding: 2px 8px; border-radius: 3px; font-size: 11px; }
.more { font-size: 12px; color: #888; text-align: center; margin-top: 10px; }
.demo-note { font-size: 12px; color: #888; margin-top: 12px; font-style: italic; }
</style>