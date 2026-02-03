<script setup>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'
import { debounce } from 'lodash-es'

// 获取环境变量
const isDevelopment = import.meta.env.MODE === 'development';

// 1. 响应式状态
const isMobile = ref(false)
const isMenuOpen = ref(false)
const activeNav = ref('首页')
const isScrolled = ref(false)
const searchQuery = ref('')
const searchResults = ref([])
const isSearchOpen = ref(false)
const isLoading = ref(false)

// 2. 主题状态
const isDarkMode = ref(true)
const theme = computed(() => isDarkMode.value ? 'dark' : 'light')

// 3. 用户状态管理
const user = ref(null)
const isLoggedIn = computed(() => !!user.value)
const showUserMenu = ref(false)

// 4. 性能优化相关
const lastScrollY = ref(0)
const scrollDirection = ref('down')
const isHeaderVisible = ref(true)
const scrollThrottle = ref(null)

// 5. 导航数据
const navItems = [
  { name: '首页', href: '/', icon: '🏠' },
  { name: '关于', href: '/about', icon: '📖' },
  { name: '文章', href: '/articles', icon: '📝' },
  { name: '项目', href: '/projects', icon: '🚀' },
  { name: '联系', href: '/contact', icon: '✉️' }
]

// 6. 初始化主题
const initTheme = () => {
  const savedTheme = localStorage.getItem('theme')
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
  
  if (savedTheme) {
    isDarkMode.value = savedTheme === 'dark'
  } else {
    isDarkMode.value = prefersDark
  }
  applyTheme()
}

// 7. 应用主题
const applyTheme = () => {
  if (isDarkMode.value) {
    document.documentElement.setAttribute('data-theme', 'dark')
  } else {
    document.documentElement.setAttribute('data-theme', 'light')
  }
  localStorage.setItem('theme', isDarkMode.value ? 'dark' : 'light')
}

// 8. 切换主题
const toggleTheme = () => {
  isDarkMode.value = !isDarkMode.value
  applyTheme()
}

// 9. 检查移动端
const checkMobile = () => {
  isMobile.value = window.innerWidth < 768
  if (!isMobile.value) {
    isMenuOpen.value = false
  }
}

// 10. 滚动处理（带防抖和节流）
const handleScroll = debounce(() => {
  const currentScrollY = window.scrollY
  
  // 滚动方向检测
  scrollDirection.value = currentScrollY > lastScrollY.value ? 'down' : 'up'
  lastScrollY.value = currentScrollY
  
  // 滚动状态
  isScrolled.value = currentScrollY > 20
  
  // 自动隐藏/显示导航栏（移动端）
  if (isMobile.value && !isMenuOpen.value) {
    if (scrollDirection.value === 'down' && currentScrollY > 100) {
      isHeaderVisible.value = false
    } else if (scrollDirection.value === 'up') {
      isHeaderVisible.value = true
    }
  }
}, 10, { leading: true, trailing: true })

// 11. 搜索功能
const handleSearch = async () => {
  if (!searchQuery.value.trim()) return
  
  isLoading.value = true
  isSearchOpen.value = true
  
  // 模拟搜索延迟
  await new Promise(resolve => setTimeout(resolve, 300))
  
  // 模拟搜索结果
  searchResults.value = [
    { id: 1, title: 'Vue 3 最佳实践', category: '前端开发' },
    { id: 2, title: '响应式设计指南', category: 'CSS' },
    { id: 3, title: '性能优化技巧', category: '优化' }
  ]
  
  isLoading.value = false
}

// 12. 关闭搜索
const closeSearch = () => {
  isSearchOpen.value = false
  setTimeout(() => {
    searchQuery.value = ''
    searchResults.value = []
  }, 200)
}

// 13. 模拟用户登录/登出
const login = () => {
  user.value = {
    id: 1,
    name: '落月',
    avatar: '/src/assets/009.jpg',
    email: 'luoyue@example.com'
  }
  localStorage.setItem('user', JSON.stringify(user.value))
  showUserMenu.value = false
}

