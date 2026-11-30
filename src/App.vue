<template>
  <div class="app">
    <header>
      <h1>FakeGuard</h1>
      <p class="subtitle">Fake Review Detector for Consumers</p>
      <nav>
        <button :class="{active: tab==='check'}" @click="tab='check'">Check Review</button>
        <button :class="{active: tab==='url'}" @click="tab='url'">Product Link</button>
        <button :class="{active: tab==='product'}" @click="tab='product'">Browse Products</button>
        <button :class="{active: tab==='tips'}" @click="tab='tips'">Tips</button>
      </nav>
    </header>
    <main>
      <CheckReview v-if="tab==='check'" />
      <URLView v-if="tab==='url'" />
      <ProductCheck v-if="tab==='product'" />
      <TipsView v-if="tab==='tips'" />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CheckReview from './components/CheckReview.vue'
import URLView from './components/URLAnalysis.vue'
import ProductCheck from './components/ProductCheck.vue'
import TipsView from './components/Tips.vue'
const tab = ref('check')
</script>

<style scoped>
.app { max-width: 800px; margin: 0 auto; padding: 20px; font-family: -apple-system, BlinkMacSystemFont, sans-serif; }
header { margin-bottom: 24px; border-bottom: 1px solid #eee; padding-bottom: 16px; text-align: center; }
h1 { font-size: 26px; margin-bottom: 4px; }
.subtitle { font-size: 13px; color: #888; margin-bottom: 16px; }
nav { display: flex; gap: 8px; justify-content: center; flex-wrap: wrap; }
nav button { padding: 8px 16px; border: 1px solid #ddd; background: white; cursor: pointer; border-radius: 20px; font-size: 14px; }
nav button.active { background: #000; color: #fff; border-color: #000; }
</style>