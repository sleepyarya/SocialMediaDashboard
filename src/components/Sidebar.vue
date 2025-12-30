<script setup>
import { Home, BarChart2, Mail, Users, Settings, LogOut } from 'lucide-vue-next';

const menuItems = [
  { icon: Home, label: 'Overview', active: true },
  { icon: BarChart2, label: 'Analytics', active: false },
  { icon: Users, label: 'Audience', active: false },
  { icon: Mail, label: 'Messages', active: false },
  { icon: Settings, label: 'Settings', active: false },
];
</script>

<template>
  <aside class="sidebar glass-panel">
    <div class="logo-container">
      <div class="logo-icon">S</div>
      <h1 class="logo-text">SocialDash</h1>
    </div>

    <nav class="nav-menu">
      <a 
        v-for="item in menuItems" 
        :key="item.label" 
        href="#" 
        class="nav-item"
        :class="{ 'active': item.active }"
      >
        <component :is="item.icon" :size="20" />
        <span>{{ item.label }}</span>
      </a>
    </nav>

    <div class="sidebar-footer">
      <a href="#" class="nav-item logout">
        <LogOut :size="20" />
        <span>Logout</span>
      </a>
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  height: calc(100vh - 40px);
  margin: 20px;
  display: flex;
  flex-direction: column;
  padding: 24px;
}

.logo-container {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 40px;
  padding: 0 12px;
}

.logo-icon {
  width: 32px;
  height: 32px;
  background: var(--primary-gradient);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  color: white;
}

.logo-text {
  font-size: 1.25rem;
  font-weight: 700;
  background: linear-gradient(to right, #fff, #ccc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.nav-menu {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  color: var(--text-muted);
  text-decoration: none;
  border-radius: var(--radius-md);
  transition: var(--transition-fast);
  font-size: 0.95rem;
  font-weight: 500;
}

.nav-item:hover {
  background: var(--bg-card-hover);
  color: var(--text-main);
  transform: translateX(4px);
}

.nav-item.active {
  background: rgba(99, 102, 241, 0.15);
  color: #8b5cf6;
}

.logout {
  color: #ef4444;
}
.logout:hover {
  background: rgba(239, 68, 68, 0.1);
  color: #ef4444;
}
</style>