const logout = () => {
  user.value = null
  localStorage.removeItem('user')
  showUserMenu.value = false
}

// 14. 点击外部关闭菜单
const handleClickOutside = (event) => {
  const userMenu = document.querySelector('.user-menu')
  const searchBox = document.querySelector('.search-container')
  
  if (userMenu && !userMenu.contains(event.target)) {
    showUserMenu.value = false
  }
  
  if (searchBox && !searchBox.contains(event.target)) {
    closeSearch()
  }
}

// 15. 键盘快捷键
const handleKeydown = (event) => {
  // Ctrl/Cmd + K 打开搜索
  if ((event.ctrlKey || event.metaKey) && event.key === 'k') {
    event.preventDefault()
    const searchInput = document.querySelector('.search-input')
    searchInput?.focus()
  }
  
  // ESC 关闭菜单
  if (event.key === 'Escape') {
    isMenuOpen.value = false
    showUserMenu.value = false
    isSearchOpen.value = false
  }
}

// 16. 生命周期
onMounted(() => {
  // 初始化
  initTheme()
  checkMobile()
  
  // 恢复用户登录状态
  const savedUser = localStorage.getItem('user')
  if (savedUser) {
    try {
      user.value = JSON.parse(savedUser)
    } catch (e) {
      console.error('Failed to parse user data:', e)
    }
  }
  
  // 事件监听
  window.addEventListener('resize', checkMobile)
  window.addEventListener('scroll', handleScroll)
  document.addEventListener('click', handleClickOutside)
  document.addEventListener('keydown', handleKeydown)
  
  // 性能监控
  if ('PerformanceObserver' in window) {
    const observer = new PerformanceObserver((list) => {
      for (const entry of list.getEntries()) {
        if (entry.name.includes('header')) {
          console.log(`导航栏渲染时间: ${entry.duration.toFixed(2)}ms`)
        }
      }
    })
    observer.observe({ entryTypes: ['paint'] })
  }
})

onUnmounted(() => {
  // 清理事件监听
  window.removeEventListener('resize', checkMobile)
  window.removeEventListener('scroll', handleScroll)
  document.removeEventListener('click', handleClickOutside)
  document.removeEventListener('keydown', handleKeydown)
  
  if (scrollThrottle.value) {
    clearTimeout(scrollThrottle.value)
  }
})

// 17. 监听搜索框变化
watch(searchQuery, debounce((newVal) => {
  if (newVal.trim().length > 2) {
    handleSearch()
  } else {
    searchResults.value = []
  }
}, 300))

// 18. 计算属性
const headerClasses = computed(() => ({
  'header': true,
  'scrolled': isScrolled.value,
  'mobile-menu-open': isMenuOpen.value,
  'header-hidden': !isHeaderVisible.value,
  [`theme-${theme.value}`]: true
}))
</script>

