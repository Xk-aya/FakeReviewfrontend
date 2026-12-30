<template>
  <div class="tips">
    <div class="hero-banner">
      <p class="kicker">FAKE REVIEW DETECTION SYSTEM</p>
      <p class="tagline">Fake Review Checker</p>
      <p class="summary">
        FakeGuard helps online shoppers spot deceptive reviews. Paste any review or
        product link and our multi-signal ensemble — trained on 40,000+ labelled
        Amazon reviews and cross-validated on the Yelp spam dataset — flags
        suspicious content and explains exactly why.
      </p>
      <p class="foot">Multi-Signal Ensemble · TF-IDF + Linguistic + Character Features</p>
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

.hero-banner {
  background:
    radial-gradient(ellipse 70% 60% at 78% 10%, rgba(29, 153, 130, 0.4), transparent 62%),
    radial-gradient(ellipse 60% 55% at 12% 88%, rgba(29, 52, 153, 0.6), transparent 65%),
    var(--grad-deep);
  border-radius: 14px;
  color: #fff;
  text-align: center;
  padding: 40px 28px 32px;
  margin-bottom: 20px;
}

.kicker {
  font-size: 11px;
  letter-spacing: 0.4em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.7);
  margin: 0 0 12px;
}

.tagline {
  font-family: var(--serif);
  font-size: clamp(26px, 5vw, 40px);
  letter-spacing: 0.04em;
  color: #fff;
  margin: 0 0 14px;
}

.summary {
  font-size: 14px;
  line-height: 1.8;
  color: rgba(255, 255, 255, 0.78);
  max-width: 600px;
  margin: 0 auto 14px;
}

.foot {
  font-size: 10px;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.42);
  margin: 0;
}

h3 { font-size: 18px; margin-bottom: 14px; }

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
