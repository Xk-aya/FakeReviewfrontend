<template>
  <div class="tips">
    <div class="card intro">
      <h3>How to Use FakeGuard</h3>
      <div class="step" v-for="(s, i) in steps" :key="i">
        <div class="num">{{ i + 1 }}</div>
        <div class="content">
          <div class="title">{{ s.title }}</div>
          <div class="desc">{{ s.desc }}</div>
        </div>
      </div>
    </div>

    <h3 class="section-title">How to Spot Fake Reviews Yourself</h3>
    <div class="tip-card" v-for="(tip, i) in tips" :key="i">
      <div class="icon">✦</div>
      <div class="content">
        <div class="title">{{ tip.title }}</div>
        <div class="desc">{{ tip.desc }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
const steps = [
  { title: "Check a review", desc: "Go to the “Check Review” tab and paste any English review text (the model is trained on English Amazon/Yelp data). FakeGuard predicts fake or genuine, shows a confidence score, and explains which signals triggered the flag." },
  { title: "Check a product", desc: "Go to the “Product Link” tab and paste an Amazon product URL. The system scans the product's reviews and summarises how many look suspicious." },
  { title: "Browse products", desc: "Go to the “Browse Product” tab, pick a category, and inspect every review of any product — each one is labelled fake or genuine with reasons." },
]

const tips = [
  { title: "Too many exclamation marks", desc: "Genuine reviews rarely use '!!!' repeatedly. Fake reviews often overuse them to sound enthusiastic." },
  { title: "Extreme language", desc: "Phrases like 'changed my life', 'best ever', 'must buy' are common in fake reviews." },
  { title: "Very short or very long", desc: "Fake reviews tend to be suspiciously short (just a few words) or unnaturally long and detailed." },
  { title: "Generic descriptions", desc: "Real reviews mention specific details. Fake ones say 'great product, fast delivery' with no specifics." },
  { title: "All 5-star ratings", desc: "If every review is 5 stars, be suspicious. Real products usually have a mix of ratings." },
  { title: "Similar wording across reviews", desc: "Multiple reviews using the same phrases or structure may come from the same spammer." },
]
</script>

<style scoped>
.tips { padding: 4px 0; }

h3 { font-size: 18px; margin-bottom: 14px; }

.card {
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 18px;
  margin-bottom: 20px;
  background: var(--card);
}

.step { display: flex; gap: 14px; padding: 10px 0; }
.step + .step { border-top: 1px solid var(--border); }

.num {
  width: 28px;
  height: 28px;
  background: var(--grad);
  color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 13px;
  font-weight: 600;
  flex-shrink: 0;
}

.section-title { margin-top: 8px; }

.tip-card {
  display: flex;
  gap: 12px;
  padding: 13px 14px;
  border: 1px solid var(--border);
  border-radius: 10px;
  margin-bottom: 10px;
  background: var(--card);
}

.icon { color: var(--color-1); font-size: 14px; margin-top: 2px; }

.title { font-weight: 600; font-size: 14px; margin-bottom: 4px; color: var(--text-h); }
.desc { font-size: 13px; color: var(--text); line-height: 1.55; }
</style>