<template>
  <header :class="headerClasses">
    <!-- Logo区域 -->
    <div class="logo-wrapper">
      <router-link to="/" class="logo-link">
        <h1 class="logo">🌙 落月</h1>
        <span class="logo-subtitle">个人博客</span>
      </router-link>
    </div>

    <!-- 搜索框（桌面端） -->
    <div v-if="!isMobile" class="search-container">
      <div class="search-box">
        <input
          v-model="searchQuery"
          type="text"
          class="search-input"
          placeholder="搜索文章..."
          @focus="isSearchOpen = true"
        />
        <button class="search-button" @click="handleSearch" aria-label="搜索">
          🔍
        </button>
      </div>
      
      <!-- 搜索结果下拉框 -->
      <div v-if="isSearchOpen && searchResults.length > 0" class="search-results">
        <div v-for="result in searchResults" :key="result.id" class="search-result-item">
          <div class="result-title">{{ result.title }}</div>
          <div class="result-category">{{ result.category }}</div>
        </div>
        <div v-if="isLoading" class="loading-spinner">搜索中...</div>
      </div>
    </div>

    <!-- 导航菜单 -->
     <nav class="nav" aria-label="主导航">
      <router-link
        v-for="item in navItems"
        :key="item.name"
        :to="item.href"
        :class="{ 'nav-link': true, 'active': activeNav === item.name }"
        @click="activeNav = item.name; isMenuOpen = false"
      >
        <span class="nav-icon">{{ item.icon }}</span>
        <span class="nav-text">{{ item.name }}</span>
      </router-link>
    </nav>

    <!-- 右侧功能区 -->
    <div class="header-actions">
      <!-- 移动端搜索按钮 -->
      <button
        v-if="isMobile"
        class="icon-button search-toggle"
        @click="isSearchOpen = !isSearchOpen"
        aria-label="搜索"
      >
        🔍
      </button>

      <!-- 主题切换 -->
      <button
        class="icon-button theme-toggle"
        @click="toggleTheme"
        :aria-label="isDarkMode ? '切换到亮色主题' : '切换到暗色主题'"
        :title="isDarkMode ? '切换到亮色主题' : '切换到暗色主题'"
      >
        {{ isDarkMode ? '🌙' : '☀️' }}
      </button>

      <!-- 用户状态 -->
      <div v-if="isLoggedIn" class="user-menu-container">
        <button
          class="user-avatar"
          @click="showUserMenu = !showUserMenu"
          aria-label="用户菜单"
        >
          <img :src="user.avatar" :alt="user.name" />
        </button>
        
        <!-- 用户下拉菜单 -->
        <transition name="dropdown">
          <div v-if="showUserMenu" class="dropdown-menu">
            <div class="dropdown-header">
              <img :src="user.avatar" :alt="user.name" />
              <div>
                <div class="user-name">{{ user.name }}</div>
                <div class="user-email">{{ user.email }}</div>
              </div>
            </div>
            <div class="dropdown-divider"></div>
            <router-link to="/dashboard" class="dropdown-item">
              <span>📊</span> 仪表盘
            </router-link>
            <router-link to="/profile" class="dropdown-item">
              <span>👤</span> 个人中心
            </router-link>
            <router-link to="/settings" class="dropdown-item">
              <span>⚙️</span> 设置
            </router-link>
            <div class="dropdown-divider"></div>
            <button class="dropdown-item logout" @click="logout">
              <span>🚪</span> 退出登录
            </button>
          </div>
        </transition>
      </div>

      <!-- 登录/注册按钮 -->
      <div v-else class="auth-buttons">
        <router-link to="/login" class="auth-button login" @click.prevent="login">
          登录
        </router-link>
        <router-link to="/register" class="auth-button signup">
          注册
        </router-link>
      </div>

      <!-- 移动端菜单按钮 -->
      <button
        v-if="isMobile"
        class="menu-toggle"
        @click="isMenuOpen = !isMenuOpen"
        :aria-label="isMenuOpen ? '关闭菜单' : '打开菜单'"
        :aria-expanded="isMenuOpen"
      >
        <span class="hamburger" :class="{ 'open': isMenuOpen }"></span>
      </button>
    </div>

    <!-- 移动端搜索框 -->
    <transition name="slide-down">
      <div v-if="isMobile && isSearchOpen" class="mobile-search">
        <div class="search-box">
          <input
            v-model="searchQuery"
            type="text"
            class="search-input"
            placeholder="搜索文章..."
            ref="mobileSearchInput"
          />
          <button class="search-button" @click="handleSearch">搜索</button>
          <button class="close-button" @click="closeSearch">×</button>
        </div>
      </div>
    </transition>
  </header>

  <!-- 性能监控提示（仅开发环境） -->
  <div v-if="isDevelopment" class="perf-monitor">
    <div>滚动性能: {{ scrollDirection === 'up' ? '↑' : '↓' }}</div>
    <div>主题: {{ theme }}</div>
    <div>设备: {{ isMobile ? '📱' : '💻' }}</div>
  </div>
</template>

