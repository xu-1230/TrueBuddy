<script setup>
import { reactive, ref } from 'vue'
import { ElMessage } from 'element-plus'
import { Key, Lock, Message, Right } from '@element-plus/icons-vue'
import { register, sendCode as sendEmailCode } from '@/api/auth'
import { setRefreshToken, setToken } from '@/utils/auth'
import { useCodeCooldown } from '@/composables/useCodeCooldown'

const emit = defineEmits(['login-success', 'go-login'])

const formRef = ref()
const submitting = ref(false)
const sendingCode = ref(false)
const form = reactive({ email: '', code: '', password: '', confirm: '' })
const rules = {
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '邮箱格式不正确', trigger: 'blur' },
  ],
  code: [{ required: true, message: '请输入验证码', trigger: 'blur' }],
  password: [{ required: true, message: '请设置密码', trigger: 'blur' }],
  confirm: [
    { required: true, message: '请再次输入密码', trigger: 'blur' },
    {
      validator: (_rule, value, callback) => {
        if (value !== form.password) {
          callback(new Error('两次输入的密码不一致'))
        } else {
          callback()
        }
      },
      trigger: 'blur',
    },
  ],
}
const { left, running, start } = useCodeCooldown()

async function handleSendCode() {
  if (sendingCode.value || running.value) return
  // 邮箱没填对时不发请求，也不进入冷却
  const emailValid = await formRef.value
    .validateField('email')
    .then(() => true)
    .catch(() => false)
  if (!emailValid) return

  sendingCode.value = true
  try {
    await sendEmailCode(form.email.trim(), 'register')
    start()
    ElMessage.success('验证码已发送，请注意查收')
  } catch (error) {
    ElMessage.error(error?.message || '验证码发送失败，请稍后重试')
  } finally {
    sendingCode.value = false
  }
}

function normalizeCode() {
  form.code = form.code.replace(/\D/g, '').slice(0, 6)
}

async function submit() {
  if (submitting.value) return
  const valid = await formRef.value.validate().catch(() => false)
  if (!valid || submitting.value) return

  submitting.value = true
  try {
    const data = await register({
      email: form.email.trim(),
      password: form.password,
      code: form.code.trim(),
    })
    if (data?.accessToken) {
      setToken(data.accessToken)
      setRefreshToken(data.refreshToken)
    }
    ElMessage.success('注册成功')
    emit('login-success', data)
  } catch (error) {
    ElMessage.error(error?.message || '注册失败，请稍后重试')
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <div class="register-form">
    <el-form
      ref="formRef"
      :model="form"
      :rules="rules"
      label-position="top"
      hide-required-asterisk
      size="large"
      @submit.prevent="submit"
    >
      <!-- 单列布局与登录表单同宽同距：字段间距、input 尺寸全部沿用 LoginView 的统一规则 -->
      <el-form-item label="邮箱" prop="email">
        <el-input
          v-model="form.email"
          placeholder="name@example.com"
          maxlength="50"
          autocomplete="email"
          inputmode="email"
          :prefix-icon="Message"
        />
      </el-form-item>

      <el-form-item label="邮箱验证码" prop="code">
        <div class="code-row">
          <el-input
            v-model="form.code"
            placeholder="6 位数字"
            maxlength="6"
            inputmode="numeric"
            autocomplete="one-time-code"
            :prefix-icon="Key"
            @input="normalizeCode"
          />
          <el-button
            class="code-btn"
            :disabled="running"
            :loading="sendingCode"
            @click="handleSendCode"
          >
            {{ running ? `${left}s 后重发` : '获取验证码' }}
          </el-button>
        </div>
      </el-form-item>

      <el-form-item label="密码" prop="password">
        <el-input
          v-model="form.password"
          type="password"
          placeholder="设置登录密码"
          autocomplete="new-password"
          show-password
          :prefix-icon="Lock"
        />
      </el-form-item>

      <el-form-item label="确认密码" prop="confirm">
        <el-input
          v-model="form.confirm"
          type="password"
          placeholder="再输入一次"
          autocomplete="new-password"
          show-password
          :prefix-icon="Lock"
        />
      </el-form-item>

      <el-button
        type="primary"
        class="submit-btn"
        size="large"
        :loading="submitting"
        native-type="submit"
      >
        <span>创建账号</span>
        <el-icon class="submit-btn__icon" aria-hidden="true"><Right /></el-icon>
      </el-button>

      <p class="auth-return">
        已有账号？
        <button type="button" @click="emit('go-login')">立即登录</button>
      </p>
    </el-form>
  </div>
</template>

<style scoped>
.register-form {
  width: 100%;
}

.code-row {
  display: flex;
  gap: 8px;
  width: 100%;
}

.code-row .el-input {
  flex: 1;
  min-width: 0;
}

.code-btn {
  flex: 0 0 auto;
  min-width: 112px;
}

.submit-btn {
  width: 100%;
}

.submit-btn__icon {
  margin-inline-start: 9px;
  font-size: 17px;
}

.auth-return {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  margin: 20px 0 0;
  color: var(--auth-muted);
  font-size: 13px;
}

.auth-return button {
  padding: 6px 0;
  border: 0;
  background: none;
  color: var(--auth-accent);
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}

.auth-return button:hover {
  text-decoration: underline;
  text-underline-offset: 3px;
}

@media (max-width: 340px) {
  .register-form .code-row {
    flex-wrap: wrap;
  }

  .register-form .code-btn {
    flex: 1 1 100%;
  }
}

</style>
