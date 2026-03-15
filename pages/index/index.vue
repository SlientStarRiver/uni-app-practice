<template>
  <scroll-view class="page" scroll-y>
    <view class="hero">
      <text class="eyebrow">UNI-APP START HERE</text>
      <text class="title">开始写第一个实战页面</text>
      <text class="subtitle">
        你已经学完页面基础、生命周期与跳转、高频内置组件，当前阶段最适合开始写登录页这种完整页面。
      </text>
      <view class="hero-actions">
        <view class="primary-btn" @click="goStudyTab">
          <text class="primary-btn-text">进入学习导航</text>
        </view>
        <view class="ghost-btn" @click="openTopic('uniui-practice')">
          <text class="ghost-btn-text">进入uni-ui组件库</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">已学会</text>
      <view class="done-row">
        <text v-for="item in completedTopics" :key="item" class="done-tag">{{
          item
        }}</text>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">你现在最该学什么</text>
      <view
        v-for="item in focusList"
        :key="item.title"
        class="focus-card"
        @click="openTopic(item.id)"
      >
        <view class="focus-head">
          <text
            class="focus-badge"
            :class="item.done ? 'focus-badge-done' : ''"
            >{{ item.badge }}</text
          >
          <text class="focus-title">{{ item.title }}</text>
        </view>
        <text class="focus-desc">{{ item.description }}</text>
        <text class="focus-link">点击查看学习内容</text>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">推荐学习顺序</text>
      <view
        v-for="(step, index) in plan"
        :key="step.title"
        class="step-row"
        @click="openTopic(step.id)"
      >
        <text class="step-index">0{{ index + 1 }}</text>
        <view class="step-main">
          <text class="step-title">{{ step.title }}</text>
          <text class="step-desc">{{ step.desc }}</text>
        </view>
      </view>
    </view>
  </scroll-view>
</template>

<script setup>
const completedTopics = [
  "Vue 语法基础",
  "uni-app 页面基础",
  "生命周期与页面跳转",
  "高频内置组件",
];

const focusList = [
  {
    id: "page-basic",
    badge: "已学会",
    title: "页面基础与 pages.json",
    description: "你已经掌握了页面注册、导航栏配置、tabBar 和页面结构。",
    done: true,
  },
  {
    id: "lifecycle-route",
    badge: "已学会",
    title: "生命周期与页面跳转",
    description:
      "你已经掌握了 onLoad、onShow、navigateTo、switchTab、navigateBack。",
    done: true,
  },
  {
    id: "component-practice",
    badge: "已学会",
    title: "用内置组件做页面",
    description:
      "你已经练过 view、text、button、input、image、picker、switch、checkbox。",
    done: true,
  },
  {
    id: "login-practice",
    badge: "已学会",
    title: "登录页实战",
    description: "你已经掌握了表单验证、加载状态、错误提示和用户体验优化。",
    done: true,
  },
  {
    id: "list-practice",
    badge: "已学会",
    title: "列表页练习",
    description: "你已经掌握了数据渲染、卡片布局、下拉刷新和上拉加载更多功能。",
    done: true,
  },
  {
    id: "detail-practice",
    badge: "已学会",
    title: "详情页练习",
    description: "你已经掌握了页面跳转传参、数据接收和详情页展示功能。",
    done: true,
  },
  {
    id: "request-practice",
    badge: "已学会",
    title: "网络请求练习",
    description: "你已经掌握了 uni.request API、接口封装、错误处理和最佳实践。",
    done: true,
  },
  {
    id: "storage-practice",
    badge: "已学会",
    title: "本地缓存练习",
    description: "你已经掌握了数据存储、读取、删除操作和缓存管理最佳实践。",
    done: true,
  },
  {
    id: "uniui-practice",
    badge: "当前阶段",
    title: "uni-ui组件库",
    description: "学习uni-ui组件库的安装配置和常用组件使用，提升开发效率。",
    done: false,
  },
];

const plan = [
  {
    id: "page-basic",
    title: "先学页面基础",
    desc: "为什么页面要先在 pages.json 注册、tabBar 页面有什么限制。",
  },
  {
    id: "lifecycle-route",
    title: "再学生命周期和跳转",
    desc: "把 onLoad、onShow、navigateTo、switchTab 串到一个练习页面里。",
  },
  {
    id: "component-practice",
    title: "完成高频组件练习",
    desc: "你已经把常用组件练过一遍，下一步开始写完整页面。",
  },
  {
    id: "login-practice",
    title: "先做登录页实战",
    desc: "先把输入、按钮、简单校验做扎实，再继续做列表页和详情页。",
  },
  {
    id: "list-practice",
    title: "列表页练习",
    desc: "学习数据渲染、卡片布局、下拉刷新和上拉加载更多功能。",
  },
  {
    id: "detail-practice",
    title: "详情页练习",
    desc: "结合页面跳转和参数接收，把列表页和详情页串起来。",
  },
  {
    id: "uni-ui",
    title: "最后再上 uni-ui",
    desc: "先会原生流程，再用现成组件提效，你会更清楚它为什么好用。",
  },
];

