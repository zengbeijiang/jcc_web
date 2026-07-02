<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

// 记录鼠标的实时坐标
const mouseX = ref(0)
const mouseY = ref(0)

// 定义七种彩虹色
const colors = ['#FF0000', '#FF7F00', '#FFFF00', '#00FF00', '#0000FF', '#4B0082', '#9400D3']

// 【重构逻辑】：回到 SVG 模式，使用全新的“圆润海胆”形状
const splatters = colors.map((color, index) => ({
  color: color,
  // 1. 颜色接替变慢：出现间隔从 0.3s 延长到 0.6s
  delay: index * 0.6,
  rotate: Math.floor(Math.random() * 360),
  flip: Math.random() > 0.5 ? 1 : -1
}))

// 监听鼠标移动事件，实时更新坐标
const updateMousePosition = (e) => {
  mouseX.value = e.clientX
  mouseY.value = e.clientY
}

// 在组件挂载时（页面加载完）开始监听鼠标移动
onMounted(() => {
  window.addEventListener('mousemove', updateMousePosition)
})

// 在组件卸载时清理监听器（好习惯）
onUnmounted(() => {
  window.removeEventListener('mousemove', updateMousePosition)
})
</script>

<template>
  <!-- 外层容器：pointer-events-none 极其重要，确保这个假鼠标不会挡住下面真实的点击事件 -->
  <!-- z-50: 确保它在整个网页的最上层 -->
  <div class="fixed inset-0 pointer-events-none z-50 overflow-hidden">
    
    <!-- 生成七个不规则颜料块 -->
    <div 
      v-for="(item, index) in splatters" 
      :key="index"
      class="absolute mix-blend-screen"
      :style="{
        left: `${mouseX - 10}px`,
        top: `${mouseY - 10}px`,
        width: '20px',
        height: '20px',
        color: item.color, 
        transform: `rotate(${item.rotate}deg) scaleX(${item.flip})`,
        // 2. 动画总时长设为 4.2s (7种颜色 * 0.6s间隔)，保证循环周期一致
        animation: `explode 4.2s infinite`,
        animationDelay: `${item.delay}s`
      }"
    >
      <!-- 引入全新手绘的“圆润海胆/颜料飞溅” SVG 路径 -->
      <svg viewBox="0 0 200 200" class="w-full h-full fill-current">
        <path d="M100,10 C115,10 115,40 135,45 C165,50 170,75 145,90 C135,95 160,120 145,140 C130,160 110,140 95,155 C75,180 55,160 60,135 C65,115 30,120 35,95 C40,70 20,50 45,40 C70,30 80,10 100,10 Z" />
      </svg>
    </div>

  </div>
</template>

<style>
/* 定义名为 explode 的动画：从中心放大并变透明 */
@keyframes explode {
  0% {
    transform: scale(0.1); 
    opacity: 0.9;
  }
  /* 3. 核心物理模型：在总时长的前 12% (约0.5秒) 内迅速炸开，体现极速爆炸感 */
  12% {
    transform: scale(1.5); 
    opacity: 0;
  }
  /* 剩下的 88% 时间保持透明消失状态，等待下一个周期，从而实现“接替变慢” */
  100% {
    transform: scale(1.5);
    opacity: 0;
  }
}

/* 隐藏全局的真实鼠标指针 */
body {
  cursor: none !important;
}
/* 为了确保悬停在按钮上也不显示小手，把 a 和 button 的 cursor 也禁掉 */
a, button {
  cursor: none !important;
}
</style>