<style scoped>
/* 基础样式重置 */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* 主头部样式 */
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: var(--bg-primary);
  backdrop-filter: blur(20px) saturate(180%);
  background: rgba(var(--bg-primary-rgb), 0.85);
  height: 80px;
  padding: 0 5%;
  z-index: 1000;
  transition: var(--transition);
  box-shadow: var(--shadow);
  border-bottom: 1px solid var(--border-color);
}

.header.scrolled {
  height: 70px;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
}

.header.header-hidden {
  transform: translateY(-100%);
}

/* Logo区域 */
.logo-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-link {
  display: flex;
  align-items: baseline;
  text-decoration: none;
  color: inherit;
  gap: 8px;
}

.logo {
  font-size: 32px;
  font-weight: 700;
  background: linear-gradient(135deg, var(--primary-color), #9c27b0);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  transition: transform 0.3s ease;
  margin: 0;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.logo:hover {
  transform: scale(1.05);
}

.logo-subtitle {
  font-size: 14px;
  color: var(--text-secondary);
  opacity: 0.8;
  font-weight: 500;
}

/* 导航菜单 */
.nav {
  display: flex;
  gap: 8px;
  background: var(--bg-secondary);
  padding: 6px;
  border-radius: 16px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  border: 1px solid var(--border-color);
  position: relative;
}

.nav::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 16px;
  padding: 1px;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  opacity: 0.5;
}

.nav-link, .nav-link router-link {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--text-secondary);
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  padding: 10px 18px;
  border-radius: 12px;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  white-space: nowrap;
  z-index: 1;
}

.nav-link:hover, .nav-link router-link:hover {
  color: var(--primary-color);
  background: rgba(var(--primary-color-rgb), 0.08);
  transform: translateY(-1px);
}

.nav-link.active, .nav-link.active router-link {
  color: white;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  font-weight: 600;
  box-shadow: 0 2px 8px rgba(var(--primary-color-rgb), 0.3);
}

.nav-link.active::after, .nav-link.active router-link::after {
  display: none;
}

.nav-icon {
  font-size: 16px;
}

.nav-text {
  display: inline-block;
}

/* 搜索框 */
.search-container {
  position: relative;
  width: 300px;
}

.search-box {
  display: flex;
  align-items: center;
  background: var(--bg-secondary);
  border-radius: var(--radius);
  border: 1px solid var(--border-color);
  overflow: hidden;
  transition: var(--transition);
}

.search-box:focus-within {
  border-color: var(--primary-color);
  box-shadow: 0 0 0 2px rgba(var(--primary-color-rgb), 0.1);
}

.search-input {
  flex: 1;
  border: none;
  background: transparent;
  padding: 10px 16px;
  color: var(--text-primary);
  font-size: 14px;
  outline: none;
  min-width: 0;
}

.search-input::placeholder {
  color: var(--text-secondary);
}

.search-button {
  background: transparent;
  border: none;
  padding: 10px 16px;
  color: var(--text-secondary);
  cursor: pointer;
  transition: var(--transition);
  display: flex;
  align-items: center;
  justify-content: center;
}

.search-button:hover {
  color: var(--primary-color);
}

/* 搜索结果 */
.search-results {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: var(--bg-primary);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  border: 1px solid var(--border-color);
  margin-top: 8px;
  max-height: 400px;
  overflow-y: auto;
  z-index: 1001;
}

.search-result-item {
  padding: 12px 16px;
  border-bottom: 1px solid var(--border-color);
  cursor: pointer;
  transition: var(--transition);
}

.search-result-item:hover {
  background: var(--bg-secondary);
}

.search-result-item:last-child {
  border-bottom: none;
}

.result-title {
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: 4px;
}

.result-category {
  font-size: 12px;
  color: var(--text-secondary);
}

.loading-spinner {
  padding: 20px;
  text-align: center;
  color: var(--text-secondary);
}

/* 头部操作区域 */
.header-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.icon-button {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: none;
  background: transparent;
  color: var(--text-primary);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  transition: var(--transition);
  position: relative;
}

