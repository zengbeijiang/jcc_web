<script setup>
// 【JavaScript 区域】
// 这里是写业务逻辑的地方，目前我们还不需要写逻辑。
// 等搭好积木后，我们会在这里 "import" (导入) 那些积木。
import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <!-- 【HTML 结构区域】 -->
  <!-- div: 是网页里最常用的"盒子"，用来把里面的内容包在一起，方便整体控制位置 -->
  <!-- 引入 Navbar 组件 -->
  <Navbar />
  <!-- 引入 HeroSection 组件 -->
  <HeroSection />
  <!-- 引入 Footer 组件 -->
  <div class="app-container">
    <!-- h1: Heading 1，页面里最大的一级标题。通常一个页面只有一个 -->
    <h1>JCC Web - 外贸女鞋展示</h1>
    
    <!-- p: Paragraph，段落标签，用来写普通正文 -->
    <p>我们的第一个现代前端骨架搭建成功！</p>
  </div>
  <Footer />
</template>

<style scoped>
/* 【CSS 样式区域】 */
/* scoped 魔法：这里的样式只在这个 App.vue 文件里生效，不会跑到外面去捣乱 */

/* .app-container：控制上面那个 class="app-container" 的 div 盒子 */
.app-container {
  text-align: center; /* 盒子里的文字全部居中对齐 */
  padding: 50px;      /* 盒子的内边距（文字距离盒子边缘的距离）是 50 像素 */
  font-family: sans-serif; /* 字体设置为无衬线字体（比较现代、干净的字体） */
}

/* h1：专门控制上面的 <h1> 标签 */
h1 {
  color: #333; /* 文字颜色设置为深灰色（#000是纯黑，#333是高级一点的深灰） */
}
</style>
