<template>
  <div class="check-review">
    <div class="page-intro">
      <div class="intro-title">How to use</div>
      <p class="intro-text">Paste any English review below. FakeGuard predicts fake or genuine, shows a confidence score, and explains which signals triggered the flag.</p>
    </div>
    <div class="card">
      <label>Paste a review you're unsure about (English only)</label>
      <textarea v-model="text" rows="4" placeholder="e.g. Absolutely amazing!!! Best ever, must buy!!!"></textarea>
      <button class="btn" @click="check" :disabled="loading">{{ loading ? 'Checking...' : 'Check this review' }}</button>
    </div>

    <div v-if="result" class="card result">
      <div class="verdict" :class="result.label">
        <div class="icon">{{ result.label === 'fake' ? '⚠️' : result.label === 'genuine' ? '✅' : '🌐' }}</div>
        <div class="text">
          <div class="main">{{ result.label === 'fake' ? 'Likely Fake' : result.label === 'genuine' ? 'Likely Genuine' : 'Language Not Supported' }}</div>
          <div class="sub">{{ result.language_notice || (result.confidence != null ? 'Confidence: ' + (result.confidence * 100).toFixed(0) + '%' : '') }}</div>
        </div>
      </div>

      <div v-if="result.label === 'fake' && result.reasons?.length" class="reasons">
        <div class="reason-title">Why is this review flagged?</div>
        <div class="reason-list">
          <span v-for="r in result.reasons" :key="r" class="tag">{{ r }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const text = ref('')
const loading = ref(false)
const result = ref(null)

async function check() {
  if (!text.value.trim()) return
  loading.value = true
  try {
    const { data } = await axios.post(`${API}/predict`, {
      text: text.value,
      use_ensemble: true,
    })
    result.value = data
  } catch (e) {
    alert('Error: ' + (e.response?.data?.detail || e.message))
  }
  loading.value = false
}
</script>

<style scoped>
.page-intro {
  background: linear-gradient(120deg, rgba(29, 114, 153, 0.1), rgba(29, 153, 130, 0.08));
  border: 1px solid rgba(29, 114, 153, 0.28);
  border-left: 4px solid var(--color-2);
  border-radius: 10px;
  padding: 14px 18px;
  margin: 0 0 16px;
}
.intro-title {
  font-size: 17px;
  font-weight: 700;
  color: var(--color-3);
  margin-bottom: 6px;
}
.intro-text {
  font-size: 15px;
  line-height: 1.65;
  color: var(--text);
  margin: 0;
}
.card { border: 1px solid var(--border); border-radius: 12px; padding: 16px; margin-bottom: 16px; background: var(--card); }
label { display: block; font-size: 13px; color: var(--text-soft); margin-bottom: 8px; font-weight: 500; }
textarea { width: 100%; padding: 12px; border: 1px solid var(--border); border-radius: 8px; font-size: 14px; box-sizing: border-box; resize: vertical; font-family: inherit; }
textarea:focus { outline: none; border-color: var(--color-2); }
.btn { background: var(--grad); color: #fff; border: none; padding: 10px 24px; border-radius: 8px; font-size: 14px; cursor: pointer; margin-top: 10px; }
.btn:disabled { opacity: 0.6; }

.verdict { display: flex; align-items: center; gap: 12px; padding: 16px; border-radius: 10px; }
.verdict.fake { background: #fff5f5; }
.verdict.genuine { background: #f0fff4; }
.verdict.unknown { background: #f0f7ff; }
.icon { font-size: 32px; }
.main { font-size: 18px; font-weight: 600; }
.sub { font-size: 13px; color: #666; margin-top: 2px; }

.reasons { margin-top: 12px; padding-top: 12px; border-top: 1px solid #eee; }
.reason-title { font-size: 13px; font-weight: 500; color: #444; margin-bottom: 8px; }
.tag { display: inline-block; background: #fffbeb; color: #92400e; padding: 4px 10px; border-radius: 4px; font-size: 12px; margin: 3px 4px 3px 0; }
</style>