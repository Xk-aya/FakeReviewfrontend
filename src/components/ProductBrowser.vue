<template>
  <div class="product-browser">
    <div class="card">
      <h3>Product Browser</h3>
      <p class="hint">Browse products by category and inspect all their reviews with automatic fake detection.</p>

      <div class="cascade-selects">
        <div class="select-group">
          <label>大类</label>
          <select v-model="selectedCategory" @change="onCategoryChange">
            <option value="">选择大类</option>
            <option v-for="cat in categories" :key="cat.id" :value="cat.id">{{ cat.name }}</option>
          </select>
        </div>

        <div class="select-group">
          <label>中类</label>
          <select v-model="selectedSubcategory" @change="onSubcategoryChange" :disabled="!subcategories.length">
            <option value="">选择中类</option>
            <option v-for="sub in subcategories" :key="sub.id" :value="sub.id">{{ sub.name }}</option>
          </select>
        </div>

        <div class="select-group">
          <label>商品</label>
          <select v-model="selectedProduct" @change="onProductChange" :disabled="!products.length">
            <option value="">选择商品</option>
            <option v-for="prod in products" :key="prod.id" :value="prod.id">{{ prod.name }}</option>
          </select>
        </div>
      </div>
    </div>

    <div v-if="productDetail" class="card product-detail">
      <div class="product-header">
        <h4>{{ productDetail.name }}</h4>
        <span class="asin">ASIN: {{ productDetail.asin }}</span>
      </div>

      <div class="summary">
        <div class="stat-box">
          <div class="num">{{ productDetail.stats.total_reviews }}</div>
          <div class="label">Total reviews</div>
        </div>
        <div class="stat-box flagged">
          <div class="num">{{ productDetail.stats.flagged_count }}</div>
          <div class="label">Flagged suspicious</div>
        </div>
        <div class="stat-box pct">
          <div class="num">{{ productDetail.stats.suspicious_pct }}%</div>
          <div class="label">Suspicious rate</div>
        </div>
      </div>

      <div class="risk-bar">
        <div class="risk-label">Risk level</div>
        <div class="risk-track">
          <div class="risk-fill" :style="{ width: productDetail.stats.suspicious_pct + '%', background: riskColor }"></div>
        </div>
        <div class="risk-text" :style="{ color: riskColor }">{{ riskLabel }}</div>
      </div>
    </div>

    <div v-if="productDetail" class="reviews-section">
      <h4>All Reviews ({{ productDetail.reviews.length }})</h4>
      <div v-for="(review, idx) in productDetail.reviews" :key="idx" class="review-card" :class="review.prediction.label">
        <div class="review-header">
          <span class="review-num">#{{ idx + 1 }}</span>
          <span v-if="review.rating" class="stars">{{ '★'.repeat(Math.round(review.rating)) }}{{ '☆'.repeat(5 - Math.round(review.rating)) }}</span>
          <span :class="['badge', review.prediction.label]">
            {{ review.prediction.label === 'fake' ? '⚠ Fake' : '✓ Genuine' }}
          </span>
          <span class="conf">{{ (review.prediction.confidence * 100).toFixed(0) }}%</span>
        </div>
        <p class="review-text">{{ review.text }}</p>
        <div v-if="review.reasons.length" class="reasons">
          <span v-for="r in review.reasons" :key="r" class="mini-tag">{{ r }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const categories = ref([])
const selectedCategory = ref('')
const selectedSubcategory = ref('')
const selectedProduct = ref('')
const subcategories = ref([])
const products = ref([])
const productDetail = ref(null)

function normalizeId(value) {
  return String(value ?? '')
}

function pickList(data, keys = []) {
  if (Array.isArray(data)) return data
  for (const key of keys) {
    if (Array.isArray(data?.[key])) return data[key]
  }
  return []
}

const riskColor = computed(() => {
  if (!productDetail.value) return '#888'
  const pct = productDetail.value.stats.suspicious_pct
  if (pct < 10) return '#276749'
  if (pct < 25) return '#b7791f'
  return '#c53030'
})

const riskLabel = computed(() => {
  if (!productDetail.value) return ''
  const pct = productDetail.value.stats.suspicious_pct
  if (pct < 10) return 'Low Risk'
  if (pct < 25) return 'Medium Risk'
  return 'High Risk'
})

async function loadCategories() {
  try {
    const { data } = await axios.get(`${API}/browser/categories`)
    categories.value = pickList(data, ['categories', 'data', 'items'])
  } catch (e) {
    console.error('Failed to load categories:', e)
  }
}

function onCategoryChange() {
  selectedSubcategory.value = ''
  selectedProduct.value = ''
  productDetail.value = null
  products.value = []
  const cat = categories.value.find(c => normalizeId(c.id) === normalizeId(selectedCategory.value))
  subcategories.value = pickList(cat, ['subcategories', 'children'])
}

async function onSubcategoryChange() {
  selectedProduct.value = ''
  productDetail.value = null
  products.value = []
  if (!selectedSubcategory.value) return
  try {
    const { data } = await axios.get(`${API}/browser/products`, {
      params: {
        subcategory: selectedSubcategory.value,
        subcategory_id: selectedSubcategory.value
      }
    })
    products.value = pickList(data, ['products', 'data', 'items'])
  } catch (e) {
    console.error('Failed to load products:', e)
  }
}

async function onProductChange() {
  if (!selectedProduct.value) {
    productDetail.value = null
    return
  }
  try {
    const { data } = await axios.get(`${API}/browser/product/${selectedProduct.value}`)
    productDetail.value = data
  } catch (e) {
    console.error('Failed to load product detail:', e)
  }
}

onMounted(loadCategories)
</script>

<style scoped>
.card { border: 1px solid #e5e5e5; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
h3 { margin: 0 0 6px 0; font-size: 18px; }
h4 { margin: 0 0 12px 0; font-size: 16px; }
.hint { font-size: 12px; color: #999; margin-bottom: 16px; }

.cascade-selects { display: flex; gap: 12px; flex-wrap: wrap; }
.select-group { flex: 1; min-width: 160px; }
.select-group label { display: block; font-size: 12px; color: #888; margin-bottom: 6px; }
.select-group select { width: 100%; padding: 10px; border: 1px solid #ddd; border-radius: 8px; font-size: 14px; background: white; }

.product-header { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 16px; }
.product-header h4 { margin: 0; font-size: 18px; }
.asin { font-size: 12px; color: #888; }

.summary { display: flex; gap: 12px; margin-bottom: 16px; }
.stat-box { flex: 1; border: 1px solid #eee; border-radius: 10px; padding: 14px; text-align: center; }
.stat-box .num { font-size: 28px; font-weight: 500; }
.stat-box .label { font-size: 12px; color: #888; margin-top: 4px; }
.stat-box.flagged .num { color: #c53030; }
.stat-box.pct .num { color: #b7791f; }

.risk-bar { display: flex; align-items: center; gap: 12px; padding-top: 8px; border-top: 1px solid #eee; }
.risk-label { font-size: 13px; color: #666; width: 60px; }
.risk-track { flex: 1; height: 10px; background: #eee; border-radius: 5px; overflow: hidden; }
.risk-fill { height: 100%; border-radius: 5px; transition: width 0.5s ease; }
.risk-text { font-size: 13px; font-weight: 500; width: 80px; text-align: right; }

.reviews-section h4 { margin-bottom: 12px; }
.review-card { border: 1px solid #eee; border-radius: 10px; padding: 12px; margin-bottom: 10px; background: #fafafa; }
.review-card.fake { border-left: 4px solid #c53030; background: #fff5f5; }
.review-card.genuine { border-left: 4px solid #276749; background: #f0fff4; }

.review-header { display: flex; align-items: center; gap: 10px; margin-bottom: 8px; flex-wrap: wrap; }
.review-num { font-size: 12px; color: #999; font-weight: 500; }
.stars { color: #f6ad55; font-size: 14px; letter-spacing: 1px; }
.badge { padding: 3px 10px; border-radius: 4px; font-size: 12px; font-weight: 500; }
.badge.fake { background: #fde8e8; color: #c53030; }
.badge.genuine { background: #e6ffed; color: #276749; }
.conf { font-size: 12px; color: #888; margin-left: auto; }

.review-text { font-size: 13px; color: #333; line-height: 1.6; margin: 0 0 8px 0; }
.reasons { display: flex; gap: 6px; flex-wrap: wrap; }
.mini-tag { display: inline-block; background: #fffbeb; color: #92400e; padding: 2px 8px; border-radius: 3px; font-size: 11px; }
</style>
