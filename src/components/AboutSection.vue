<script setup>
// 纯展示组件，无需复杂逻辑
</script>

<template>
  <!-- 外层容器：上下留出充足的空白 (py-20)，背景用极简的白色 -->
  <section class="py-20 bg-white">
    <!-- 内容限制最大宽度，水平居中 -->
    <div class="max-w-6xl mx-auto px-6 md:px-12">
      
      <!-- 经典的网格布局：电脑端分两列 (grid-cols-2)，间距加大 (gap-16) -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-16 items-center">
        
        <!-- 左侧：视觉图片区 -->
        <!-- 暂时用一个占位灰框代替，以后可以放你们工厂或者设计室的高清照片 -->
        <div class="relative">
          <div class="aspect-square rounded-2xl bg-gray-200 overflow-hidden shadow-xl">
             <!-- 如果你有图片，可以把下面这行取消注释并替换 src -->
             <!-- <img src="../assets/your-factory-image.jpg" class="w-full h-full object-cover" /> -->
          </div>
          <!-- 装饰性元素：一个小方块偏移在主图后面，改成偏粉/橙的色调 -->
          <div class="absolute -bottom-6 -right-6 w-48 h-48 bg-pink-50 rounded-2xl -z-10"></div>
        </div>

        <!-- 右侧：文字叙述区 -->
        <div>
          <!-- 小标题/引言 -->
          <h3 class="text-pink-600 font-bold tracking-widest uppercase text-sm mb-4">关于我们 / About Us</h3>
          
          <!-- 主标题 -->
          <h2 class="text-4xl font-extrabold text-slate-800 mb-6 leading-tight">
            从东莞制造<br/>到全球品牌孵化
          </h2>
          
          <!-- 核心文案 -->
          <p class="text-slate-600 text-lg mb-6 leading-relaxed">
            二十年来，我们扎根于全球鞋业制造中心——东莞。从最初代工生产高品质外贸女鞋，到如今成为 Jeffrey Campbell 等国际知名潮流品牌的中国区核心合作伙伴。
          </p>
          <p class="text-slate-600 text-lg mb-8 leading-relaxed">
            我们不仅拥有深厚的供应链底蕴与严苛的质控体系，更具备敏锐的时尚嗅觉与本土化市场开拓能力。我们致力于构建一座桥梁，让真正优质的小众时尚品牌，走进中国消费者的视野。
          </p>
          
          <!-- 数据/优势提炼 (Flex 布局排成一行) -->
          <div class="flex gap-8 border-t border-gray-100 pt-8">
            <div>
              <div class="text-3xl font-bold text-slate-800 mb-1">20+</div>
              <div class="text-sm text-gray-500 uppercase tracking-wide">年制造经验</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-slate-800 mb-1">Top 1</div>
              <div class="text-sm text-gray-500 uppercase tracking-wide">核心代理商</div>
            </div>
            <div>
              <div class="text-3xl font-bold text-slate-800 mb-1">100%</div>
              <div class="text-sm text-gray-500 uppercase tracking-wide">质控承诺</div>
            </div>
          </div>
          
        </div>
      </div>
      
    </div>
  </section>
</template>