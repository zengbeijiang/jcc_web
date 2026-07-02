<script setup>
// 【积木的逻辑区】
// 这里以后会写比如"点击按钮切换中英文"的逻辑
// 目前我们只需要展示，所以这里空着
</script>

<template>
  <!-- 【积木的骨架与皮肤区 (Tailwind 魔法)】 -->
  
  <!-- nav 外层大盒子： -->
  <!-- flex: 开启弹性布局（让里面的 Logo 和链接排成一行） -->
  <!-- justify-between: 水平两端对齐（Logo在最左，链接在最右，中间留空） -->
  <!-- items-center: 垂直居中对齐 -->
  <!-- bg-gray-50: 背景(bg)为极浅灰色(50代表灰度，数值越小越浅，白到黑是50~950) -->
  <!-- px-8: 水平方向的内边距(padding-x)为8档（32px） -->
  <!-- py-4: 垂直方向的内边距(padding-y)为4档（16px） -->
  <!-- border-b: 在底部(bottom)加一条边框线 -->
  <!-- border-gray-200: 边框线颜色为浅灰色 -->
  <nav class="flex justify-between items-center bg-gray-50 px-8 py-4 border-b border-gray-200">
    
    <!-- Logo 区块： -->
    <!-- text-2xl: 字体大小设为 2 Extra Large (超大) -->
    <!-- font-bold: 字体加粗 -->
    <!-- text-orange-600: 文字颜色设为橙色 (600是色彩浓度) -->
    <div class="text-2xl font-bold text-orange-600">JCC SHOES</div>
    
    <!-- 右侧链接列表： -->
    <!-- flex: 让列表里的 4 个 <li> 也横向排成一行 -->
    <!-- gap-8: 元素之间的间距(gap)设为8档，完美替代了以前繁琐的 margin -->
    <ul class="flex gap-8">
      
      <!-- 链接单项： -->
      <!-- text-gray-700: 默认文字颜色深灰 -->
      <!-- font-medium: 字体中等粗细 (比普通稍微粗一点点) -->
      <!-- hover:text-orange-600: 【核心互动】鼠标悬停(hover)时，文字变成橙色 -->
      <!-- transition-colors: 颜色变化时带有平滑的过渡动画，拒绝生硬闪烁 -->
      <li><a href="#" class="text-gray-700 font-medium hover:text-orange-600 transition-colors">首页</a></li>
      <li><a href="#" class="text-gray-700 font-medium hover:text-orange-600 transition-colors">发展历程</a></li>
      <li><a href="#" class="text-gray-700 font-medium hover:text-orange-600 transition-colors">品牌矩阵</a></li>
      <li><a href="#" class="text-gray-700 font-medium hover:text-orange-600 transition-colors">核心优势</a></li>
      <li><a href="#" class="text-gray-700 font-medium hover:text-orange-600 transition-colors">联系我们</a></li>
    </ul>
  </nav>
</template>

