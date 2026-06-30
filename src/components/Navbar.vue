<script setup>
// 【积木的逻辑区】
// 这里以后会写比如"点击按钮切换中英文"的逻辑
// 目前我们只需要展示，所以这里空着
</script>

<template>
  <!-- 【积木的骨架区】 -->
  <!-- nav 是 HTML5 里的语义化标签，专门用来包裹导航栏，本质上和 div 一样 -->
  <nav class="nav-bar">
    <!-- 左边的 Logo 或公司名字 -->
    <div class="logo">
      JCC SHOES
    </div>
    
    <!-- 右边的导航链接列表 -->
    <!-- ul 是无序列表 (unordered list)，li 是列表里的每一项 (list item) -->
    <ul class="nav-links">
      <!-- a 标签是超链接 (anchor)，href="#" 表示点击后暂时哪都不跳 -->
      <li><a href="#">首页</a></li>
      <li><a href="#">产品展示</a></li>
      <li><a href="#">关于我们</a></li>
      <li><a href="#">联系方式</a></li>
    </ul>
  </nav>
</template>

<style scoped>
/* 【积木的皮肤区】 */
.nav-bar {
  /* display: flex 是现代网页布局的神器！它让里面的东西自动排成一行 */
  display: flex; 
  /* space-between 意思是：最左边和最右边的元素靠边站，中间留出空白 */
  justify-content: space-between; 
  /* 垂直方向上居中对齐 */
  align-items: center; 
  /* 给导航栏加一点背景色和内边距 */
  background-color: #e9b4df42;
  padding: 15px 30px;
  /* 底部加一条细细的边框 */
  border-bottom: 1px solid #eaeaea; 
}

.logo {
  font-size: 24px;
  font-weight: bold;
  color: #fa8536ab; /* 给个亮一点的橙色，假设这是你爸公司的品牌色 */
}

/* 去掉 ul 列表默认的前面的小黑点 */
.nav-links {
  list-style: none;
  display: flex; /* 让四个链接也排成一行 */
  gap: 20px;     /* 链接之间隔开 20 像素 */
  margin: 0;
  padding: 0;
}

/* 去掉 a 标签默认的下划线，改个颜色 */
.nav-links a {
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

/* 鼠标悬停（hover）在链接上时，颜色变橙色 */
.nav-links a:hover {
  color: #d35400;
}
</style>