<template>
  <div class="app">
    <header>
      <h1>Fake Review Detection System</h1>
      <p class="subtitle">Multi-Signal Ensemble · TF-IDF + Linguistic + Character + Meta-Classifier</p>
      <nav>
        <button :class="{active: tab==='predict'}" @click="tab='predict'">Single Prediction</button>
        <button :class="{active: tab==='batch'}" @click="tab='batch'">Batch Analysis</button>
        <button :class="{active: tab==='url'}" @click="tab='url'">URL Analysis</button>
        <button :class="{active: tab==='evaluate'}" @click="tab='evaluate'">Evaluation</button>
      </nav>
    </header>
    <main>
      <PredictView v-if="tab==='predict'" />
      <BatchView v-if="tab==='batch'" />
      <URLView v-if="tab==='url'" />
      <EvalView v-if="tab==='evaluate'" />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import PredictView from './components/Predict.vue'
import BatchView from './components/Batch.vue'
import URLView from './components/URLAnalysis.vue'
import EvalView from './components/Evaluation.vue'
const tab = ref('predict')
</script>

<style scoped>
.app { max-width: 900px; margin: 0 auto; padding: 20px; font-family: -apple-system, BlinkMacSystemFont, sans-serif; }
header { margin-bottom: 24px; border-bottom: 1px solid #eee; padding-bottom: 16px; }
h1 { font-size: 24px; margin-bottom: 4px; }
.subtitle { font-size: 13px; color: #888; margin-bottom: 16px; }
nav { display: flex; gap: 8px; flex-wrap: wrap; }
nav button { padding: 8px 16px; border: 1px solid #ddd; background: white; cursor: pointer; border-radius: 6px; font-size: 14px; }
nav button.active { background: #000; color: #fff; border-color: #000; }
</style>

