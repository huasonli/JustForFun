<template>
  <div class="login-page">
    <div class="login-card">
      <h1>登录</h1>
      <form @submit.prevent="handleSubmit">
        <div class="field">
          <label for="username">用户名</label>
          <input id="username" v-model="username" type="text" placeholder="请输入用户名" required />
        </div>
        <div class="field">
          <label for="password">密码</label>
          <input id="password" v-model="password" type="password" placeholder="请输入密码" required />
        </div>
        <button type="submit">登录</button>
      </form>
      <p class="hint">示例用户名：<strong>user</strong>，密码：<strong>123456</strong></p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const username = ref('')
const password = ref('')

const handleSubmit = () => {
  if (!username.value || !password.value) {
    alert('请填写用户名和密码。')
    return
  }

  // 简单示例登录逻辑
  if (username.value === 'user' && password.value === '123456') {
    alert('登录成功！')
  } else {
    alert('用户名或密码错误。')
  }
}
</script>

<style scoped>
.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #5b8def 0%, #2d5ac9 100%);
  color: #333;
}

.login-card {
  width: 100%;
  max-width: 360px;
  padding: 32px;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.96);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.12);
}

.login-card h1 {
  margin-bottom: 24px;
  font-size: 28px;
  text-align: center;
  color: #1f3a82;
}

.field {
  margin-bottom: 18px;
}

.field label {
  display: block;
  margin-bottom: 8px;
  font-size: 14px;
  color: #4a4a4a;
}

.field input {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid #d8dfea;
  border-radius: 10px;
  font-size: 14px;
  outline: none;
  transition: border-color 0.2s ease;
}

.field input:focus {
  border-color: #5b8def;
  box-shadow: 0 0 0 4px rgba(91, 141, 239, 0.12);
}

button {
  width: 100%;
  padding: 12px 16px;
  border: none;
  border-radius: 10px;
  background: #4066f4;
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: transform 0.2s ease, background 0.2s ease;
}

button:hover {
  background: #2f52d1;
  transform: translateY(-1px);
}

.hint {
  margin-top: 18px;
  font-size: 13px;
  color: #6b7280;
  text-align: center;
}
</style>
