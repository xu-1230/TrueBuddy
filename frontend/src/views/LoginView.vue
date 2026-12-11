<script setup>
import { computed, nextTick, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { MoonNight, Sunny, TopRight } from '@element-plus/icons-vue'
import LoginForm from '@/components/LoginForm.vue'
import RegisterForm from '@/components/RegisterForm.vue'
import ForgetPasswordForm from '@/components/ForgetPasswordForm.vue'
import LoginShowcase from '@/components/LoginShowcase.vue'
import { useAppearance } from '@/composables/useAppearance'
import { resolveLoginDestination } from '@/utils/access'
import { resetAdminSession } from '@/views/admin/hooks/useAdminSession'

const route = useRoute()
const router = useRouter()
const { isDark, toggle } = useAppearance()

const FORMS = {
  login: {
    component: LoginForm,
    title: '欢迎回来',
    subtitle: '登录你的教师工作台，继续今天的教学。',
    english: 'WORKSPACE LOGIN',
  },
  register: {
    component: RegisterForm,
    title: '创建教师账号',
    subtitle: '用邮箱注册，开启你的教学工作空间。',
    english: 'CREATE ACCOUNT',
  },
  forgot: {
    component: ForgetPasswordForm,
    title: '找回密码',
    subtitle: '验证注册邮箱后，即可设置新的登录密码。',
    english: 'PASSWORD RESET',
  },
}

const formType = ref(route.name === 'register' ? 'register' : 'login')
const prefillUsername = ref('')
const current = computed(() => FORMS[formType.value])
const formHeading = ref(null)

watch(formType, async () => {
  await nextTick()
  formHeading.value?.focus()
})

function onGoLogin(username) {
  prefillUsername.value = username || ''
  formType.value = 'login'
}

function onLoginSuccess(data) {
  resetAdminSession()
  const target = resolveLoginDestination({
    permissions: Array.isArray(data?.permissions) ? data.permissions : [],
    redirect: route.query.redirect,
  })
  router.replace(target)
}
</script>

<template>
  <div class="login" :class="{ 'login--dark': isDark }">
    <div class="login__shell">
      <header class="masthead">
        <RouterLink to="/guides" class="brand" aria-label="TrueBuddy 教师 AI 助手首页">
          <span class="brand__mark" aria-hidden="true"><i /><i /><i /><i /></span>
          <span class="brand__word">TrueBuddy</span>
          <span class="brand__sub">教师 AI 助手</span>
        </RouterLink>
        <nav class="masthead__tools" aria-label="页面导航">
          <RouterLink to="/guides" class="home-link">
            平台首页 <el-icon><TopRight /></el-icon>
          </RouterLink>
          <button
            type="button"
            class="theme-button"
            role="switch"
            :aria-checked="isDark"
            :aria-label="isDark ? '切换到亮色模式' : '切换到暗色模式'"
            :title="isDark ? '切换到亮色模式' : '切换到暗色模式'"
            @click="toggle"
          >
            <el-icon :size="17"><Sunny v-if="!isDark" /><MoonNight v-else /></el-icon>
          </button>
        </nav>
      </header>

      <main class="workspace">
        <section class="workspace__access" aria-labelledby="auth-title">
          <div class="auth-fields">
            <header class="auth-intro" aria-live="polite">
              <p class="auth-kicker" lang="en">{{ current.english }}</p>
              <h1 id="auth-title" ref="formHeading" tabindex="-1">{{ current.title }}<i aria-hidden="true">.</i></h1>
              <p class="auth-subtitle">{{ current.subtitle }}</p>
            </header>

            <component
              :is="current.component"
              :key="formType"
              v-bind="formType === 'login' ? { initialUsername: prefillUsername, studio: true } : {}"
              @go-forgot="formType = 'forgot'"
              @go-login="onGoLogin"
              @login-success="onLoginSuccess"
            />

            <p v-if="formType === 'login'" class="register-prompt">
              还没有账号？<button type="button" @click="formType = 'register'">立即注册</button>
            </p>
          </div>
        </section>
        <LoginShowcase class="workspace__cover" />
      </main>

      <footer class="colophon"><small>© 2026 TrueBuddy</small></footer>
    </div>
  </div>
</template>

<style scoped>
.login {
  --auth-paper: #faf9f6;
  --auth-surface: #fffefa;
  --auth-ink: #202032;
  --auth-muted: #686775;
  --auth-line: #dcdbe0;
  --auth-accent: #5144a5;
  --auth-button: #50419f;
  --auth-button-hover: #403385;
  --auth-tint: #eeecf1;
  --auth-placeholder: #817e8b;
  --el-color-primary: var(--auth-accent);
  --el-text-color-regular: var(--auth-ink);
  --el-text-color-placeholder: var(--auth-placeholder);
  --el-border-color: var(--auth-line);
  min-height: 100vh;
  min-height: 100dvh;
  background: var(--auth-paper);
  color: var(--auth-ink);
}

.login--dark {
  --auth-paper: #191922;
  --auth-surface: #22222e;
  --auth-ink: #f4f2fa;
  --auth-muted: #b8b5c3;
  --auth-line: #464450;
  --auth-accent: #c7beff;
  --auth-button: #6453b9;
  --auth-button-hover: #715ecb;
  --auth-tint: #302e40;
  --auth-placeholder: #b0acb9;
}

.login__shell {
  width: min(100%, 1680px);
  min-height: 100dvh;
  margin: 0 auto;
  padding: 0 clamp(24px, 3.8vw, 68px);
  display: flex;
  flex-direction: column;
}

.masthead {
  min-height: clamp(72px, 9vh, 94px);
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  border-bottom: 1px solid var(--auth-line);
}

.brand, .masthead__tools, .home-link, .theme-button {
  display: inline-flex;
  align-items: center;
}

.brand, .home-link {
  color: inherit;
  text-decoration: none;
}

.brand { gap: 10px; }

.brand__mark {
  display: inline-flex;
  justify-content: center;
  align-items: flex-end;
  gap: 2px;
  width: 35px;
  height: 35px;
  padding: 8px 6px;
  border-radius: 10px;
  background: var(--auth-button);
}

.brand__mark i {
  width: 4px;
  height: 15px;
  border-radius: 1px;
  background: #fffaf1;
}
.brand__mark i:nth-child(2) { height: 19px; background: #dbd5ff; }
.brand__mark i:nth-child(3) { height: 13px; }
.brand__mark i:last-child { height: 17px; transform: rotate(-12deg); transform-origin: bottom; }

.brand__word {
  font: 700 24px/1.1 'Segoe UI', var(--font-sans);
  letter-spacing: -1.4px;
}

.brand__sub {
  margin-left: 6px;
  padding-left: 15px;
  border-left: 1px solid var(--auth-line);
  font-size: 13px;
  letter-spacing: .035em;
  color: var(--auth-muted);
}

.masthead__tools { gap: 22px; }
.home-link { gap: 6px; font-size: 13px; color: var(--auth-muted); }
.home-link:hover { color: var(--auth-accent); }

.theme-button {
  justify-content: center;
  width: 34px;
  height: 34px;
  border: 1px solid var(--auth-line);
  border-radius: 50%;
  color: var(--auth-ink);
  background: transparent;
  cursor: pointer;
}
.theme-button:hover { background: var(--auth-tint); }

.workspace {
  flex: 1;
  display: grid;
  grid-template-columns: minmax(0, 1.08fr) minmax(0, 1fr);
  grid-template-areas: "cover access";
  margin-block: clamp(20px, 2.8vh, 32px) 0;
}

.workspace__access {
  grid-area: access;
  align-self: center;
  padding: 32px clamp(28px, 5.2vw, 90px);
}

.workspace__cover { grid-area: cover; }

.auth-fields {
  max-width: 402px;
  margin-inline: auto;
}

.auth-intro { margin-bottom: 30px; }

.auth-kicker {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--auth-accent);
  font: 600 10px/1.4 var(--font-mono);
  letter-spacing: .17em;
}
.auth-kicker::before { content: ''; width: 22px; height: 2px; background: currentColor; }

.auth-intro h1 {
  margin: 12px 0 8px;
  color: var(--auth-ink);
  font: 700 clamp(32px, 3vw, 45px)/1.25 var(--font-sans);
  letter-spacing: -.055em;
}
.auth-intro h1 i { color: var(--auth-accent); font: inherit; margin-left: 3px; }
.auth-intro h1:focus { outline: none; }
.auth-subtitle { color: var(--auth-muted); font-size: 14px; line-height: 1.65; }

.auth-fields :deep(.el-form-item) { margin-bottom: 22px; }
.auth-fields :deep(.el-form-item__label) {
  height: auto;
  margin-bottom: 8px;
  padding: 0;
  color: var(--auth-ink);
  font-size: 13px;
  font-weight: 550;
  line-height: 1.45;
}

.auth-fields :deep(.el-input__wrapper) {
  min-height: 47px;
  padding: 0 14px;
  border-radius: 8px;
  background: var(--auth-surface);
  box-shadow: inset 0 0 0 1px var(--auth-line);
}
.auth-fields :deep(.el-input__wrapper:hover) { box-shadow: inset 0 0 0 1px var(--auth-muted); }
.auth-fields :deep(.el-input__wrapper.is-focus) {
  box-shadow: inset 0 0 0 1.5px var(--auth-accent), 0 0 0 3px color-mix(in srgb, var(--auth-accent) 12%, transparent);
}
.auth-fields :deep(.is-error .el-input__wrapper) { box-shadow: inset 0 0 0 1px var(--el-color-danger); }
.auth-fields :deep(.el-input__inner) { color: var(--auth-ink); font-size: 14px; }
.auth-fields :deep(.el-input__inner::placeholder) { color: var(--auth-placeholder); }
.auth-fields :deep(.el-input__icon) { color: var(--auth-placeholder); font-size: 16px; }
.auth-fields :deep(.el-form-item__error) { padding-top: 3px; line-height: 1.25; }
.auth-fields :deep(.code-btn) {
  align-self: stretch;
  height: auto;
  min-height: 47px;
  border-color: var(--auth-line);
  border-radius: 8px;
  color: var(--auth-accent);
  background: var(--auth-tint);
  font-size: 13px;
}
.auth-fields :deep(.code-btn.is-disabled) { color: var(--auth-muted); }
.auth-fields :deep(.code-btn:not(.is-disabled):hover) { border-color: var(--auth-accent); }

.auth-fields :deep(.el-button--primary) {
  --el-button-bg-color: var(--auth-button);
  --el-button-border-color: var(--auth-button);
  --el-button-hover-bg-color: var(--auth-button-hover);
  --el-button-hover-border-color: var(--auth-button-hover);
  --el-button-active-bg-color: var(--auth-button-hover);
  --el-button-active-border-color: var(--auth-button-hover);
  color: #fff;
  min-height: 47px;
  border-radius: 8px;
  font-weight: 600;
  font-size: 15px;
}

.auth-fields :deep(.el-checkbox) {
  --el-checkbox-checked-bg-color: var(--auth-button);
  --el-checkbox-checked-input-border-color: var(--auth-button);
  --el-checkbox-checked-text-color: var(--auth-muted);
  --el-checkbox-input-border: 1px solid var(--auth-line);
}
.auth-fields :deep(.el-checkbox__label) { color: var(--auth-muted); font-size: 13px; }

.register-prompt {
  margin-top: 25px;
  text-align: center;
  font-size: 13px;
  color: var(--auth-muted);
}
.register-prompt button {
  border: 0;
  padding: 5px 3px;
  background: transparent;
  color: var(--auth-accent);
  font-size: inherit;
  font-weight: 600;
  cursor: pointer;
}
.register-prompt button:hover { text-decoration: underline; }
.login :focus-visible { outline: 2px solid var(--auth-accent); outline-offset: 3px; }
.colophon { padding: 15px 0 17px; color: var(--auth-muted); }
.colophon small { font: 11px/1.5 var(--font-sans); letter-spacing: .02em; }

@media (min-width: 1500px) {
  .auth-fields { max-width: 440px; }
}

@media (max-width: 900px) {
  .workspace { grid-template-columns: minmax(0, .95fr) minmax(0, 1fr); }
  .workspace__access { padding-inline: 24px 8px; }
}

@media (max-width: 700px) {
  .login__shell { padding-inline: clamp(16px, 5.5vw, 32px); }
  .masthead { min-height: 67px; }
  .brand { gap: 8px; }
  .brand__mark { width: 31px; height: 31px; padding: 6px; }
  .brand__word { font-size: 21px; }
  .brand__sub { font-size: 11px; margin-left: 0; padding-left: 8px; }
  .masthead__tools { gap: 12px; }
  .home-link { font-size: 12px; }
  .workspace { display: flex; flex-direction: column; gap: 28px; margin-top: 0; }
  .workspace__access { order: -1; width: 100%; padding: 36px 0 8px; }
  .auth-intro { margin-bottom: 24px; }
  .auth-fields :deep(.el-input__inner) { font-size: 16px; }
  .colophon { text-align: center; }
}
@media (max-width: 370px) {
  .brand__sub { display: none; }
}
</style>
