<script setup>
// Footer 组件的逻辑区（暂空）
</script>

<template>
  <!-- 【积木的骨架区】 -->
  <!-- footer 是 HTML5 的语义化标签，专门用于网页底部的页脚 -->
  <footer class="footer">
    <div class="footer-content">
      <!-- 左边放版权信息 -->
      <p>&copy; 2026 JCC SHOES. 保留所有权利。</p>
      
      <!-- 右边放一些简单的链接，比如隐私政策等 -->
      <ul class="footer-links">
        <li><a href="#">关于我们</a></li>
        <li><a href="#">隐私政策</a></li>
        <li><a href="#">服务条款</a></li>
      </ul>
    </div>
  </footer>
</template>

<style scoped>
/* 【积木的皮肤区】 */
.footer {
  /* 页脚通常用深色背景，显得稳重，也能和上面的白色内容区区分开 */
  background-color: #2c3e50;
  color: #ecf0f1; /* 文字用浅灰色，保证在深色背景上的可读性 */
  padding: 20px 0; /* 上下内边距 20px，左右 0 */
  /* 让页脚总是贴在最底部的一种小技巧，以后会详细讲，这里先用上 */
  margin-top: auto; 
}

.footer-content {
  /* 又见 Flex！用来把左边的版权和右边的链接分到两边 */
  display: flex;
  justify-content: space-between;
  align-items: center;
  /* 限制一下最大宽度，别让它在超大屏幕上拉得太开 */
  max-width: 1200px;
  margin: 0 auto; /* 盒子本身居中 */
  padding: 0 30px; /* 左右稍微留点边距，别贴着屏幕边缘 */
}

/* 右侧链接列表的样式 */
.footer-links {
  list-style: none; /* 去掉小黑点 */
  display: flex;    /* 横向排列 */
  gap: 15px;        /* 链接间距 */
  margin: 0;
  padding: 0;
}

.footer-links a {
  color: #bdc3c7;
  text-decoration: none;
  font-size: 0.9rem; /* 页脚字稍微小一点 */
  transition: color 0.3s;
}

.footer-links a:hover {
  color: #ffffff; /* 悬停时变纯白 */
}
</style>
