<template>
  <div class="product-check">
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

      <div class="review-list">
        <div v-for="(r, i) in productDetail.reviews.slice(0, 5)" :key="i" class="mini-review" :class="r.prediction.label">
          <span :class="['dot', r.prediction.label]"></span>
          <span class="r-text">{{ r.text.slice(0, 120) }}{{ r.text.length > 120 ? '...' : '' }}</span>
        </div>
      </div>
      <p v-if="productDetail.reviews.length > 5" class="more">+ {{ productDetail.reviews.length - 5 }} more reviews</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const categories = ref([])
const selectedCategory = ref('')
const selectedSubcategory = ref('')
const subcategories = ref([])
const products = ref([])
const productDetail = ref(null)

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
}

onMounted(loadCategories)
</script>

<style scoped>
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
.hint { font-size: 12px; color: #888; margin-bottom: 12px; }

.review-list { display: flex; flex-direction: column; gap: 8px; }
.mini-review { display: flex; align-items: flex-start; gap: 8px; padding: 8px; border-radius: 6px; background: #fafafa; font-size: 13px; line-height: 1.5; }
.dot { width: 8px; height: 8px; border-radius: 50%; margin-top: 5px; flex-shrink: 0; }
.dot.fake { background: #c53030; }
.dot.genuine { background: #276749; }
.r-text { color: #444; }
.more { font-size: 12px; color: #888; text-align: center; margin-top: 8px; }
</style>