<script setup>
import { ref } from 'vue'

// 这里的核心思维是：数据驱动视图
// 我们把品牌信息存在一个数组(List)里，而不是在 HTML 里写死。
// 这样以后加新品牌，只需要在这个数组里加一段代码即可，非常利于后期维护。
const brands = ref([
  {
    id: 1,
    name: 'Jeffrey Campbell',
    origin: 'USA',
    desc: '以前卫、独立、复古的设计风格风靡全球的美国设计师女鞋品牌。',
    bgColor: 'bg-slate-200' // 占位图背景色
  },
  {
    id: 2,
    name: 'Just About',
    origin: 'China',
    desc: '依托强大制造基因孵化的本土独立潮流女鞋品牌，探索先锋美学。',
    bgColor: 'bg-pink-50'
  },
  {
    id: 3,
    name: '更多品牌',
    origin: 'Global',
    desc: '更多国际优质小众品牌正在引入中，敬请期待...',
    bgColor: 'bg-gray-100'
  }
])
</script>

<template>
  <!-- 背景稍微用一点点浅灰(bg-gray-50)，用来和上面纯白的 AboutSection 区分开 -->
  <section class="py-24 bg-gray-50">
    <div class="max-w-7xl mx-auto px-6 md:px-12">
      
      <!-- 头部标题区 -->
      <div class="text-center mb-16">
        <h3 class="text-pink-600 font-bold tracking-widest uppercase text-sm mb-4">品牌矩阵 / Our Brands</h3>
        <h2 class="text-4xl font-extrabold text-slate-800 mb-4">连接全球先锋设计</h2>
        <p class="text-slate-500 max-w-2xl mx-auto text-lg">
          我们不仅是制造者，更是品牌的孵化器与市场的引路人。
        </p>
      </div>

      <!-- 卡片网格区 -->
      <!-- grid-cols-1(手机1列) -> md:grid-cols-2(平板2列) -> lg:grid-cols-3(电脑3列) -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        
        <!-- v-for="brand in brands"：Vue 的循环魔法，遍历上面的数组生成卡片 -->
        <!-- group：Tailwind 的高级技巧，让父元素悬停时，子元素能跟着做动画 -->
        <div 
          v-for="brand in brands" 
          :key="brand.id"
          class="bg-white rounded-2xl overflow-hidden shadow-sm hover:shadow-xl hover:-translate-y-2 transition-all duration-300 cursor-pointer group"
        >
          <!-- 卡片上半部分：占位图片区 (长宽比 4:3) -->
          <div :class="['w-full aspect-[4/3] flex items-center justify-center relative overflow-hidden', brand.bgColor]">
            <span class="text-gray-400 font-bold tracking-widest">{{ brand.name }} (图片)</span>
            <!-- 悬停时出现的半透明遮罩 -->
            <div class="absolute inset-0 bg-black/5 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
          </div>
          
          <!-- 卡片下半部分：文字信息区 -->
          <div class="p-8">
            <div class="flex items-center justify-between mb-4">
              <h4 class="text-2xl font-bold text-slate-800">{{ brand.name }}</h4>
              <!-- 品牌发源地小标签 -->
              <span class="px-3 py-1 bg-slate-100 text-slate-600 text-xs font-bold rounded-full">{{ brand.origin }}</span>
            </div>
            <p class="text-slate-600 leading-relaxed text-sm">
              {{ brand.desc }}
            </p>
            
            <!-- 隐藏的“探索”小按钮，鼠标放上卡片时才会从左边滑入出现 -->
            <div class="mt-6 flex items-center text-pink-600 font-bold text-sm opacity-0 group-hover:opacity-100 transition-all duration-300 transform -translate-x-4 group-hover:translate-x-0">
              EXPLORE <span class="ml-2">→</span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>