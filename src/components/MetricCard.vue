<script setup>
import { TrendingUp, TrendingDown } from 'lucide-vue-next';

defineProps({
  title: String,
  value: String,
  change: String,
  isPositive: Boolean,
  icon: Object,
  color: String
});
</script>

<template>
  <div class="metric-card glass-panel">
    <div class="card-header">
      <div class="icon-wrapper" :style="{ background: color }">
        <component :is="icon" :size="20" color="white" />
      </div>
      <div class="trend" :class="{ 'positive': isPositive, 'negative': !isPositive }">
        <component :is="isPositive ? TrendingUp : TrendingDown" :size="16" />
        <span>{{ change }}</span>
      </div>
    </div>
    
    <div class="card-content">
      <h3 class="title">{{ title }}</h3>
      <div class="value">{{ value }}</div>
    </div>
  </div>
</template>

<style scoped>
.metric-card {
  padding: 24px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  transition: var(--transition-smooth);
}

.metric-card:hover {
  transform: translateY(-5px);
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.2);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.icon-wrapper {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.trend {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 0.875rem;
  font-weight: 500;
  padding: 4px 8px;
  border-radius: var(--radius-full);
  background: rgba(255, 255, 255, 0.05);
}

.trend.positive {
  color: #4ade80;
  background: rgba(74, 222, 128, 0.1);
}

.trend.negative {
  color: #f87171;
  background: rgba(248, 113, 113, 0.1);
}

.title {
  color: var(--text-muted);
  font-size: 0.875rem;
  font-weight: 500;
  margin-bottom: 4px;
}

.value {
  font-size: 2rem;
  font-weight: 700;
  color: var(--text-main);
}
</style>
