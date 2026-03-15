<template>
  <scroll-view class="page" scroll-y>
    <view v-if="loading" class="loading-box">
      <text class="loading-text">加载中...</text>
    </view>

    <view v-else-if="!courseDetail" class="error-box">
      <text class="error-text">课程信息加载失败</text>
      <button class="retry-btn" @click="goBack">返回列表</button>
    </view>

    <view v-else class="content">
      <view class="cover-section">
        <image class="cover" :src="courseDetail.cover" mode="aspectFill" />
        <view class="cover-overlay">
          <text class="category-tag">{{ courseDetail.category }}</text>
        </view>
      </view>

      <view class="info-section">
        <text class="title">{{ courseDetail.title }}</text>
        <view class="meta-row">
          <view class="meta-item">
            <text class="meta-label">讲师</text>
            <text class="meta-value">{{ courseDetail.instructor }}</text>
          </view>
          <view class="meta-item">
            <text class="meta-label">时长</text>
            <text class="meta-value">{{ courseDetail.duration }}</text>
          </view>
          <view class="meta-item">
            <text class="meta-label">学员</text>
            <text class="meta-value">{{ courseDetail.studentCount }}人</text>
          </view>
        </view>
      </view>

      <view class="section">
        <text class="section-title">课程简介</text>
        <text class="description">{{ courseDetail.description }}</text>
      </view>

      <view class="section">
        <text class="section-title">课程大纲</text>
        <view class="chapter-list">
          <view
            v-for="(chapter, index) in courseDetail.chapters"
            :key="index"
            class="chapter-item"
          >
            <view class="chapter-header">
              <text class="chapter-index">第{{ index + 1 }}章</text>
              <text class="chapter-title">{{ chapter.title }}</text>
            </view>
            <text class="chapter-duration">{{ chapter.duration }}</text>
          </view>
        </view>
      </view>

      <view class="section">
        <text class="section-title">学习收获</text>
        <view class="benefit-list">
          <view
            v-for="benefit in courseDetail.benefits"
            :key="benefit"
            class="benefit-item"
          >
            <text class="benefit-dot"></text>
            <text class="benefit-text">{{ benefit }}</text>
          </view>
        </view>
      </view>

      <view class="section">
        <text class="section-title">适用人群</text>
        <view class="audience-tags">
          <text
            v-for="audience in courseDetail.audience"
            :key="audience"
            class="audience-tag"
          >
            {{ audience }}
          </text>
        </view>
      </view>

      <view class="action-section">
        <button class="action-btn primary" @click="handleEnroll">
          立即报名
        </button>
        <button class="action-btn secondary" @click="handleCollect">
          收藏课程
        </button>
      </view>
    </view>
  </scroll-view>
</template>

<script setup>
import { ref } from "vue";
import { onLoad } from "@dcloudio/uni-app";

const loading = ref(true);
const courseDetail = ref(null);

const mockCourseDetails = {
  1: {
    id: 1,
    title: "Vue3 基础入门",
    description:
      "本课程从零开始，系统讲解Vue3的核心概念和实战技巧。通过丰富的案例和项目实战，帮助学员快速掌握Vue3开发技能，为后续深入学习打下坚实基础。",
    cover: "/static/logo.png",
    category: "前端开发",
    instructor: "张老师",
    duration: "24小时",
    studentCount: 1234,
    chapters: [
      { title: "Vue3 简介与环境搭建", duration: "45分钟" },
      { title: "Composition API 基础", duration: "60分钟" },
      { title: "响应式原理深度解析", duration: "50分钟" },
      { title: "组件化开发实战", duration: "90分钟" },
      { title: "路由与状态管理", duration: "75分钟" },
      { title: "项目实战与部署", duration: "120分钟" },
    ],
    benefits: [
      "掌握Vue3核心概念和语法",
      "熟练使用Composition API",
      "具备独立开发Vue3项目的能力",
      "理解Vue3响应式原理",
      "掌握组件化开发思想",
    ],
    audience: ["前端初学者", "Vue2开发者", "转行人员", "在校学生"],
  },
  2: {
    id: 2,
    title: "Uniapp 跨平台开发",
    description:
      "深入学习Uniapp框架，掌握一套代码多端运行的开发模式。从基础语法到高级特性，从简单页面到复杂应用，全面提升跨平台开发能力。",
    cover: "/static/logo.png",
    category: "移动开发",
    instructor: "李老师",
    duration: "32小时",
    studentCount: 2345,
    chapters: [
      { title: "Uniapp 框架介绍", duration: "40分钟" },
      { title: "项目结构与环境配置", duration: "55分钟" },
      { title: "页面开发与路由管理", duration: "80分钟" },
      { title: "组件开发与复用", duration: "70分钟" },
      { title: "API调用与数据处理", duration: "65分钟" },
      { title: "多端适配与调试", duration: "90分钟" },
      { title: "性能优化与打包发布", duration: "100分钟" },
    ],
    benefits: [
      "掌握Uniapp核心开发技能",
      "具备多端应用开发能力",
      "熟悉小程序开发流程",
      "掌握性能优化技巧",
      "能够独立完成商业项目",
    ],
    audience: ["移动开发者", "前端工程师", "小程序开发者", "全栈学习者"],
  },
};

