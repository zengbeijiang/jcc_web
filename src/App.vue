<script setup>
// 引入 Vue 的响应式魔法
import { ref } from 'vue'

import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import Footer from './components/Footer.vue'

// 【核心逻辑】：创建一个状态变量，记录用户是否已经点击了“进入”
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
      
      <!-- 这里留作以后放真正的网页内容 (比如品牌历程、优势等) -->
      <main class="flex-grow flex justify-center items-center bg-gray-50">
        <p class="text-gray-400 text-xl">[ 真正的网站内容区，待建设... ]</p>
      </main>
      
      <!-- 3. 底部页脚 -->
      <Footer />
    </template>
    
  </div>
</template>