.icon-button:hover {
  background: var(--bg-secondary);
  transform: scale(1.1);
}

.icon-button:active {
  transform: scale(0.95);
}

/* 主题切换按钮 */
.theme-toggle {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  font-size: 20px;
  transition: all 0.3s ease;
}

.theme-toggle:hover {
  background: var(--primary-color);
  color: white;
  border-color: var(--primary-color);
  transform: rotate(15deg);
}

/* 用户菜单 */
.user-menu-container {
  position: relative;
}

.user-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 2px solid var(--primary-color);
  padding: 2px;
  background: var(--bg-primary);
  cursor: pointer;
  transition: var(--transition);
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.user-avatar img {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
}

.user-avatar:hover {
  transform: scale(1.1);
  border-color: var(--primary-dark);
}

/* 下拉菜单 */
.dropdown-menu {
  position: absolute;
  top: calc(100% + 10px);
  right: 0;
  background: var(--bg-primary);
  border-radius: var(--radius);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
  min-width: 240px;
  z-index: 1002;
  border: 1px solid var(--border-color);
  animation: slideDown 0.2s ease;
}

.dropdown-header {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px;
  border-bottom: 1px solid var(--border-color);
}

.dropdown-header img {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  object-fit: cover;
}

.user-name {
  font-weight: 600;
  color: var(--text-primary);
  font-size: 14px;
}

.user-email {
  font-size: 12px;
  color: var(--text-secondary);
  margin-top: 2px;
}

.dropdown-divider {
  height: 1px;
  background: var(--border-color);
  margin: 8px 0;
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  color: var(--text-primary);
  text-decoration: none;
  font-size: 14px;
  transition: var(--transition);
  cursor: pointer;
  border: none;
  background: transparent;
  width: 100%;
  text-align: left;
}

.dropdown-item:hover {
  background: var(--bg-secondary);
  color: var(--primary-color);
}

.dropdown-item span {
  width: 20px;
  text-align: center;
}

.dropdown-item.logout {
  color: #f44336;
}

.dropdown-item.logout:hover {
  background: rgba(244, 67, 54, 0.1);
}

/* 认证按钮 */
.auth-buttons {
  display: flex;
  gap: 8px;
}

.auth-button {
  padding: 8px 20px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  transition: var(--transition);
  cursor: pointer;
  border: 2px solid transparent;
}

.auth-button.login {
  color: var(--text-primary);
  background: transparent;
  border-color: var(--border-color);
}

.auth-button.login:hover {
  background: var(--bg-secondary);
  border-color: var(--text-secondary);
}

.auth-button.signup {
  color: white;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  border: none;
}

.auth-button.signup:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(var(--primary-color-rgb), 0.3);
}

/* 移动端菜单按钮 */
.menu-toggle {
  display: none;
  width: 40px;
  height: 40px;
  border-radius: var(--radius);
  border: 1px solid var(--border-color);
  background: var(--bg-primary);
  color: var(--text-primary);
  cursor: pointer;
  align-items: center;
  justify-content: center;
  transition: var(--transition);
  position: relative;
}

.menu-toggle:hover {
  border-color: var(--primary-color);
  background: var(--bg-secondary);
}

.hamburger {
  display: block;
  width: 20px;
  height: 2px;
  background: var(--text-primary);
  position: relative;
  transition: var(--transition);
}

.hamburger::before,
.hamburger::after {
  content: '';
  position: absolute;
  width: 20px;
  height: 2px;
  background: var(--text-primary);
  transition: var(--transition);
}

.hamburger::before {
  top: -6px;
}

.hamburger::after {
  bottom: -6px;
}

.hamburger.open {
  background: transparent;
}

.hamburger.open::before {
  transform: rotate(45deg);
  top: 0;
}

.hamburger.open::after {
  transform: rotate(-45deg);
  bottom: 0;
}

