<script setup>
import { Search, Bell, ChevronDown } from 'lucide-vue-next';
</script>

<template>
  <header class="topbar">
    <div class="search-container glass-panel">
      <Search class="search-icon" :size="18" />
      <input type="text" placeholder="Search analytics..." />
    </div>

    <div class="actions">
      <button class="icon-btn glass-panel">
        <Bell :size="20" />
        <span class="badge"></span>
      </button>
      
      <div class="profile glass-panel">
        <img src="https://ui-avatars.com/api/?name=Arya+Stark&background=random" alt="Profile" class="avatar" />
        <div class="profile-info">
          <span class="name">Arya Stark</span>
          <span class="role">Admin</span>
        </div>
        <ChevronDown :size="16" class="chevron" />
      </div>
    </div>
  </header>
</template>

<style scoped>
.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 0;
  margin-bottom: 24px;
}

.search-container {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 16px;
  width: 300px;
  border-radius: var(--radius-full);
}

.search-icon {
  color: var(--text-muted);
}

input {
  background: transparent;
  border: none;
  outline: none;
  color: var(--text-main);
  width: 100%;
  font-family: inherit;
  font-size: 0.95rem;
}

input::placeholder {
  color: #52525b;
}

.actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.icon-btn {
  width: 44px;
  height: 44px;
  border-radius: var(--radius-full);
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--border-color);
  color: var(--text-main);
  cursor: pointer;
  position: relative;
  transition: var(--transition-fast);
}

.icon-btn:hover {
  background: var(--bg-card-hover);
  transform: translateY(-2px);
}

.badge {
  position: absolute;
  top: 10px;
  right: 12px;
  width: 8px;
  height: 8px;
  background: #ef4444;
  border-radius: 50%;
  border: 2px solid var(--bg-dark);
}

.profile {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 6px 16px 6px 6px;
  border-radius: var(--radius-full);
  cursor: pointer;
  transition: var(--transition-fast);
}

.profile:hover {
  background: var(--bg-card-hover);
}

.avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
}

.profile-info {
  display: flex;
  flex-direction: column;
}

.name {
  font-size: 0.875rem;
  font-weight: 600;
  line-height: 1.2;
}

.role {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.chevron {
  color: var(--text-muted);
}
</style>
