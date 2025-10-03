<template>
  <div class="page-container">
    <!-- 星空背景 -->
    <div id="stars"></div>
    
    <!-- 月亮 -->
    <div class="moon"></div>
    
    <!-- 灯笼 -->
    <div class="lantern-container">
      <div class="lantern-pole"></div>
      <div class="lantern">
        <div class="lantern-content">月</div>
        <div class="lantern-tassel"></div>
      </div>
    </div>
    
    <!-- 主内容 -->
    <div class="content">
      <h1>中秋佳节</h1>
      
      <p class="subtitle">愿这皎洁的月光带来无限的思念与祝福</p>
      
      <!-- 中秋诗句 -->
      <div class="poem-box">
        <p class="poem">"但愿人长久，千里共婵娟"</p>
        <p class="poet">—— 苏轼</p>
      </div>
      
      <!-- 祝福按钮 -->
      <button @click="showWish = true; launchFireworks()">
        点击发送祝福
      </button>
      
      <!-- 祝福文本 -->
      <div v-if="showWish" class="wish-text">
        <p>中秋快乐，阖家幸福，万事如意！</p>
      </div>
    </div>
    
    <!-- 底部信息 -->
    <footer>
      <p>祝大家中秋节快乐 | 月圆人团圆</p>
    </footer>
    
    <!-- 烟花容器 -->
    <div id="fireworks"></div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue';

const showWish = ref(false);

// 创建星空
function createStars() {
  const starsContainer = document.getElementById('stars');
  const starCount = 100;
  
  for (let i = 0; i < starCount; i++) {
    const star = document.createElement('div');
    star.className = 'star';
    
    // 随机大小
    const size = Math.random() * 3 + 1;
    star.style.width = `${size}px`;
    star.style.height = `${size}px`;
    
    // 随机位置
    star.style.left = `${Math.random() * 100}%`;
    star.style.top = `${Math.random() * 100}%`;
    
    starsContainer.appendChild(star);
  }
}

// 创建烟花
function createFirework(x, y) {
  const fireworksContainer = document.getElementById('fireworks');
  const firework = document.createElement('div');
  
  // 随机颜色
  const colors = ['#FFD700', '#FF6B6B', '#4ECDC4', '#45B7D1', '#FFA07A'];
  const color = colors[Math.floor(Math.random() * colors.length)];
  
  firework.style.cssText = `
    position: absolute;
    left: ${x}px;
    top: ${y}px;
    width: 6px;
    height: 6px;
    background-color: ${color};
    border-radius: 50%;
    box-shadow: 0 0 20px 10px ${color}80;
    transform: scale(0);
    opacity: 1;
    transition: all 0.8s ease-out;
  `;
  
  fireworksContainer.appendChild(firework);
  
  // 触发动画
  setTimeout(() => {
    firework.style.transform = 'scale(15)';
    firework.style.opacity = '0';
  }, 10);
  
  // 移除烟花元素
  setTimeout(() => {
    fireworksContainer.removeChild(firework);
  }, 800);
}

// 发射烟花
function launchFireworks() {
  for (let i = 0; i < 10; i++) {
    setTimeout(() => {
      const x = Math.random() * window.innerWidth;
      const y = Math.random() * window.innerHeight * 0.7;
      createFirework(x, y);
    }, i * 200);
  }
}

// 随机烟花
function randomFireworks() {
  setInterval(() => {
    if (Math.random() > 0.7) {
      const x = Math.random() * window.innerWidth;
      const y = Math.random() * window.innerHeight * 0.6;
      createFirework(x, y);
    }
  }, 3000);
}

onMounted(() => {
  createStars();
  randomFireworks();
});
</script>

<style>
/* 基础样式 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.page-container {
  background-color: #1D3557;
  min-height: 100vh;
  overflow-x: hidden;
  position: relative;
  color: #F1FAEE;
  font-family: "Noto Serif SC", serif;
}

/* 星空样式 */
#stars {
  position: fixed;
  inset: 0;
  z-index: 0;
}

.star {
  position: absolute;
  background-color: white;
  border-radius: 50%;
  animation: twinkle 2s infinite alternate;
}

@keyframes twinkle {
  from { opacity: 0.5; }
  to { opacity: 1; }
}

/* 月亮样式 */
.moon {
  position: fixed;
  top: 20px;
  left: 25%;
  width: 128px;
  height: 128px;
  border-radius: 50%;
  background-color: #FFD700;
  box-shadow: 0 0 50px 20px rgba(255, 215, 0, 0.5);
  z-index: 10;
  animation: float 6s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

/* 灯笼样式 */
.lantern-container {
  position: fixed;
  top: 10px;
  right: 25%;
  z-index: 20;
  animation: swing 3s ease-in-out infinite;
  transform-origin: top;
}

@keyframes swing {
  0%, 100% { transform: rotate(-5deg); }
  50% { transform: rotate(5deg); }
}

.lantern-pole {
  width: 2px;
  height: 64px;
  background-color: #8B0000;
  margin: 0 auto;
}

.lantern {
  width: 64px;
  height: 96px;
  background-color: #E63946;
  border-radius: 50%;
  position: relative;
}

.lantern-content {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #FFEFD5;
  font-size: 24px;
}

.lantern-tassel {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 1px;
  height: 24px;
  background-color: #DAA520;
}

/* 主内容样式 */
.content {
  position: relative;
  z-index: 30;
  max-width: 800px;
  margin: 0 auto;
  padding: 80px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

h1 {
  font-size: clamp(2rem, 5vw, 4rem);
  color: #FFD700;
  text-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
  margin-bottom: 24px;
}

.subtitle {
  font-size: clamp(1rem, 2vw, 1.25rem);
  max-width: 600px;
  margin-bottom: 48px;
}

.poem-box {
  background-color: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(4px);
  padding: 24px;
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  max-width: 600px;
  margin-bottom: 48px;
}

.poem {
  color: #F1FAEE;
  font-size: clamp(1.1rem, 3vw, 1.5rem);
  font-style: italic;
}

.poet {
  color: #A8DADC;
  margin-top: 8px;
  text-align: right;
}

button {
  background-color: #E63946;
  color: white;
  font-weight: bold;
  padding: 12px 32px;
  border-radius: 50px;
  border: none;
  cursor: pointer;
  transition: all 0.3s;
}

button:hover {
  transform: scale(1.05);
  background-color: #d62828;
}

.wish-text {
  margin-top: 40px;
  font-size: clamp(1rem, 2vw, 1.25rem);
}

/* 底部样式 */
footer {
  position: relative;
  z-index: 30;
  text-align: center;
  color: rgba(241, 250, 238, 0.7);
  padding: 24px;
  font-size: 14px;
}

/* 烟花容器 */
#fireworks {
  position: fixed;
  inset: 0;
  z-index: 20;
  pointer-events: none;
}
</style>
    