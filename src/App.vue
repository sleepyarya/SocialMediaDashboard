<script setup>
import { 
  Users, 
  Heart, 
  Share2, 
  Bookmark,
  MoreHorizontal
} from 'lucide-vue-next';
import Sidebar from './components/Sidebar.vue';
import TopBar from './components/TopBar.vue';
import MetricCard from './components/MetricCard.vue';
import LineChart from './components/LineChart.vue';

const metrics = [
  {
    title: 'Total Followers',
    value: '54.2k',
    change: '+12.5%',
    isPositive: true,
    icon: Users,
    color: 'linear-gradient(135deg, #6366f1 0%, #a855f7 100%)'
  },
  {
    title: 'Total Likes',
    value: '2.1M',
    change: '+8.2%',
    isPositive: true,
    icon: Heart,
    color: 'linear-gradient(135deg, #ec4899 0%, #f43f5e 100%)'
  },
  {
    title: 'Shares',
    value: '145k',
    change: '-2.4%',
    isPositive: false,
    icon: Share2,
    color: 'linear-gradient(135deg, #3b82f6 0%, #06b6d4 100%)'
  },
  {
    title: 'Saved',
    value: '35.4k',
    change: '+4.3%',
    isPositive: true,
    icon: Bookmark,
    color: 'linear-gradient(135deg, #f59e0b 0%, #d97706 100%)'
  }
];

const activities = [
  { user: 'Sarah Vance', action: 'liked your post', time: '2m ago', avatar: 'https://ui-avatars.com/api/?name=Sarah+Vance&background=random' },
  { user: 'Mike Chen', action: 'started following you', time: '5m ago', avatar: 'https://ui-avatars.com/api/?name=Mike+Chen&background=random' },
  { user: 'Design Daily', action: 'commented on your photo', time: '12m ago', avatar: 'https://ui-avatars.com/api/?name=Design+Daily&background=random' },
  { user: 'Alex Morgan', action: 'liked your post', time: '15m ago', avatar: 'https://ui-avatars.com/api/?name=Alex+Morgan&background=random' }
];
</script>

<template>
  <div class="grid-dashboard">
    <Sidebar />
    
    <main class="main-content">
      <TopBar />
      
      <div class="dashboard-content">
        <h2 class="section-title">Dashboard Overview</h2>
        
        <div class="metrics-grid">
          <MetricCard
            v-for="(metric, index) in metrics"
            :key="index"
            v-bind="metric"
          />
        </div>
        
        <div class="charts-and-activity">
          <div class="chart-section glass-panel">
            <div class="section-header">
              <h3>Audience Growth</h3>
              <button class="icon-btn-sm">
                <MoreHorizontal :size="16" />
              </button>
            </div>
            <LineChart />
          </div>
          
          <div class="activity-section glass-panel">
            <div class="section-header">
              <h3>Recent Activity</h3>
              <a href="#" class="view-all">View All</a>
            </div>
            
            <div class="activity-list">
              <div v-for="(activity, index) in activities" :key="index" class="activity-item">
                <img :src="activity.avatar" :alt="activity.user" class="activity-avatar" />
                <div class="activity-info">
                  <p><strong>{{ activity.user }}</strong> {{ activity.action }}</p>
                  <span class="activity-time">{{ activity.time }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.main-content {
  padding: 0 24px 24px 0;
  overflow-y: auto;
  height: 100vh;
}

.dashboard-content {
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.section-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 24px;
  background: linear-gradient(to right, #fff, #9fabba);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.metrics-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 24px;
  margin-bottom: 24px;
}

.charts-and-activity {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
}

@media (max-width: 1200px) {
  .charts-and-activity {
    grid-template-columns: 1fr;
  }
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.section-header h3 {
  font-size: 1.1rem;
  font-weight: 600;
}

.icon-btn-sm {
  background: transparent;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 4px;
  border-radius: 4px;
  transition: 0.2s;
}

.icon-btn-sm:hover {
  background: rgba(255, 255, 255, 0.1);
  color: white;
}

.view-all {
  color: var(--accent-color);
  font-size: 0.875rem;
  text-decoration: none;
  font-weight: 500;
}

.chart-section, .activity-section {
  padding: 24px;
}

.activity-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.activity-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding-bottom: 12px;
  border-bottom: 1px solid var(--border-color);
}

.activity-item:last-child {
  border-bottom: none;
  padding-bottom: 0;
}

.activity-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
}

.activity-info p {
  font-size: 0.9rem;
  color: var(--text-main);
  margin-bottom: 2px;
}

.activity-info strong {
  font-weight: 600;
}

.activity-time {
  font-size: 0.75rem;
  color: var(--text-muted);
}
</style>
