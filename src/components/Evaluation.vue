<template>
  <div class="evaluation">
    <div v-if="!data" class="card">
      <button class="btn" @click="loadEval">Load evaluation results</button>
    </div>

    <div v-else>
      <div class="card">
        <h3>Classifier Performance Comparison</h3>
        <p class="subtitle">Test set: 8,086 reviews (20% hold-out) · Balanced dataset</p>
        <table class="comp-table">
          <thead>
            <tr><th>Model</th><th>Accuracy</th><th>Precision</th><th>Recall</th><th>F1</th><th>AUC-ROC</th></tr>
          </thead>
          <tbody>
            <tr v-for="r in data.evaluation_results" :key="r.model">
              <td>{{ r.model }}</td>
              <td>{{ (r.accuracy * 100).toFixed(2) }}%</td>
              <td>{{ (r.precision * 100).toFixed(2) }}%</td>
              <td>{{ (r.recall * 100).toFixed(2) }}%</td>
              <td><strong>{{ (r.f1 * 100).toFixed(2) }}%</strong></td>
              <td>{{ r.auc ? (r.auc * 100).toFixed(2) + '%' : 'N/A' }}</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="card">
        <h3>Confusion Matrices</h3>
        <div class="cm-grid">
          <div v-for="r in data.evaluation_results" :key="r.model" class="cm-box">
            <div class="cm-title">{{ r.model }}</div>
            <div class="cm-table">
              <div class="cm-row cm-header">
                <div></div><div>Predicted: Genuine</div><div>Predicted: Fake</div>
              </div>
              <div class="cm-row">
                <div class="cm-label">Actual: Genuine</div>
                <div class="cm-cell tn">{{ r.confusion[0][0] }}</div>
                <div class="cm-cell fp">{{ r.confusion[0][1] }}</div>
              </div>
              <div class="cm-row">
                <div class="cm-label">Actual: Fake</div>
                <div class="cm-cell fn">{{ r.confusion[1][0] }}</div>
                <div class="cm-cell tp">{{ r.confusion[1][1] }}</div>
              </div>
            </div>
            <div class="cm-legend">
              <span class="legend-item"><span class="box tn"></span> TN</span>
              <span class="legend-item"><span class="box fp"></span> FP</span>
              <span class="legend-item"><span class="box fn"></span> FN</span>
              <span class="legend-item"><span class="box tp"></span> TP</span>
            </div>
          </div>
        </div>
      </div>

      <div class="card">
        <h3>Novel Method Summary</h3>
        <div class="method-desc">
          <p><strong>Challenge:</strong> Fake reviews (especially LLM-generated) are increasingly human-like. Single text classifiers miss subtle deception cues.</p>
          <p><strong>Proposed solution:</strong> Multi-Signal Ensemble framework that fuses three parallel feature pipelines through a meta-classifier:</p>
          <ol>
            <li><strong>TF-IDF (1-2 grams)</strong> — captures content semantics and n-gram patterns</li>
            <li><strong>Linguistic features</strong> — 11 hand-crafted deception cues: exclamation ratio, caps ratio, hype word count, template phrase detection, repetition ratio</li>
            <li><strong>Character n-grams (2-4)</strong> — captures stylistic fingerprinting at the character level</li>
          </ol>
          <p>A <strong>meta-classifier (Logistic Regression)</strong> learns optimal weights to fuse SVM and Logistic Regression outputs from the combined feature space. The ensemble provides probability estimates (AUC-ROC = 98.76%) that the baseline LinearSVC cannot produce.</p>
          <p><strong>Future extension:</strong> Transformer sentence embeddings and cross-review similarity signals will be added as additional inputs to the meta-classifier.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'
const API = 'http://127.0.0.1:8000'

const data = ref(null)

async function loadEval() {
  try {
    const { data: d } = await axios.get(`${API}/evaluate`)
    data.value = d
  } catch (e) {
    alert('Error: ' + (e.response?.data?.detail || e.message))
  }
}
</script>

<style scoped>
.card { border: 1px solid #e5e5e5; border-radius: 12px; padding: 16px; margin-bottom: 16px; }
h3 { margin: 0 0 4px 0; font-size: 16px; }
.subtitle { font-size: 12px; color: #888; margin-bottom: 12px; }
.btn { background: #000; color: #fff; border: none; padding: 10px 20px; border-radius: 8px; font-size: 14px; cursor: pointer; }

.comp-table { width: 100%; border-collapse: collapse; font-size: 14px; }
.comp-table th, .comp-table td { padding: 10px 8px; text-align: center; border-bottom: 1px solid #eee; }
.comp-table th { font-weight: 500; color: #555; background: #f9f9f9; }
.comp-table td:first-child { text-align: left; font-weight: 500; }

.cm-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
@media (max-width: 700px) { .cm-grid { grid-template-columns: 1fr; } }
.cm-box { border: 1px solid #eee; border-radius: 8px; padding: 12px; }
.cm-title { font-weight: 500; margin-bottom: 10px; font-size: 13px; }
.cm-table { display: table; width: 100%; }
.cm-row { display: table-row; }
.cm-row > div { display: table-cell; padding: 8px; text-align: center; border: 1px solid #eee; font-size: 13px; }
.cm-header > div { background: #f5f5f5; font-weight: 500; font-size: 12px; }
.cm-label { text-align: left !important; font-weight: 500; background: #f9f9f9; }
.cm-cell { font-weight: 500; }
.tn { background: #e6ffed; }
.fp { background: #fff5f5; }
.fn { background: #fff5f5; }
.tp { background: #e6ffed; }
.cm-legend { display: flex; gap: 12px; margin-top: 8px; font-size: 12px; }
.legend-item { display: flex; align-items: center; gap: 4px; }
.box { width: 12px; height: 12px; border-radius: 2px; display: inline-block; }

.method-desc { font-size: 14px; line-height: 1.7; color: #444; }
.method-desc p { margin: 8px 0; }
.method-desc ol { margin: 8px 0; padding-left: 20px; }
.method-desc li { margin: 4px 0; }
</style>
