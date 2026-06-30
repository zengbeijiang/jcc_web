<script setup>
// 从 vue 核心库中引入 ref 这个魔法工具
import { ref } from 'vue'

// 定义一个“响应式变量”。
const slogan = ref('连接世界的每一步')

// 写一个小函数，用来改变这个标语
const changeSlogan = () => {
  // 加入逻辑判断：如果当前是 A，就换成 B；否则就换回 A
  if (slogan.value === '连接世界的每一步') {
    slogan.value = '让世界感受中国制造的温度'
  } else {
    slogan.value = '连接世界的每一步'
  }
}
</script>

<template>
  <section class="hero-container">
    <div class="hero-content">
      <!-- 看这里！我们把刚才定义的变量 slogan 放进来了 -->
      <h1>{{ slogan }}</h1>
      
      <p>JCC SHOES - 专注高品质外贸女鞋制造与出口。</p>
      
      <!-- @click 是 Vue 的指令，意思是：当用户点击这个按钮时，去执行 changeSlogan 这个函数 -->
      <a href="#" class="cta-button" @click.prevent="changeSlogan">点击切换标语</a>
    </div>
  </section>
</template>

<style scoped>
/* Hero 区域的皮肤 */
.hero-container {
  /* 我们用一个好看的渐变色来模拟大图背景，未来你可以把它换成一张真实的制鞋工厂大图 */
  background: linear-gradient(135deg, #fdfbfb 0%, #ebedee 100%);
  /* 让这个区块高度足够大，至少占满屏幕一半的高度 (50vh = 50% viewport height) */
  min-height: 50vh; 
  /* 又见 Flex 布局！这次我们用它来把里面的内容绝对居中 */
  display: flex;
  justify-content: center; /* 水平居中 */
  align-items: center;     /* 垂直居中 */
  text-align: center;      /* 文字本身也居中对齐 */
  padding: 40px 20px;
}

.hero-content h1 {
  font-size: 3rem; /* 标题要足够大，震撼！ */
  color: #2c3e50;
  margin-bottom: 20px;
}

.hero-content p {
  font-size: 1.2rem;
  color: #7f8c8d;
  margin-bottom: 40px;
  max-width: 600px; /* 限制段落的最大宽度，防止文字太长显得排版松散 */
}

/* 把普通的超链接变成一个漂亮的按钮 */
.cta-button {
  display: inline-block;
  background-color: #d35400; /* 和 Navbar 里的 Logo 颜色呼应 */
  color: white;
  padding: 12px 30px;
  font-size: 1.1rem;
  text-decoration: none; /* 去掉默认下划线 */
  border-radius: 25px; /* 给它一个圆角 */
  font-weight: bold;
  transition: background-color 0.3s; /* 增加一点鼠标放上去的平滑过渡动画 */
}

.cta-button:hover {
  background-color: #e67e22; /* 悬停时颜色变浅一点点 */
}
</style>