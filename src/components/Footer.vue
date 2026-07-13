<script setup>
// Footer 组件的逻辑区（暂空）
</script>

<template>
  <!-- 升级版大页脚 (Fat Footer) -->
  <footer class="bg-slate-900 text-slate-300 pt-20 pb-8 mt-auto border-t border-slate-800">
    <div class="max-w-7xl mx-auto px-6 md:px-12">
      
      <!-- 主内容区：分左右两列 -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-16 mb-16">
        
        <!-- 左侧：品牌 Slogan 与愿景 -->
        <div>
          <h2 class="text-3xl font-bold text-white mb-6">
            步履不停，<br/>探索先锋美学。
          </h2>
          <p class="text-slate-400 max-w-sm leading-relaxed text-sm">
            我们致力于连接全球优质制鞋工艺与先锋设计理念，将最前沿的小众潮流带给中国消费者。
          </p>
        </div>

        <!-- 右侧：联系方式网格 (2列) -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-8">
          
          <!-- 联系方式块 -->
          <div>
            <h4 class="text-white font-bold tracking-widest text-xs uppercase mb-4">联系我们 / Contact</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li class="flex flex-col">
                <span class="text-slate-500 text-xs mb-1">Email</span>
                <a href="mailto:info@jccshoes.com" class="hover:text-pink-500 transition-colors">info@jccshoes.com</a>
              </li>
              <li class="flex flex-col">
                <span class="text-slate-500 text-xs mb-1">Phone</span>
                <a href="tel:+8612345678901" class="hover:text-pink-500 transition-colors">+86 123 4567 8901</a>
              </li>
            </ul>
          </div>

          <!-- 地址块 -->
          <div>
            <h4 class="text-white font-bold tracking-widest text-xs uppercase mb-4">总部 / Headquarters</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li class="flex flex-col leading-relaxed">
                <span class="text-slate-500 text-xs mb-1">Address</span>
                <span>广东省东莞市<br/>某某区某某工业园<br/>JCC 品牌中心</span>
              </li>
            </ul>
          </div>
          
        </div>
      </div>

      <!-- 底部版权区 (细线分隔) -->
      <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4">
        <p class="text-xs text-slate-500">&copy; 2026 JCC SHOES. All rights reserved.</p>
        <ul class="flex gap-6">
          <li><a href="#" class="text-slate-500 text-xs hover:text-white transition-colors">关于我们</a></li>
          <li><a href="#" class="text-slate-500 text-xs hover:text-white transition-colors">隐私政策</a></li>
        </ul>
      </div>

    </div>
  </footer>
</template>


