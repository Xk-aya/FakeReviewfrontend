<template>
  <div class="product-check">
    <div class="page-intro">
      <div class="intro-title">How to use</div>
      <p class="intro-text">Pick a category, click any product, and inspect every review — each one is labelled fake or genuine, with the most suspicious highlighted so you can judge for yourself.</p>
    </div>
    <div class="card">
      <label>Select a product category</label>
      <div class="select-row">
        <select v-model="selectedCategory" @change="onCategoryChange">
          <option value="">Select category</option>
          <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.name }}</option>
        </select>
        <select v-model="selectedSubcategory" @change="onSubcategoryChange" :disabled="!subcategories.length">
          <option value="">Select subcategory</option>
          <option v-for="sub in subcategories" :key="sub.id" :value="sub.id">{{ sub.name }}</option>
        </select>
      </div>
    </div>

    <div v-if="products.length" class="products-grid">
      <div v-for="prod in products" :key="prod.id" class="product-card" @click="selectProduct(prod.id)">
        <div class="prod-name">{{ prod.name }}</div>
        <div class="prod-meta">
          <span :class="['trust-badge', trustLevel(prod.stats.suspicious_pct)]">
            {{ trustText(prod.stats.suspicious_pct) }}
          </span>
          <span class="count">{{ prod.stats.total_reviews }} reviews</span>
        </div>
      </div>
    </div>

    <div v-if="productDetail" class="card detail">
      <div class="detail-header">
        <h4>{{ productDetail.name }}</h4>
        <div class="trust-score">
          Trust Score: <strong>{{ (100 - productDetail.stats.suspicious_pct).toFixed(0) }}%</strong>
        </div>
      </div>
      <p class="hint">Suspicious rate: {{ productDetail.stats.suspicious_pct }}% ({{ productDetail.stats.flagged_count }} / {{ productDetail.stats.total_reviews }} reviews)</p>

      <div v-if="topSuspicious.length" class="top-suspicious">
        <div class="section-title">⚠ Most suspicious reviews (top {{ topSuspicious.length }}) — judge for yourself:</div>
        <div v-for="(r, i) in topSuspicious" :key="i" class="suspect-card">
          <div class="suspect-head">
            <span class="badge fake">⚠ Fake</span>
            <span class="conf">{{ (r.prediction.proba_fake * 100).toFixed(0) }}% fake probability</span>
          </div>
          <p class="suspect-text">{{ r.text }}</p>
          <div v-if="r.reasons?.length" class="reasons-row">
            <span v-for="t in r.reasons" :key="t" class="mini-tag">{{ t }}</span>
          </div>
        </div>
      </div>

      <div class="section-title">All reviews ({{ productDetail.reviews.length }})</div>
      <div class="review-list full">
        <div v-for="(r, i) in productDetail.reviews" :key="i" class="review-row" :class="r.prediction.label">
          <div class="review-row-head">
            <span :class="['badge', r.prediction.label]">{{ r.prediction.label === 'fake' ? '⚠ Fake' : '✓ Genuine' }}</span>
            <span v-if="r.rating" class="stars">{{ '★'.repeat(Math.round(r.rating)) }}{{ '☆'.repeat(5 - Math.round(r.rating)) }}</span>
            <span class="conf">{{ (r.prediction.confidence * 100).toFixed(0) }}% confidence</span>
          </div>
          <p class="r-text">{{ r.text }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, nextTick } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const categories = ref([])
const selectedCategory = ref('')
const selectedSubcategory = ref('')
const subcategories = ref([])
const products = ref([])
const productDetail = ref(null)

const topSuspicious = computed(() => {
  if (!productDetail.value) return []
  return [...productDetail.value.reviews]
    .filter(r => r.prediction.label === 'fake')
    .sort((a, b) => (b.prediction.proba_fake ?? 0) - (a.prediction.proba_fake ?? 0))
    .slice(0, 3)
})

