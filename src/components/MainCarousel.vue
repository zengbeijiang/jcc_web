<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// 1. 数据层：轮播图的素材数组
const slides = ref([
  {
    id: 1,
    url: 'https://images.unsplash.com/photo-1549298916-b41d501d3772?q=80&w=2000&auto=format&fit=crop', // 占位图1：女鞋
    title: '2026 春夏系列',
    subtitle: '探索优雅与舒适的完美平衡'
  },
  {
    id: 2,
    url: 'https://images.unsplash.com/photo-1595950653106-6c9ebd614d3a?q=80&w=2000&auto=format&fit=crop', // 占位图2：运动鞋
    title: 'Jeffrey Campbell 联名款',
    subtitle: '打破常规，定义街头新潮流'
  },
  {
    id: 3,
    url: 'https://images.unsplash.com/photo-1560769629-975ec94e6a86?q=80&w=2000&auto=format&fit=crop', // 占位图3：高跟鞋
    title: 'Just About 独立品牌',
    subtitle: '为亚洲女性脚型专属定制'
  }
])

// 2. 状态层：当前显示的幻灯片索引
const currentIndex = ref(0)

// 3. 动作层：切换逻辑
const nextSlide = () => {
  // 如果到了最后一张，就回到第 0 张；否则索引 +1
  currentIndex.value = currentIndex.value === slides.value.length - 1 ? 0 : currentIndex.value + 1
}

const prevSlide = () => {
  // 如果是第 0 张，就跳到最后一张；否则索引 -1
  currentIndex.value = currentIndex.value === 0 ? slides.value.length - 1 : currentIndex.value - 1
}

const goToSlide = (index) => {
  currentIndex.value = index
}

// 4. 定时器：自动轮播
let timer = null
onMounted(() => {
  // 组件加载后，每隔 5000 毫秒（5秒）自动切换下一张
  timer = setInterval(nextSlide, 5000)
})

onUnmounted(() => {
  // 组件销毁时，清理定时器，防止内存泄漏
  clearInterval(timer)
})
</script>

<template>
  <!-- 轮播图外层容器：相对定位，高度设定为屏幕的 70% -->
  <div class="relative w-full h-[70vh] overflow-hidden bg-gray-900 group">
    
    <!-- 幻灯片渲染区 -->
    <div 
      v-for="(slide, index) in slides" 
      :key="slide.id"
      class="absolute inset-0 w-full h-full transition-opacity duration-1000 ease-in-out"
      :class="index === currentIndex ? 'opacity-100 z-10' : 'opacity-0 z-0'"
    >
      <!-- 背景图片 -->
      <img :src="slide.url" class="w-full h-full object-cover opacity-80" />
      
      <!-- 黑色渐变遮罩，让文字更清晰 -->
      <div class="absolute inset-0 bg-gradient-to-r from-black/70 to-transparent"></div>
      
      <!-- 文字内容区 -->
      <div class="absolute inset-0 flex flex-col justify-center items-start px-12 md:px-24">
        <!-- 只有当前幻灯片的文字才会触发淡入上浮动画 -->
        <h2 
          class="text-4xl md:text-6xl font-bold text-white mb-4 transition-all duration-700 delay-300"
          :class="index === currentIndex ? 'translate-y-0 opacity-100' : 'translate-y-10 opacity-0'"
        >
          {{ slide.title }}
        </h2>
        <p 
          class="text-xl md:text-2xl text-gray-200 transition-all duration-700 delay-500"
          :class="index === currentIndex ? 'translate-y-0 opacity-100' : 'translate-y-10 opacity-0'"
        >
          {{ slide.subtitle }}
        </p>
      </div>
    </div>

    <!-- 左右切换按钮 (默认隐藏，鼠标悬停外层容器 group-hover 时显示) -->
    <button 
      @click="prevSlide" 
      class="absolute left-4 top-1/2 -translate-y-1/2 z-20 p-2 bg-white/20 hover:bg-white/40 rounded-full text-white opacity-0 group-hover:opacity-100 transition-opacity"
    >
      <!-- 向左的 SVG 箭头 -->
      <svg xmlns="http://www.开展org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-8 h-8">
        <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 19.5L8.25 12l7.5-7.5" />
      </svg>
    </button>
    <button 
      @click="nextSlide" 
      class="absolute right-4 top-1/2 -translate-y-1/2 z-20 p-2 bg-white/20 hover:bg-white/40 rounded-full text-white opacity-0 group-hover:opacity-100 transition-opacity"
    >
      <!-- 向右的 SVG 箭头 -->
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-8 h-8">
        <path stroke-linecap="round" stroke-linejoin="round" d="M8.25 4.5l7.5 7.5-7.5 7.5" />
      </svg>
    </button>

    <!-- 底部指示器 (小圆点) -->
    <div class="absolute bottom-6 left-1/2 -translate-x-1/2 z-20 flex gap-3">
      <button 
        v-for="(_, index) in slides" 
        :key="index"
        @click="goToSlide(index)"
        class="w-3 h-3 rounded-full transition-all duration-300"
        :class="index === currentIndex ? 'bg-pink-200 w-8' : 'bg-white/50 hover:bg-white/80'"
      ></button>
    </div>

  </div>
</template>