const loadCourseDetail = (id) => {
  loading.value = true;

  setTimeout(() => {
    const detail = mockCourseDetails[id];
    if (detail) {
      courseDetail.value = detail;
    } else {
      courseDetail.value = null;
    }
    loading.value = false;
  }, 500);
};

const goBack = () => {
  uni.navigateBack();
};

const handleEnroll = () => {
  uni.showModal({
    title: "报名确认",
    content: `确定要报名《${courseDetail.value.title}》课程吗？`,
    success: (res) => {
      if (res.confirm) {
        uni.showToast({
          title: "报名成功",
          icon: "success",
        });
      }
    },
  });
};

const handleCollect = () => {
  uni.showToast({
    title: "已收藏",
    icon: "success",
  });
};

onLoad((options) => {
  const courseId = options.id;
  if (courseId) {
    loadCourseDetail(courseId);
  } else {
    loading.value = false;
    courseDetail.value = null;
  }
});
</script>

<style lang="scss" scoped>
.page {
  min-height: 100vh;
  background: #f5f7fa;
}

.loading-box,
.error-box {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 60vh;
  padding: 40rpx;
}

.loading-text,
.error-text {
  font-size: 28rpx;
  color: #64748b;
}

.error-text {
  margin-bottom: 32rpx;
}

.retry-btn {
  background: #18384e;
  color: #fff8ea;
  border-radius: 18rpx;
}

.content {
  padding-bottom: 40rpx;
}

.cover-section {
  position: relative;
  width: 100%;
  height: 400rpx;
}

.cover {
  width: 100%;
  height: 100%;
  background: #e2e8f0;
}

.cover-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    180deg,
    rgba(0, 0, 0, 0.3) 0%,
    rgba(0, 0, 0, 0.6) 100%
  );
  display: flex;
  align-items: flex-start;
  justify-content: flex-end;
  padding: 24rpx;
}

.category-tag {
  padding: 12rpx 24rpx;
  border-radius: 999rpx;
  font-size: 22rpx;
  font-weight: 700;
  color: #fff;
  background: rgba(24, 56, 78, 0.9);
}

.info-section {
  padding: 32rpx 24rpx;
  background: #fff;
  margin-bottom: 16rpx;
}

.title {
  display: block;
  font-size: 36rpx;
  font-weight: 700;
  color: #1e293b;
  line-height: 1.4;
  margin-bottom: 24rpx;
}

.meta-row {
  display: flex;
  justify-content: space-between;
  padding-top: 24rpx;
  border-top: 2rpx solid #f1f5f9;
}

.meta-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex: 1;
}

.meta-label {
  font-size: 22rpx;
  color: #94a3b8;
  margin-bottom: 8rpx;
}

.meta-value {
  font-size: 26rpx;
  font-weight: 700;
  color: #334155;
}

.section {
  padding: 32rpx 24rpx;
  background: #fff;
  margin-bottom: 16rpx;
}

.section-title {
  display: block;
  font-size: 30rpx;
  font-weight: 700;
  color: #1e293b;
  margin-bottom: 20rpx;
}

.description {
  display: block;
  font-size: 26rpx;
  line-height: 1.8;
  color: #475569;
}

.chapter-list {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.chapter-item {
  padding: 20rpx;
  border-radius: 16rpx;
  background: #f8fafc;
  border: 2rpx solid #e2e8f0;
}

.chapter-header {
  display: flex;
  align-items: center;
  margin-bottom: 12rpx;
}

.chapter-index {
  padding: 6rpx 14rpx;
  border-radius: 999rpx;
  font-size: 20rpx;
  font-weight: 700;
  color: #2b6c4d;
  background: #e8f6ec;
  margin-right: 12rpx;
}

.chapter-title {
  flex: 1;
  font-size: 26rpx;
  font-weight: 700;
  color: #334155;
}

.chapter-duration {
  font-size: 22rpx;
  color: #94a3b8;
}

.benefit-list {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.benefit-item {
  display: flex;
  align-items: flex-start;
}

.benefit-dot {
  width: 12rpx;
  height: 12rpx;
  margin-top: 12rpx;
  border-radius: 50%;
  background: #2d6a73;
  flex-shrink: 0;
}

.benefit-text {
  flex: 1;
  margin-left: 16rpx;
  font-size: 26rpx;
  line-height: 1.7;
  color: #475569;
}

.audience-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
}

.audience-tag {
  padding: 12rpx 24rpx;
  border-radius: 999rpx;
  font-size: 24rpx;
  color: #334155;
  background: #f1f5f9;
  border: 2rpx solid #e2e8f0;
}

.action-section {
  display: flex;
  gap: 16rpx;
  padding: 24rpx;
  background: #fff;
  position: sticky;
  bottom: 0;
  box-shadow: 0 -4rpx 20rpx rgba(0, 0, 0, 0.08);
}

.action-btn {
  flex: 1;
  height: 88rpx;
  border-radius: 18rpx;
  font-size: 28rpx;
  font-weight: 700;
  border: none;
}

.action-btn.primary {
  background: #18384e;
  color: #fff8ea;
}

.action-btn.secondary {
  background: #f1f5f9;
  color: #334155;
  border: 2rpx solid #e2e8f0;
}
</style>