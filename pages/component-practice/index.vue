<template>
  <scroll-view class="page" scroll-y>
    <view class="hero">
      <text class="eyebrow">HIGH-FREQUENCY COMPONENTS</text>
      <text class="title">高频内置组件练习页</text>
      <text class="subtitle"
        >这一页把你下一阶段最常用的组件放到一起，边看边改最适合练手。</text
      >
    </view>

    <view class="panel">
      <text class="panel-title">你已经学会的内容</text>
      <view class="learned-grid">
        <view v-for="item in learnedTopics" :key="item" class="learned-card">
          <text class="learned-mark">已学会</text>
          <text class="learned-text">{{ item }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">练习 1：输入框与按钮</text>
      <view class="field-block">
        <text class="field-label">昵称</text>
        <input
          v-model="form.nickname"
          class="input"
          placeholder="请输入昵称"
          disabled
        />
      </view>
      <view class="field-block">
        <text class="field-label">学习目标</text>
        <input
          v-model="form.goal"
          class="input"
          placeholder="比如：独立写出登录页"
        />
      </view>
      <view class="button-row">
        <button class="mini-btn" size="mini" @click="fillDemo">填充示例</button>
        <button class="mini-btn accent" size="mini" @click="resetForm">
          清空
        </button>
      </view>
      <view class="result-box">
        <text class="result-title">当前输入结果</text>
        <text class="result-text">昵称：{{ form.nickname || "还没填写" }}</text>
        <text class="result-text">目标：{{ form.goal || "还没填写" }}</text>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">练习 2：选择器、开关、复选框</text>
      <view class="field-block">
        <text class="field-label">当前练习模块</text>
        <picker :range="moduleOptions" @change="handleModuleChange" value="0">
          <view class="picker-box">{{ moduleOptions[moduleIndex] }}</view>
        </picker>
      </view>
      <view class="field-inline">
        <text class="field-label">今天继续练习</text>
        <switch
          :checked="studyToday"
          color="#2d6a73"
          @change="handleSwitchChange"
        />
      </view>
      <view class="field-block">
        <text class="field-label">本页练习组件</text>
        <checkbox-group @change="handleCheckboxChange">
          <label
            v-for="item in componentOptions"
            :key="item"
            class="checkbox-item"
          >
            <checkbox
              :value="item"
              :checked="selectedComponents.includes(item)"
              color="#2d6a73"
            />
            <text class="checkbox-text">{{ item }}</text>
          </label>
        </checkbox-group>
      </view>
      <view class="result-box">
        <text class="result-text"
          >当前模块：{{ moduleOptions[moduleIndex] }}</text
        >
        <text class="result-text"
          >继续练习：{{ studyToday ? "是" : "否" }}</text
        >
        <text class="result-text">已勾选：{{ selectedText }}</text>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">练习 3：图片与滚动区域</text>
      <image class="cover" src="/static/logo.png" mode="aspectFit" />
      <scroll-view class="inner-scroll" scroll-y>
        <view v-for="task in taskList" :key="task.title" class="task-card">
          <text class="task-title">{{ task.title }}</text>
          <text class="task-desc">{{ task.desc }}</text>
        </view>
      </scroll-view>
    </view>

    <view class="panel">
      <text class="panel-title">下一步建议</text>
      <view v-for="tip in nextTips" :key="tip" class="tip-item">
        <text class="tip-dot"></text>
        <text class="tip-text">{{ tip }}</text>
      </view>
    </view>

    <view class="panel">
      <button class="next-btn" @click="goListPractice">进入列表页练习</button>
    </view>
  </scroll-view>
</template>

<script setup>
import { computed, reactive, ref } from "vue";

const learnedTopics = [
  "Vue 语法基础",
  "uni-app 页面基础",
  "生命周期与页面跳转",
];

const form = reactive({
  nickname: "",
  goal: "",
});

const moduleOptions = ["暂未选择", "登录页", "列表页", "详情页", "表单页"];
const moduleIndex = ref(0);
const studyToday = ref(true);
const componentOptions = [
  "view",
  "text",
  "button",
  "input",
  "image",
  "picker",
  "switch",
  "checkbox",
];
const selectedComponents = ref(["view", "text", "button", "input"]);

const taskList = [
  {
    title: "登录页练习",
    desc: "把 input、button、v-model 组合起来，做一个最小登录表单。",
  },
  {
    title: "列表页练习",
    desc: "用 view、text、image、v-for 渲染一组卡片数据。",
  },
  {
    title: "详情页练习",
    desc: "结合页面跳转和参数接收，把列表页和详情页串起来。",
  },
  {
    title: "表单页练习",
    desc: "用 picker、switch、checkbox 做一个简单信息填写页。",
  },
];

const nextTips = [
  "先把这一页上的每个组件改一遍，再开始做完整页面。",
  "优先做登录页、列表页、详情页这 3 个经典练习。",
  "等你能熟练写这些页面，再继续学 uni.request 和本地缓存。",
];

const selectedText = computed(() => {
  return selectedComponents.value.length
    ? selectedComponents.value.join(" / ")
    : "暂未选择";
});

const fillDemo = () => {
  form.nickname = "uni-app 新手";
  form.goal = "这一周写完登录页和列表页";
};

const resetForm = () => {
  form.nickname = "";
  form.goal = "";
};

const handleModuleChange = (event) => {
  moduleIndex.value = Number(event.detail.value);
};

const handleSwitchChange = (event) => {
  studyToday.value = event.detail.value;
};

const handleCheckboxChange = (event) => {
  selectedComponents.value = event.detail.value;
};

const goListPractice = () => {
  uni.navigateTo({
    url: "/pages/list-practice/index",
  });
};
</script>

<style lang="scss" scoped>
.page {
  box-sizing: border-box;
  min-height: 100vh;
  padding: 32rpx 24rpx 48rpx;
  background: linear-gradient(180deg, #f7efe5 0%, #f3f7fb 50%, #edf4fa 100%);
}

.hero,
.panel {
  border-radius: 28rpx;
}

.hero {
  padding: 32rpx;
  background: linear-gradient(135deg, #23384a 0%, #4c7e73 100%);
  box-shadow: 0 16rpx 34rpx rgba(24, 45, 64, 0.12);
}

.eyebrow,
.title,
.subtitle,
.panel-title,
.learned-mark,
.learned-text,
.field-label,
.result-title,
.result-text,
.task-title,
.task-desc,
.tip-text,
.checkbox-text {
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

.learned-grid {
  display: flex;
  flex-wrap: wrap;
  margin: -8rpx;
}

.learned-card {
  box-sizing: border-box;
  width: calc(50% - 16rpx);
  margin: 8rpx;
  padding: 22rpx;
  border-radius: 22rpx;
  background: linear-gradient(180deg, #eff8f2 0%, #f7fbff 100%);
  border: 2rpx solid #dbe8df;
}

.learned-mark {
  font-size: 20rpx;
  color: #2b6c4d;
}

.learned-text {
  margin-top: 10rpx;
  font-size: 28rpx;
  font-weight: 700;
  color: #1f3c2c;
}

.field-block + .field-block,
.field-block + .field-inline,
.field-inline + .field-block,
.button-row + .result-box,
.field-block + .result-box {
  margin-top: 20rpx;
}

.field-label {
  margin-bottom: 12rpx;
  font-size: 26rpx;
  font-weight: 700;
  color: #243b4f;
}

.input,
.picker-box {
  padding: 20rpx 22rpx;
  border-radius: 18rpx;
  background: #f8fafc;
  border: 2rpx solid #dbe4ee;
  font-size: 26rpx;
  color: #334155;
}

.button-row {
  display: flex;
  gap: 16rpx;
  margin-top: 20rpx;
}

.mini-btn {
  flex: 1;
  background: #dde9ef;
  color: #1d3649;
}

.accent {
  background: #18384e;
  color: #fff8ea;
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

.field-inline {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.checkbox-item {
  display: flex;
  align-items: center;
  padding: 14rpx 0;
}

.checkbox-text {
  margin-left: 12rpx;
  font-size: 25rpx;
  color: #445468;
}

.cover {
  width: 100%;
  height: 220rpx;
  border-radius: 24rpx;
  background: #f1f5f9;
}

.inner-scroll {
  height: 360rpx;
  margin-top: 20rpx;
  padding-right: 8rpx;
}

.task-card {
  padding: 22rpx;
  border-radius: 20rpx;
  background: #f8fafc;
  border: 2rpx solid #e2e8f0;
}

.task-card + .task-card {
  margin-top: 16rpx;
}

.task-title {
  font-size: 28rpx;
  font-weight: 700;
  color: #213547;
}

.task-desc {
  margin-top: 10rpx;
  font-size: 24rpx;
  line-height: 1.72;
  color: #55667b;
}

.tip-item {
  display: flex;
  align-items: flex-start;
}

.tip-item + .tip-item {
  margin-top: 16rpx;
}

.tip-dot {
  width: 14rpx;
  height: 14rpx;
  margin-top: 12rpx;
  border-radius: 50%;
  background: #2d6a73;
}

.tip-text {
  flex: 1;
  margin-left: 16rpx;
  font-size: 25rpx;
  line-height: 1.75;
  color: #445468;
}

.next-btn {
  background: #18384e;
  color: #fff8ea;
  border-radius: 18rpx;
}
</style>
