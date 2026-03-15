<template>
  <scroll-view class="page" scroll-y>
    <view class="hero">
      <text class="eyebrow">PAGE PRACTICE 01</text>
      <text class="title">登录页练习</text>
      <text class="subtitle"
        >这个页面把你前面学过的组件、事件、双向绑定和按钮交互真正串起来。</text
      >
    </view>

    <view class="panel">
      <text class="panel-title">你已经掌握</text>
      <view class="done-row">
        <text v-for="item in completedTopics" :key="item" class="done-tag">{{
          item
        }}</text>
      </view>
    </view>

    <view class="panel form-panel">
      <text class="panel-title">登录表单</text>

      <view class="field-block">
        <text class="field-label">手机号</text>
        <input
          v-model="form.phone"
          class="input"
          type="number"
          maxlength="11"
          placeholder="请输入手机号"
        />
      </view>

      <view class="field-block">
        <text class="field-label">密码</text>
        <input
          v-model="form.password"
          class="input"
          :password="!showPassword"
          placeholder="请输入密码"
        />
      </view>

      <view class="field-row">
        <label class="switch-row">
          <switch
            :checked="showPassword"
            color="#2d6a73"
            @change="handlePasswordSwitch"
          />
          <text class="switch-text">显示密码</text>
        </label>
        <label class="switch-row">
          <checkbox
            :checked="rememberMe"
            @click="toggleRemember"
            color="#2d6a73"
          />
          <text class="switch-text">记住我</text>
        </label>
      </view>

      <button
        class="submit-btn"
        :loading="isLoading"
        :disabled="isLoading"
        @click="handleLogin"
      >
        {{ isLoading ? "登录中..." : "立即登录" }}
      </button>
      <button class="fill-btn" plain @click="fillDemo">填充测试账号</button>

      <view class="result-box">
        <text class="result-title">当前状态</text>
        <text class="result-text">手机号：{{ form.phone || "未填写" }}</text>
        <text class="result-text">密码长度：{{ form.password.length }}</text>
        <text class="result-text"
          >显示密码：{{ showPassword ? "是" : "否" }}</text
        >
        <text class="result-text">记住我：{{ rememberMe ? "是" : "否" }}</text>
        <text class="result-text status-text">{{ statusText }}</text>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">这个页面练到了什么</text>
      <view v-for="item in skills" :key="item" class="skill-item">
        <text class="skill-dot"></text>
        <text class="skill-text">{{ item }}</text>
      </view>
    </view>
  </scroll-view>
</template>

<script setup>
import { computed, reactive, ref } from "vue";

const completedTopics = [
  "Vue 语法基础",
  "uni-app 页面基础",
  "生命周期与页面跳转",
  "高频内置组件",
];

const form = reactive({
  phone: "",
  password: "",
});

const showPassword = ref(false);
const rememberMe = ref(false);
const isLoading = ref(false);
const loginStatus = ref("请先输入手机号和密码");

const skills = [
  "input + v-model 做表单输入绑定",
  "button 处理点击事件和交互反馈",
  "switch 与 checkbox 控制页面状态",
  "computed 根据表单内容生成状态文案",
  "表单验证与错误提示",
  "加载状态与用户体验优化",
];

const statusText = computed(() => loginStatus.value);

const validatePhone = (phone) => {
  if (!phone) {
    return "请输入手机号";
  }
  if (!/^1[3-9]\d{9}$/.test(phone)) {
    return "手机号格式不正确";
  }
  return "";
};

const validatePassword = (password) => {
  if (!password) {
    return "请输入密码";
  }
  if (password.length < 6) {
    return "密码长度不能少于6位";
  }
  return "";
};

const handlePasswordSwitch = (event) => {
  showPassword.value = event.detail.value;
};

const toggleRemember = () => {
  rememberMe.value = !rememberMe.value;
};

const fillDemo = () => {
  form.phone = "13800138000";
  form.password = "123456";
  showPassword.value = false;
  rememberMe.value = true;
  loginStatus.value = "已填充测试账号，可以直接点登录";
};

const showToast = (title, icon = "none") => {
  uni.showToast({
    title,
    icon,
    duration: 2000,
  });
};

