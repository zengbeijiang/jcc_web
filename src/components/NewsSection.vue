<script setup>
import { ref } from 'vue'

// 动态数据源
const newsList = ref([
  {
    id: 1,
    category: '品牌展会',
    title: '2026 春夏上海时装周',
    date: 'Oct 15, 2026',
    // 在 Tailwind 的 Grid 布局中，我们可以让某张图占据两列或两行，形成不对称美感
    gridClass: 'md:col-span-2 md:row-span-2', 
    bgColor: 'bg-slate-800'
  },
  {
    id: 2,
    category: '团队团建',
    title: '年度三亚冲浪之旅',
    date: 'Aug 05, 2026',
    gridClass: 'md:col-span-1 md:row-span-1',
    bgColor: 'bg-pink-100'
  },
  {
    id: 3,
    category: '客户来访',
    title: 'Jeffrey Campbell 团队东莞总部考察',
    date: 'Jul 22, 2026',
    gridClass: 'md:col-span-1 md:row-span-1',
    bgColor: 'bg-gray-200'
  }
])
</script>

<template>
  <!-- 背景用回纯白色，与上一层的浅灰区分开，形成节奏感 -->
  <section class="py-24 bg-white">
    <div class="max-w-7xl mx-auto px-6 md:px-12">
      
      <!-- 头部：左右分栏结构 -->
      <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
        <div>
          <h3 class="text-pink-600 font-bold tracking-widest uppercase text-sm mb-4">最新动态 / Journal</h3>
          <h2 class="text-4xl font-extrabold text-slate-800">在路上的我们</h2>
        </div>
        <!-- 查看更多按钮 -->
        <a href="#" class="inline-flex items-center text-slate-600 font-bold hover:text-pink-600 transition-colors group">
          查看全部记录
          <span class="ml-2 transform group-hover:translate-x-1 transition-transform">→</span>
        </a>
      </div>

      <!-- 不对称拼图网格 (Bento Grid) -->
      <!-- 电脑端分3列，行高固定为 250px，通过 col-span 和 row-span 组合出大小不一的格子 -->
      <div class="grid grid-cols-1 md:grid-cols-3 auto-rows-[250px] gap-6">
        
        <div 
          v-for="news in newsList" 
          :key="news.id"
          :class="[
            'relative rounded-2xl overflow-hidden group cursor-pointer',
            news.gridClass,
            news.bgColor
          ]"
        >
          <!-- 图片占位区域 -->
          <div class="absolute inset-0 flex items-center justify-center text-slate-400 font-bold opacity-30">
            {{ news.title }} (图片)
          </div>

          <!-- 悬停遮罩层：默认半透明，悬停时加深变黑 -->
          <div class="absolute inset-0 bg-black/20 group-hover:bg-black/40 transition-colors duration-500"></div>

          <!-- 文字信息浮层 (定位在左下角) -->
          <div class="absolute inset-0 p-8 flex flex-col justify-end transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500">
            <!-- 标签 -->
            <span class="inline-block px-3 py-1 bg-white/20 backdrop-blur-md text-white text-xs font-bold rounded-full mb-3 w-max">
              {{ news.category }}
            </span>
            <!-- 标题 (如果是黑色背景，文字就是白色；这里统一用白字，因为有暗色遮罩) -->
            <h4 class="text-2xl font-bold text-white mb-2 leading-tight">
              {{ news.title }}
            </h4>
            <!-- 日期：默认透明度低，悬停时变清晰 -->
            <span class="text-white/60 text-sm font-medium group-hover:text-white/90 transition-colors">
              {{ news.date }}
            </span>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>