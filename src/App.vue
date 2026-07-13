<script setup>
// 引入 Vue 的响应式魔法
import { ref } from 'vue'

import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import MainCarousel from './components/MainCarousel.vue'
import AboutSection from './components/AboutSection.vue'
import BrandsSection from './components/BrandsSection.vue'
import NewsSection from './components/NewsSection.vue'
import Footer from './components/Footer.vue'

// 创建一个状态变量，记录用户是否已经点击了“进入”
// 初始状态为 false (还没进入)
const hasEntered = ref(false)

// 当听到 HeroSection 喊出 'enterSite' 时，执行这个函数
const startExperience = () => {
  hasEntered.value = true // 状态反转：已进入！
}
</script>

<template>
  <!-- 【主舞台区域】 -->
  <!-- 极简重构：外层加一个大盒子，为以后的全屏布局做准备 -->
  <!-- min-h-screen: 让整个网站的最小高度等于浏览器屏幕的高度 (100vh) -->
  <!-- flex flex-col: 开启垂直方向的弹性布局，方便上下排列积木 -->
  <div class="min-h-screen flex flex-col relative">
    
    <!-- 状态 A：如果还没有进入 (!hasEntered)，就只显示全屏巨幕 -->
    <!-- @enter-site="startExperience": 监听巨幕发出的 'enterSite' 信号，一旦听到，就执行 startExperience 函数 -->
    <template v-if="!hasEntered">
      <HeroSection @enter-site="startExperience" />
    </template>

    <!-- 状态 B：如果已经进入了 (hasEntered 为 true)，就显示真正的网站结构 -->
    <template v-else>
      <!-- 1. 顶部导航栏 -->
      <Navbar />
      
      <!-- 2. 主内容区：先放轮播图 -->
      <main class="flex-grow bg-white">
        <!-- 内部首页轮播图 -->
        <MainCarousel />
        
        <!-- 品牌历程/关于我们区块 -->
        <AboutSection />
        
        <!-- 品牌矩阵区块 -->
        <BrandsSection />
        
        <!-- 最新动态/公司生活区块 -->
        <NewsSection />
      </main>
      
      <!-- 3. 底部页脚 -->
      <Footer />
    </template>
    
  </div>
</template>