const handleLogin = async () => {
  if (isLoading.value) {
    return;
  }

  const phoneError = validatePhone(form.phone);
  if (phoneError) {
    showToast(phoneError);
    loginStatus.value = phoneError;
    return;
  }

  const passwordError = validatePassword(form.password);
  if (passwordError) {
    showToast(passwordError);
    loginStatus.value = passwordError;
    return;
  }

  isLoading.value = true;
  loginStatus.value = "正在登录中...";

  try {
    await new Promise((resolve) => setTimeout(resolve, 1500));

    if (rememberMe.value) {
      uni.setStorageSync("userPhone", form.phone);
      loginStatus.value = "登录成功，已记住账号";
    } else {
      loginStatus.value = "登录成功";
    }

    showToast("登录成功", "success");

    setTimeout(() => {
      uni.navigateTo({
        url: "/pages/list-practice/index",
      });
    }, 1000);
  } catch (error) {
    loginStatus.value = "登录失败，请重试";
    showToast("登录失败，请重试");
  } finally {
    isLoading.value = false;
  }
};
</script>

<style lang="scss" scoped>
.page {
  box-sizing: border-box;
  min-height: 100vh;
  padding: 32rpx 24rpx 48rpx;
  background: linear-gradient(180deg, #f6efe4 0%, #f4f7fb 54%, #edf4fa 100%);
}

.hero,
.panel {
  border-radius: 28rpx;
}

.hero {
  padding: 32rpx;
  background: linear-gradient(135deg, #1f384d 0%, #356e72 100%);
  box-shadow: 0 16rpx 34rpx rgba(24, 45, 64, 0.12);
}

.eyebrow,
.title,
.subtitle,
.panel-title,
.field-label,
.switch-text,
.result-title,
.result-text,
.skill-text {
  display: block;
}

.eyebrow {
  font-size: 22rpx;
  letter-spacing: 3rpx;
  color: rgba(255, 248, 234, 0.82);
}

.title {
  margin-top: 14rpx;
  font-size: 42rpx;
  font-weight: 700;
  color: #fff8ea;
}

.subtitle {
  margin-top: 16rpx;
  font-size: 26rpx;
  line-height: 1.75;
  color: rgba(255, 248, 234, 0.92);
}

.panel {
  margin-top: 24rpx;
  padding: 28rpx;
  background: rgba(255, 255, 255, 0.95);
  box-shadow: 0 12rpx 30rpx rgba(24, 45, 64, 0.08);
}

.panel-title {
  margin-bottom: 18rpx;
  font-size: 32rpx;
  font-weight: 700;
  color: #1d3649;
}

.done-row {
  display: flex;
  flex-wrap: wrap;
  gap: 14rpx;
}

.done-tag {
  padding: 12rpx 20rpx;
  border-radius: 999rpx;
  font-size: 24rpx;
  font-weight: 700;
  color: #27563f;
  background: #e8f6ec;
}

.field-block + .field-block,
.field-row,
.submit-btn,
.fill-btn,
.result-box {
  margin-top: 20rpx;
}

.field-label {
  margin-bottom: 12rpx;
  font-size: 26rpx;
  font-weight: 700;
  color: #243b4f;
}

.input {
  padding: 20rpx 22rpx;
  border-radius: 18rpx;
  background: #f8fafc;
  border: 2rpx solid #dbe4ee;
  font-size: 26rpx;
  color: #334155;
}

.field-row {
  display: flex;
  justify-content: space-between;
  gap: 16rpx;
}

.switch-row {
  display: flex;
  align-items: center;
  flex: 1;
  padding: 18rpx 20rpx;
  border-radius: 18rpx;
  background: #f8fafc;
  border: 2rpx solid #dbe4ee;
}

.switch-text {
  margin-left: 12rpx;
  font-size: 24rpx;
  color: #445468;
}

.submit-btn {
  background: #18384e;
  color: #fff8ea;
  border-radius: 18rpx;
}

.submit-btn[disabled] {
  opacity: 0.6;
}

.fill-btn {
  border-radius: 18rpx;
  color: #1f4b55;
  border-color: #aac6cf;
}

.result-box {
  padding: 22rpx;
  border-radius: 20rpx;
  background: #f7fafc;
  border: 2rpx dashed #d5e1ea;
}

.result-title {
  font-size: 26rpx;
  font-weight: 700;
  color: #1d3649;
}

.result-text {
  margin-top: 10rpx;
  font-size: 24rpx;
  line-height: 1.7;
  color: #55667b;
}

.status-text {
  font-weight: 700;
  color: #1f4b55;
}

.skill-item {
  display: flex;
  align-items: flex-start;
}

.skill-item + .skill-item {
  margin-top: 16rpx;
}

.skill-dot {
  width: 14rpx;
  height: 14rpx;
  margin-top: 12rpx;
  border-radius: 50%;
  background: #2d6a73;
}

.skill-text {
  flex: 1;
  margin-left: 16rpx;
  font-size: 25rpx;
  line-height: 1.75;
  color: #445468;
}
</style>
