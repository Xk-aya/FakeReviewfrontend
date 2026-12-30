<template>
  <div class="app">
    <header class="topbar">
      <div class="brand-block" @click="tab = 'home'" title="Home">
        <span class="brand-name">FakeGuard</span>
        <span class="brand-sub">Fake Review Checker</span>
      </div>
      <nav>
        <button :class="{ active: tab === 'home' }" @click="tab = 'home'">Home</button>
        <button :class="{ active: tab === 'url' }" @click="tab = 'url'">Product Link</button>
        <button :class="{ active: tab === 'check' }" @click="tab = 'check'">Check Review</button>
        <button :class="{ active: tab === 'product' }" @click="tab = 'product'">Browse Product</button>
      </nav>
    </header>
    <main>
      <TipsView v-if="tab === 'home'" />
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

const tab = ref('home')
</script>

<style scoped>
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
