<template>
  <div class="How to use?">
    <h3>How to Spot Fake Reviews</h3>
    <div class="tip-card" v-for="(tip, i) in tips" :key="i">
      <div class="num">{{ i + 1 }}</div>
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
.tips { padding: 8px 0; }
h3 { font-size: 18px; margin-bottom: 16px; }
.tip-card { display: flex; gap: 14px; padding: 14px; border: 1px solid #eee; border-radius: 10px; margin-bottom: 10px; background: #fafafa; }
.num { width: 28px; height: 28px; background: #000; color: #fff; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 13px; font-weight: 600; flex-shrink: 0; }
.title { font-weight: 600; font-size: 14px; margin-bottom: 4px; }
.desc { font-size: 13px; color: #555; line-height: 1.5; }
</style>