function trustLevel(pct) {
  if (pct < 15) return 'high'
  if (pct < 30) return 'medium'
  return 'low'
}
function trustText(pct) {
  if (pct < 15) return 'Highly Trusted'
  if (pct < 30) return 'Mixed'
  return 'Suspicious'
}

async function loadCategories() {
  const { data } = await axios.get(`${API}/browser/categories`)
  categories.value = data.categories || []
}
function onCategoryChange() {
  selectedSubcategory.value = ''
  products.value = []
  productDetail.value = null
  const cat = categories.value.find(c => c.id === selectedCategory.value)
  subcategories.value = cat ? cat.subcategories : []
}
async function onSubcategoryChange() {
  products.value = []
  productDetail.value = null
  if (!selectedSubcategory.value) return
  const { data } = await axios.get(`${API}/browser/products?subcategory=${selectedSubcategory.value}`)
  products.value = data.products || []
}
async function selectProduct(pid) {
  const { data } = await axios.get(`${API}/browser/product/${pid}`)
  productDetail.value = data
  await nextTick()
  document.querySelector('.card.detail')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

onMounted(loadCategories)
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
.select-row { display: flex; gap: 10px; }
select { flex: 1; padding: 10px; border: 1px solid var(--border); border-radius: 8px; font-size: 14px; background: var(--card); color: var(--text); }
select:focus { outline: none; border-color: var(--color-2); }

.products-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 12px; margin-bottom: 16px; }
.product-card { border: 1px solid var(--border); border-radius: 10px; padding: 14px; cursor: pointer; transition: all 0.2s; background: var(--card); }
.product-card:hover { border-color: var(--color-1); box-shadow: 0 4px 14px rgba(29, 114, 153, 0.14); }
.prod-name { font-size: 14px; font-weight: 500; margin-bottom: 8px; line-height: 1.4; }
.prod-meta { display: flex; justify-content: space-between; align-items: center; }
.trust-badge { font-size: 11px; padding: 3px 8px; border-radius: 4px; font-weight: 500; }
.trust-badge.high { background: #e6ffed; color: #276749; }
.trust-badge.medium { background: #fffbeb; color: #92400e; }
.trust-badge.low { background: #fde8e8; color: #c53030; }
.count { font-size: 12px; color: #999; }

.detail-header { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 8px; }
.detail-header h4 { margin: 0; font-size: 18px; }
.trust-score { font-size: 14px; color: #444; }
.hint { font-size: 12px; color: var(--text-soft); margin-bottom: 16px; }

.section-title { font-size: 13px; font-weight: 600; color: var(--text-h); margin: 16px 0 10px; }

.top-suspicious { margin-bottom: 8px; }
.suspect-card { border: 1px solid #f3c1c1; border-left: 4px solid #c53030; background: #fff8f8; border-radius: 8px; padding: 12px 14px; margin-bottom: 10px; }
.suspect-head { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
.suspect-head .conf { font-size: 12px; color: #c53030; font-weight: 600; }
.suspect-text { font-size: 13px; color: #333; line-height: 1.6; margin: 0 0 8px; }
.reasons-row { display: flex; gap: 6px; flex-wrap: wrap; }

.badge { font-size: 11px; padding: 3px 10px; border-radius: 4px; font-weight: 600; }
.badge.fake { background: #fde8e8; color: #c53030; }
.badge.genuine { background: #e6ffed; color: #276749; }

.review-list.full { display: flex; flex-direction: column; gap: 8px; max-height: 520px; overflow-y: auto; }
.review-row { border: 1px solid var(--border); border-radius: 8px; padding: 10px 12px; }
.review-row.fake { border-left: 4px solid #c53030; background: #fffdfd; }
.review-row.genuine { border-left: 4px solid #276749; }
.review-row-head { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
.stars { color: #f6ad55; font-size: 13px; letter-spacing: 1px; }
.review-row-head .conf { font-size: 12px; color: var(--text-soft); }
.r-text { font-size: 13px; color: #444; line-height: 1.55; margin: 0; }
</style>