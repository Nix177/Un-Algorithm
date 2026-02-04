<template>
  <div class="un-algorithm-dashboard">
    <h1>Le Curseur de Conscience</h1>
    
    <div class="sliders-container">
      <div class="control-group">
        <label>Discovery (MMR Lambda)</label>
        <input type="range" v-model.number="lambda" min="0" max="1" step="0.1" />
        <span>{{ lambda }} (0=Diversité / 1=Pertinence)</span>
      </div>

      <div class="control-group" v-for="(weight, category) in categoryWeights" :key="category">
        <label>{{ category }}</label>
        <input type="range" v-model.number="categoryWeights[category]" min="-1" max="1" step="0.1" />
        <span>{{ weight }}</span>
      </div>
    </div>

    <div class="feed-preview">
      <div v-for="item in reorderedFeed" :key="item.id" class="feed-card">
        <h3>{{ item.title }}</h3>
        <p>Score: {{ item.score.toFixed(2) }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      lambda: 0.7, // MMR Parameter
      categoryWeights: {
        Science: 0.5,
        Politics: -0.3,
        Emotional: 0.2
      },
      feedItems: [
        { id: 1, title: "Deep Learning Advances", vectors: { Science: 0.9, Politics: 0.1, Emotional: 0.1 } },
        { id: 2, title: "Election Updates", vectors: { Science: 0.0, Politics: 0.9, Emotional: 0.8 } },
        { id: 3, title: "Nature Photography", vectors: { Science: 0.3, Politics: 0.0, Emotional: 0.9 } }
      ]
    };
  },
  computed: {
    reorderedFeed() {
      // Simplified MMR-like calculation for demo
      return this.feedItems.map(item => {
        let score = 0;
        for (const [cat, weight] of Object.entries(this.categoryWeights)) {
          score += (item.vectors[cat] || 0) * weight;
        }
        // Apply lambda factor (simplified)
        const adjustedScore = (this.lambda * score) + ((1 - this.lambda) * Math.random()); 
        return { ...item, score: adjustedScore };
      }).sort((a, b) => b.score - a.score);
    }
  }
};
</script>

<style scoped>
.un-algorithm-dashboard {
  font-family: 'Inter', sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}
.sliders-container {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 30px;
  background: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
}
.control-group {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.feed-card {
  border: 1px solid #ddd;
  padding: 15px;
  margin-bottom: 10px;
  border-radius: 4px;
}
</style>
