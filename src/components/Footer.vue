<script setup>
// Footer 组件的逻辑区（暂空）
</script>

<template>
  <!-- 【积木的骨架与皮肤区 (Tailwind 重构版)】 -->
  
  <!-- footer 外层大盒子： -->
  <!-- bg-slate-800: 背景深石板灰 (近似原来的 #2c3e50) -->
  <!-- text-slate-200: 文字浅灰 (近似 #ecf0f1) -->
  <!-- py-8: 上下内边距 32px -->
  <!-- mt-auto: (Margin Top Auto) 这个极其重要！它能把页脚死死地推到页面最底部 -->
  <footer class="bg-slate-800 text-slate-200 py-8 mt-auto">
    
    <!-- 内容容器 (footer-content)： -->
    <!-- flex justify-between items-center: 两端对齐的弹性盒子 -->
    <!-- max-w-6xl: 最大宽度 72rem (约1152px) -->
    <!-- mx-auto: 水平绝对居中 -->
    <!-- px-8: 左右内边距 32px，防止屏幕太小时文字贴边 -->
    <div class="flex justify-between items-center max-w-6xl mx-auto px-8">
      
      <!-- 左侧版权信息：字号变小一点 (text-sm) -->
      <p class="text-sm">&copy; 2026 JCC SHOES. 保留所有权利。</p>
      
      <!-- 右侧链接列表：横向排列 (flex)，间距 (gap-6) -->
      <ul class="flex gap-6">
        <!-- text-slate-400: 链接默认偏灰 -->
        <!-- hover:text-white: 悬停时变成纯白 -->
        <!-- transition-colors: 平滑过渡动画 -->
        <!-- text-sm: 字号偏小 -->
        <li><a href="#" class="text-slate-400 text-sm hover:text-white transition-colors">关于我们</a></li>
        <li><a href="#" class="text-slate-400 text-sm hover:text-white transition-colors">隐私政策</a></li>
        <li><a href="#" class="text-slate-400 text-sm hover:text-white transition-colors">服务条款</a></li>
      </ul>
    </div>
  </footer>
</template>