/* 移动端搜索 */
.mobile-search {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: var(--bg-primary);
  padding: 16px;
  border-bottom: 1px solid var(--border-color);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.mobile-search .search-box {
  display: flex;
  gap: 8px;
}

.mobile-search .search-input {
  flex: 1;
  padding: 12px 16px;
  background: var(--bg-secondary);
  border-radius: var(--radius);
  border: 1px solid var(--border-color);
}

.mobile-search .search-button {
  padding: 12px 24px;
  background: var(--primary-color);
  color: white;
  border: none;
  border-radius: var(--radius);
  cursor: pointer;
  transition: var(--transition);
}

.mobile-search .search-button:hover {
  background: var(--primary-dark);
}

.mobile-search .close-button {
  padding: 12px;
  background: transparent;
  color: var(--text-secondary);
  border: none;
  font-size: 24px;
  cursor: pointer;
  border-radius: var(--radius);
  transition: var(--transition);
}

.mobile-search .close-button:hover {
  color: var(--text-primary);
  background: var(--bg-secondary);
}

/* 动画 */
@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.3s ease;
  max-height: 200px;
  overflow: hidden;
}

.slide-down-enter-from,
.slide-down-leave-to {
  max-height: 0;
  opacity: 0;
  transform: translateY(-20px);
}

.dropdown-enter-active,
.dropdown-leave-active {
  transition: all 0.2s ease;
}

.dropdown-enter-from,
.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* 性能监控（仅开发环境） */
.perf-monitor {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: rgba(0, 0, 0, 0.8);
  color: white;
  padding: 10px;
  border-radius: 6px;
  font-size: 12px;
  font-family: monospace;
  z-index: 9999;
  opacity: 0.7;
  transition: opacity 0.3s;
}

.perf-monitor:hover {
  opacity: 1;
}

/* 响应式设计 */
@media (max-width: 1024px) {
  .nav .nav-text {
    display: none;
  }
  
  .nav .nav-icon {
    font-size: 18px;
  }
  
  .nav {
    gap: 2px;
  }
  
  .nav-link {
    padding: 8px 12px;
  }
}

@media (max-width: 768px) {
  .header {
    padding: 0 16px;
    height: 60px;
  }
  
  .header.scrolled {
    height: 60px;
  }
  
  .logo {
    font-size: 20px;
  }
  
  .logo-subtitle {
    display: none;
  }
  
  .search-container {
    display: none;
  }
  
  .nav {
    position: fixed;
    top: 60px;
    left: 0;
    right: 0;
    background: var(--bg-primary);
    flex-direction: column;
    padding: 20px;
    gap: 8px;
    border-bottom: 1px solid var(--border-color);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    transform: translateY(-100%);
    opacity: 0;
    visibility: hidden;
    transition: var(--transition);
  }
  
  .header.mobile-menu-open .nav {
    transform: translateY(0);
    opacity: 1;
    visibility: visible;
  }
  
  .nav-link {
    padding: 12px 20px;
    border-radius: var(--radius);
    background: var(--bg-secondary);
  }
  
  .nav .nav-text {
    display: inline-block;
  }
  
  .header-actions {
    gap: 8px;
  }
  
  .menu-toggle {
    display: flex;
  }
  
  .icon-button {
    width: 36px;
    height: 36px;
  }
  
  .auth-button {
    padding: 6px 12px;
    font-size: 13px;
  }
  
  .user-avatar {
    width: 36px;
    height: 36px;
  }
  
  .dropdown-menu {
    position: fixed;
    top: 60px;
    left: 16px;
    right: 16px;
    width: auto;
  }
}

@media (max-width: 480px) {
  .header {
    padding: 0 12px;
  }
  
  .logo {
    font-size: 18px;
  }
  
  .auth-buttons {
    display: none;
  }
  
  .header-actions {
    gap: 4px;
  }
}

/* 打印样式 */
@media print {
  .header {
    position: static;
    background: white !important;
    box-shadow: none;
  }
  
  .user-actions,
  .theme-toggle,
  .menu-toggle {
    display: none;
  }
}
</style>