const goStudyTab = () => {
  uni.switchTab({
    url: "/pages/study/study",
  });
};

const openTopic = (id) => {
  if (id === "component-practice") {
    uni.navigateTo({
      url: "/pages/component-practice/index",
    });
    return;
  }

  if (id === "login-practice") {
    uni.navigateTo({
      url: "/pages/login-practice/index",
    });
    return;
  }

  if (id === "list-practice") {
    uni.navigateTo({
      url: "/pages/list-practice/index",
    });
    return;
  }

  if (id === "detail-practice") {
    uni.navigateTo({
      url: "/pages/detail-practice/index?id=1",
    });
    return;
  }

  if (id === "request-practice") {
    uni.navigateTo({
      url: "/pages/request-practice/index",
    });
    return;
  }

  if (id === "storage-practice") {
    uni.navigateTo({
      url: "/pages/storage-practice/index",
    });
    return;
  }

  if (id === "uniui-practice") {
    uni.navigateTo({
      url: "/pages/uniui-practice/index",
    });
    return;
  }

  uni.navigateTo({
    url: `/pages/lesson/detail?id=${id}`,
  });
};
</script>

<style lang="scss" scoped>
.page {
  box-sizing: border-box;
  min-height: 100vh;
  padding: 32rpx 24rpx 48rpx;
  background: linear-gradient(180deg, #f4efe6 0%, #f4f7fb 55%, #edf3f8 100%);
}

.hero,
.panel {
  border-radius: 28rpx;
  box-shadow: 0 16rpx 36rpx rgba(24, 45, 64, 0.09);
}

.hero {
  padding: 32rpx;
  background: linear-gradient(135deg, #18384e 0%, #2c6772 100%);
}

.eyebrow,
.title,
.subtitle,
.panel-title,
.focus-title,
.focus-desc,
.focus-link,
.step-title,
.step-desc,
.step-index,
.primary-btn-text,
.ghost-btn-text {
  display: block;
}

.eyebrow {
  font-size: 22rpx;
  letter-spacing: 3rpx;
  color: rgba(255, 248, 234, 0.8);
}

.title {
  margin-top: 16rpx;
  font-size: 42rpx;
  font-weight: 700;
  line-height: 1.35;
  color: #fff8ea;
}

.subtitle {
  margin-top: 18rpx;
  font-size: 26rpx;
  line-height: 1.75;
  color: rgba(255, 248, 234, 0.9);
}

.hero-actions {
  display: flex;
  margin-top: 28rpx;
  gap: 16rpx;
}

.primary-btn,
.ghost-btn {
  flex: 1;
  padding: 22rpx 12rpx;
  border-radius: 20rpx;
  text-align: center;
}

.primary-btn {
  background: #fff1c7;
}

.ghost-btn {
  border: 2rpx solid rgba(255, 248, 234, 0.35);
  background: rgba(255, 255, 255, 0.08);
}

.primary-btn-text {
  font-size: 28rpx;
  font-weight: 700;
  color: #18384e;
}

.ghost-btn-text {
  font-size: 28rpx;
  font-weight: 700;
  color: #fff8ea;
}

.panel {
  margin-top: 24rpx;
  padding: 28rpx;
  background: rgba(255, 255, 255, 0.94);
}

.panel-title {
  margin-bottom: 20rpx;
  font-size: 32rpx;
  font-weight: 700;
  color: #19324a;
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

.focus-card,
.step-row {
  border-radius: 22rpx;
  background: #f8fafc;
  border: 2rpx solid #e2e8f0;
}

.focus-card {
  padding: 24rpx;
}

.focus-card + .focus-card,
.step-row + .step-row {
  margin-top: 18rpx;
}

.focus-head {
  display: flex;
  align-items: center;
  gap: 14rpx;
}

.focus-badge {
  padding: 8rpx 16rpx;
  border-radius: 999rpx;
  font-size: 20rpx;
  color: #214f63;
  background: #dff0f3;
}

.focus-badge-done {
  color: #2b6c4d;
  background: #e8f6ec;
}

.focus-title {
  font-size: 30rpx;
  font-weight: 700;
  color: #213547;
}

.focus-desc {
  margin-top: 14rpx;
  font-size: 25rpx;
  line-height: 1.7;
  color: #55667b;
}

.focus-link {
  margin-top: 16rpx;
  font-size: 24rpx;
  font-weight: 700;
  color: #2c6772;
}

.step-row {
  display: flex;
  align-items: flex-start;
  padding: 22rpx;
}

.step-index {
  width: 72rpx;
  height: 72rpx;
  border-radius: 20rpx;
  text-align: center;
  line-height: 72rpx;
  font-size: 26rpx;
  font-weight: 700;
  color: #134252;
  background: #d8ecf1;
}

.step-main {
  flex: 1;
  margin-left: 18rpx;
}

.step-title {
  font-size: 28rpx;
  font-weight: 700;
  color: #213547;
}

.step-desc {
  margin-top: 8rpx;
  font-size: 24rpx;
  line-height: 1.75;
  color: #55667b;
}
</style>
