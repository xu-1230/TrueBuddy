<script setup>
import { reactive, ref } from 'vue'
import { ElMessage } from 'element-plus'
import { Back, Key, Lock, Message, Right } from '@element-plus/icons-vue'
import { resetPassword, sendCode as sendEmailCode } from '@/api/auth'
import { useCodeCooldown } from '@/composables/useCodeCooldown'

const emit = defineEmits(['go-login'])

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
  password: [{ required: true, message: '请设置新密码', trigger: 'blur' }],
  confirm: [
    { required: true, message: '请再次输入新密码', trigger: 'blur' },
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
  // 邮箱没填对时不进入冷却，避免白白等一分钟
  const emailValid = await formRef.value
    .validateField('email')
    .then(() => true)
    .catch(() => false)
  if (!emailValid) return
  if (sendingCode.value || running.value) return

  sendingCode.value = true
  try {
    await sendEmailCode(form.email.trim(), 'reset')
    start()
    ElMessage.success('验证码已发送，请注意查收')
  } catch (error) {
    ElMessage.error(error?.message || '验证码发送失败，请稍后重试')
  } finally {
    sendingCode.value = false
  }
}

async function submit() {
  if (submitting.value) return
  const valid = await formRef.value.validate().catch(() => false)
  if (!valid || submitting.value) return

  submitting.value = true
  try {
    const data = await resetPassword({
      email: form.email.trim(),
      code: form.code.trim(),
      password: form.password,
    })
    ElMessage.success('密码重置成功，请用新密码登录')
    emit('go-login', data?.email || '')
  } catch (error) {
    ElMessage.error(error?.message || '密码重置失败，请稍后重试')
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <el-form
    ref="formRef"
    :model="form"
    :rules="rules"
    label-position="top"
    hide-required-asterisk
    size="large"
    @submit.prevent="submit"
  >
    <el-form-item label="邮箱" prop="email">
      <el-input
        v-model="form.email"
        placeholder="注册时填写的邮箱"
        autocomplete="email"
        inputmode="email"
        :prefix-icon="Message"
      />
    </el-form-item>
    <el-form-item label="验证码" prop="code">
      <div class="code-row">
        <el-input
          v-model="form.code"
          placeholder="6 位数字"
          autocomplete="one-time-code"
          inputmode="numeric"
          :prefix-icon="Key"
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
    <el-form-item label="新密码" prop="password">
      <el-input
        v-model="form.password"
        type="password"
        placeholder="设置新密码"
        autocomplete="new-password"
        show-password
        :prefix-icon="Lock"
      />
    </el-form-item>
    <el-form-item label="确认新密码" prop="confirm">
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
      <span>重置密码</span>
      <el-icon class="submit-arrow" aria-hidden="true"><Right /></el-icon>
    </el-button>
    <p class="auth-return">
      <button type="button" @click="emit('go-login')">
        <el-icon aria-hidden="true"><Back /></el-icon>
        返回登录
      </button>
    </p>
  </el-form>
</template>

<style scoped>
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

.submit-arrow {
  margin-inline-start: 9px;
  font-size: 17px;
}

.auth-return {
  text-align: center;
  margin: 20px 0 0;
}

.auth-return button {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 0;
  border: 0;
  background: none;
  color: var(--auth-accent);
  font-family: inherit;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
}

.auth-return button:hover {
  text-decoration: underline;
  text-underline-offset: 3px;
}

@media (max-width: 340px) {
  .code-row {
    flex-wrap: wrap;
  }

  .code-btn {
    flex: 1 1 100%;
    min-height: var(--tb-control-lg);
  }
}

</style>
