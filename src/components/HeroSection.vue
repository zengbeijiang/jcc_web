<script setup>
import { ref } from 'vue'

// 1. 声明我们要向上级 (App.vue) 发送的信号 (事件)
// defineEmits 是 Vue 的内置魔法，用来定义组件可以向外“大喊”什么信号
const emit = defineEmits(['enterSite'])

const slogan = ref('深耕全球潮流，赋能中国市场')

// 2. 当用户点击“进入网站”时执行的函数
const handleEnter = () => {
  // 向外大喊一声：'enterSite' (有人按了进入按钮啦！)
  emit('enterSite')
}
</script>

<template>
  <!-- Hero 区域的骨架与皮肤 (Tailwind 重构版) -->
  
  <!-- 外层大盒子 (.hero-container) -->
  <!-- min-h-screen: 让高度占满整个屏幕 (100vh) -->
  <!-- overflow-hidden: 确保里面的视频如果超出屏幕比例，超出的部分会被隐藏，不出现滚动条 -->
  <section class="relative min-h-screen flex justify-center items-center text-center px-5 overflow-hidden">
    
    <!-- 【新增】：HTML5 视频背景层 -->
    <!-- autoplay: 自动播放 -->
    <!-- loop: 循环播放 -->
    <!-- muted: 必须静音，否则现代浏览器会拦截自动播放 -->
    <!-- playsinline: 保证在苹果手机上内联播放，而不是强制全屏 -->
    <!-- object-cover: 让视频等比例缩放填满整个屏幕，裁剪掉多余部分 -->
    <video autoplay muted playsinline class="absolute inset-0 w-full h-full object-cover">
      <!-- 引入 assets 文件夹里的视频文件 -->
      <source src="../assets/herosection_video.mp4" type="video/mp4" />
    </video>
    
    <!-- 暗色遮罩层 (Overlay)： -->
    <!-- 为什么要有遮罩？因为图片可能很亮/很花，直接放白字会看不清。加一层半透明的黑底，能保证文字的绝对清晰。 -->
    <!-- absolute inset-0: 绝对定位，铺满整个父元素(section) -->
    <!-- bg-black/50: 黑色背景，透明度 50% (这就是 Tailwind v4 的透明度快捷语法) -->
    <div class="absolute inset-0 bg-black/50"></div>
    
    <!-- 内容容器： -->
    <!-- relative: 因为外层有遮罩了，内容必须要设置为 relative 才能“浮”在遮罩上面，否则会被遮罩盖住 -->
    <!-- z-10: 提高层级，确保在最顶层 -->
    <div class="relative z-10 hero-content">
      <!-- 大标题 (h1) -->
      <!-- text-white: 背景变暗了，文字必须变成白色 -->
      <!-- drop-shadow-md: 给文字加一点点阴影，进一步提升清晰度 -->
      <h1 class="text-5xl text-white mb-5 font-bold drop-shadow-lg">
        {{ slogan }}
      </h1>
      
      <!-- 描述段落 (p) -->
      <!-- text-gray-200: 文字用浅灰色，比纯白稍微柔和一点 -->
      <p class="text-xl text-gray-200 mb-10 max-w-2xl mx-auto drop-shadow-md">
        专注国际潮流女鞋品牌代理与市场孵化。Jeffrey Campbell 中国区核心合作伙伴，拥有深厚供应链底蕴的品牌管理专家。
      </p>
      
      <!-- 动作按钮 (a) -->
      <!-- 按钮文字改为"探索品牌"，点击时触发 handleEnter 函数 -->
      <a href="#" class="inline-block bg-transparent border-2 border-white text-white px-10 py-4 text-lg rounded-full font-bold tracking-widest uppercase transition-all duration-300 hover:bg-white hover:text-slate-900" @click.prevent="handleEnter">
        探索品牌 / Enter
      </a>
    </div>
  </section>
</template>

