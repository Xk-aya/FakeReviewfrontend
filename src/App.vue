<template>
  <!-- ================= LANDING PAGE ================= -->
  <div v-if="!entered" class="landing">
    <div class="hero">
      <p class="kicker">FAKE REVIEW DETECTION SYSTEM</p>
      <h1 class="brand">FakeGuard</h1>
      <p class="tagline">Fake Review Checker</p>
      <p class="summary">
        FakeGuard helps online shoppers spot deceptive reviews. Paste any review or
        product link and our multi-signal ensemble — trained on 40,000+ labelled
        Amazon reviews and cross-validated on the Yelp spam dataset — flags
        suspicious content and explains exactly why.
      </p>
      <button class="enter-btn" @click="enter">
        ENTER <span class="arrow">→</span>
      </button>
    </div>
    <p class="foot">Multi-Signal Ensemble · TF-IDF + Linguistic + Character Features</p>
  </div>

  <!-- ================= MAIN APP ================= -->
  <div v-else class="app">
    <header class="topbar">
      <div class="brand-block" @click="entered = false" title="Back to home">
        <span class="brand-name">FakeGuard</span>
        <span class="brand-sub">Fake Review Checker</span>
      </div>
      <nav>
        <button :class="{ active: tab === 'howto' }" @click="tab = 'howto'">How to Use</button>
        <button :class="{ active: tab === 'url' }" @click="tab = 'url'">Product Link</button>
        <button :class="{ active: tab === 'check' }" @click="tab = 'check'">Check Review</button>
        <button :class="{ active: tab === 'product' }" @click="tab = 'product'">Browse Product</button>
      </nav>
    </header>
    <main>
      <TipsView v-if="tab === 'howto'" />
      <URLView v-if="tab === 'url'" />
      <CheckReview v-if="tab === 'check'" />
      <ProductCheck v-if="tab === 'product'" />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CheckReview from './components/CheckReview.vue'
import URLView from './components/URLAnalysis.vue'
import ProductCheck from './components/ProductCheck.vue'
import TipsView from './components/Tips.vue'

const entered = ref(false)
const tab = ref('howto')

function enter() {
  entered.value = true
  tab.value = 'howto'
}
</script>

<style scoped>
/* ================= Landing ================= */
.landing {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background:
    radial-gradient(ellipse 70% 55% at 72% 18%, rgba(29, 153, 130, 0.35), transparent 60%),
    radial-gradient(ellipse 60% 50% at 18% 82%, rgba(29, 52, 153, 0.55), transparent 65%),
    var(--grad-deep);
  color: #fff;
  text-align: center;
  padding: 48px 24px 32px;
  position: relative;
}

.hero {
  max-width: 720px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 22px;
}

.kicker {
  font-size: 13px;
  letter-spacing: 0.42em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.72);
  margin: 0;
}

.brand {
  font-family: var(--serif);
  font-size: clamp(64px, 13vw, 128px);
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 1;
  color: #fff;
}

.tagline {
  font-size: clamp(18px, 3vw, 24px);
  font-weight: 300;
  letter-spacing: 0.14em;
  color: rgba(255, 255, 255, 0.92);
}

.summary {
  font-size: 15px;
  line-height: 1.85;
  color: rgba(255, 255, 255, 0.72);
  max-width: 560px;
}

.enter-btn {
  margin-top: 14px;
  background: transparent;
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.65);
  padding: 15px 44px;
  font-size: 13px;
  letter-spacing: 0.28em;
  cursor: pointer;
  transition: background 0.25s, color 0.25s;
}

.enter-btn .arrow { letter-spacing: 0; }

.enter-btn:hover {
  background: #fff;
  color: #123a6b;
}

.foot {
  position: absolute;
  bottom: 22px;
  font-size: 11px;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.38);
}

/* ================= Main app ================= */
.app {
  max-width: 880px;
  margin: 0 auto;
  padding: 20px 20px 48px;
}

.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  flex-wrap: wrap;
  padding: 14px 4px 18px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 24px;
}

.brand-block {
  display: flex;
  flex-direction: column;
  cursor: pointer;
  line-height: 1.15;
}

.brand-name {
  font-family: var(--serif);
  font-size: 26px;
  background: var(--grad);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.brand-sub {
  font-size: 11px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--text-soft);
}

nav {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

nav button {
  padding: 9px 18px;
  border: 1px solid var(--border);
  background: var(--card);
  color: var(--text);
  cursor: pointer;
  border-radius: 22px;
  font-size: 13.5px;
  transition: all 0.2s;
}

nav button:hover {
  border-color: var(--color-2);
  color: var(--color-2);
}

nav button.active {
  background: var(--grad);
  border-color: transparent;
  color: #fff;
}

main { min-height: 40vh; }
</style>
