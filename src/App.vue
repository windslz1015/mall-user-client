
  <script setup lang="ts">
  import { ref } from 'vue'

  // 用户输入的数据
  const username = ref('')
  const password = ref('')

  // 页面提示信息
  const message = ref('')

  // 点击登录按钮时执行
  function handleLogin() {
    if (!username.value.trim()) {
      message.value = '请输入用户名'
      return
    }

    if (!password.value) {
      message.value = '请输入密码'
      return
    }

    message.value = '前端表单校验通过，尚未接入真实登录功能'
  }
  </script>

  <template>
    <main class="page">
      <div class="login-box">
        <h1>用户登录</h1>
        <p class="subtitle">欢迎使用电商平台</p>

        <form @submit.prevent="handleLogin">
          <div class="form-item">
            <label for="username">用户名</label>
            <input
              id="username"
              v-model="username"
              type="text"
              placeholder="请输入用户名"
              autocomplete="username"
            />
          </div>

          <div class="form-item">
            <label for="password">密码</label>
            <input
              id="password"
              v-model="password"
              type="password"
              placeholder="请输入密码"
              autocomplete="current-password"
            />
          </div>

          <button type="submit">登录</button>
        </form>

        <p v-if="message" class="message">
          {{ message }}
        </p>

        <p class="register-tip">
          还没有账号？注册页面下一步实现
        </p>
      </div>
    </main>
  </template>

  <style scoped>
  :global(body) {
    margin: 0;
  }

  .page {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: #f3f6fb;
    font-family: Arial, "Microsoft YaHei", sans-serif;
  }

  .login-box {
    width: 360px;
    max-width: calc(100% - 48px);
    padding: 32px;
    box-sizing: border-box;
    background: white;
    border-radius: 12px;
    box-shadow: 0 5px 24px rgba(0, 0, 0, 0.08);
  }

  h1 {
    text-align: center;
    font-size: 26px;
    margin: 0;
  }

  .subtitle {
    text-align: center;
    color: #888;
    font-size: 14px;
    margin: 12px 0 30px;
  }

  .form-item {
    margin-bottom: 20px;
  }

  label {
    display: block;
    margin-bottom: 8px;
    font-size: 14px;
  }

  input {
    width: 100%;
    height: 42px;
    padding: 0 12px;
    box-sizing: border-box;
    border: 1px solid #ddd;
    border-radius: 6px;
    outline: none;
    font-size: 14px;
  }

  input:focus {
    border-color: #409eff;
  }

  button {
    width: 100%;
    height: 42px;
    background: #409eff;
    color: white;
    border: none;
    border-radius: 6px;
    font-size: 16px;
    cursor: pointer;
  }

  button:hover {
    background: #337ecc;
  }

  .message {
    text-align: center;
    font-size: 13px;
    color: #2563eb;
  }

  .register-tip {
    text-align: center;
    margin-top: 22px;
    color: #888;
    font-size: 13px;
  }
  </style>
