<template>
  <scroll-view
    class="page"
    scroll-y
    @scrolltolower="loadMore"
    :lower-threshold="100"
  >
    <view class="hero">
      <text class="eyebrow">LIST PAGE PRACTICE</text>
      <text class="title">列表页练习</text>
      <text class="subtitle">学习数据渲染、卡片布局、下拉刷新和上拉加载</text>
    </view>

    <view class="panel">
      <text class="panel-title">学习要点</text>
      <view class="feature-grid">
        <view v-for="feature in features" :key="feature" class="feature-item">
          <text class="feature-text">{{ feature }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <view class="panel-header">
        <text class="panel-title">课程列表</text>
        <text class="count-text">共 {{ courseList.length }} 门课程</text>
      </view>

      <view v-if="loading" class="loading-box">
        <text class="loading-text">加载中...</text>
      </view>

      <view v-else-if="courseList.length === 0" class="empty-box">
        <text class="empty-text">暂无课程数据</text>
        <button class="retry-btn" size="mini" @click="loadData">
          重新加载
        </button>
      </view>

      <view v-else class="course-list">
        <view
          v-for="course in courseList"
          :key="course.id"
          class="course-card"
          @click="goDetail(course)"
        >
          <image class="course-cover" :src="course.cover" mode="aspectFill" />
          <view class="course-info">
            <text class="course-title">{{ course.title }}</text>
            <text class="course-desc">{{ course.description }}</text>
            <view class="course-meta">
              <text class="meta-tag">{{ course.category }}</text>
              <text class="meta-count">{{ course.studentCount }}人学习</text>
            </view>
          </view>
        </view>
      </view>

      <view v-if="hasMore && !loading" class="load-more-box">
        <text class="load-more-text">上拉加载更多</text>
      </view>

      <view v-if="!hasMore && courseList.length > 0" class="no-more-box">
        <text class="no-more-text">没有更多了</text>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">操作说明</text>
      <view v-for="tip in tips" :key="tip" class="tip-item">
        <text class="tip-dot"></text>
        <text class="tip-text">{{ tip }}</text>
      </view>
    </view>
  </scroll-view>
</template>

<script setup>
import { onMounted, ref } from "vue";
import { onPullDownRefresh } from "@dcloudio/uni-app";

const features = [
  "v-for 数据循环渲染",
  "卡片布局与样式设计",
  "下拉刷新数据",
  "上拉加载更多",
  "页面跳转传参",
];

const tips = [
  "下拉页面可以刷新数据",
  "滚动到底部可以加载更多",
  "点击卡片可以跳转到详情页",
  "数据为空时显示空状态",
];

const courseList = ref([]);
const loading = ref(false);
const hasMore = ref(true);
const page = ref(1);
const pageSize = 5;

const mockCourses = [
  {
    id: 1,
    title: "Vue3 基础入门",
    description: "从零开始学习Vue3，掌握Composition API",
    cover: "/static/logo.png",
    category: "前端开发",
    studentCount: 1234,
  },
  {
    id: 2,
    title: "Uniapp 跨平台开发",
    description: "一套代码多端运行，快速开发移动应用",
    cover: "/static/logo.png",
    category: "移动开发",
    studentCount: 2345,
  },
  {
    id: 3,
    title: "JavaScript 高级程序设计",
    description: "深入理解JS核心概念和高级特性",
    cover: "/static/logo.png",
    category: "前端开发",
    studentCount: 3456,
  },
  {
    id: 4,
    title: "微信小程序开发实战",
    description: "从入门到精通，完整项目实战",
    cover: "/static/logo.png",
    category: "小程序",
    studentCount: 4567,
  },
  {
    id: 5,
    title: "React Native 移动开发",
    description: "使用React构建原生移动应用",
    cover: "/static/logo.png",
    category: "移动开发",
    studentCount: 5678,
  },
  {
    id: 6,
    title: "Node.js 后端开发",
    description: "使用Node.js构建高性能后端服务",
    cover: "/static/logo.png",
    category: "后端开发",
    studentCount: 6789,
  },
  {
    id: 7,
    title: "TypeScript 进阶",
    description: "提升代码质量和开发效率",
    cover: "/static/logo.png",
    category: "前端开发",
    studentCount: 7890,
  },
  {
    id: 8,
    title: "Webpack 配置优化",
    description: "深入理解打包工具和性能优化",
    cover: "/static/logo.png",
    category: "工程化",
    studentCount: 8901,
  },
];

const loadData = async (isRefresh = false) => {
  if (loading.value) {
    return;
  }

  loading.value = true;

  try {
    await new Promise((resolve) => setTimeout(resolve, 800));

    if (isRefresh) {
      page.value = 1;
      courseList.value = [];
    }

    const start = (page.value - 1) * pageSize;
    const end = start + pageSize;
    const newData = mockCourses.slice(start, end);

    if (isRefresh) {
      courseList.value = newData;
    } else {
      courseList.value = [...courseList.value, ...newData];
    }

    hasMore.value = end < mockCourses.length;

    if (!isRefresh) {
      page.value++;
    }
  } catch (error) {
    uni.showToast({
      title: "加载失败",
      icon: "none",
    });
  } finally {
    loading.value = false;
  }
};

const loadMore = () => {
  if (!hasMore.value || loading.value) {
    return;
  }
  loadData();
};

const goDetail = (course) => {
  uni.navigateTo({
    url: `/pages/detail-practice/index?id=${
      course.id
    }&title=${encodeURIComponent(course.title)}`,
  });
};

onMounted(() => {
  loadData();
});

onPullDownRefresh(() => {
  loadData(true).then(() => {
    uni.stopPullDownRefresh();
  });
});
</script>

<style lang="scss" scoped>
.page {
  box-sizing: border-box;
  min-height: 100vh;
  padding: 32rpx 24rpx 48rpx;
  background: linear-gradient(180deg, #f5efe5 0%, #f4f7fb 52%, #edf4fa 100%);
}

.hero,
.panel {
  border-radius: 28rpx;
}

.hero {
  padding: 32rpx;
  background: linear-gradient(135deg, #1e3a4f 0%, #3d7a73 100%);
  box-shadow: 0 16rpx 34rpx rgba(24, 45, 64, 0.12);
}

.eyebrow,
.title,
.subtitle,
.panel-title,
.count-text,
.course-title,
.course-desc,
.feature-text,
.tip-text,
.loading-text,
.empty-text,
.load-more-text,
.no-more-text {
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

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18rpx;
}

.count-text {
  font-size: 24rpx;
  color: #64748b;
}

.feature-grid {
  display: flex;
  flex-wrap: wrap;
  margin: -8rpx;
}

.feature-item {
  box-sizing: border-box;
  width: calc(50% - 16rpx);
  margin: 8rpx;
  padding: 20rpx;
  border-radius: 20rpx;
  background: linear-gradient(180deg, #f0f9f5 0%, #f7fbff 100%);
  border: 2rpx solid #d4e8e0;
}

.feature-text {
  font-size: 24rpx;
  font-weight: 700;
  color: #1f3c2c;
}

.loading-box,
.empty-box {
  padding: 60rpx 0;
  text-align: center;
}

.loading-text,
.empty-text {
  font-size: 26rpx;
  color: #64748b;
}

.retry-btn {
  margin-top: 20rpx;
  background: #18384e;
  color: #fff8ea;
}

.course-list {
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.course-card {
  display: flex;
  padding: 20rpx;
  border-radius: 24rpx;
  background: #f8fafc;
  border: 2rpx solid #e2e8f0;
}

.course-cover {
  width: 160rpx;
  height: 120rpx;
  border-radius: 16rpx;
  background: #f1f5f9;
  flex-shrink: 0;
}

.course-info {
  flex: 1;
  margin-left: 20rpx;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.course-title {
  font-size: 28rpx;
  font-weight: 700;
  color: #213547;
  line-height: 1.4;
}

.course-desc {
  margin-top: 8rpx;
  font-size: 24rpx;
  line-height: 1.6;
  color: #64748b;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.course-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 12rpx;
}

.meta-tag {
  padding: 6rpx 14rpx;
  border-radius: 999rpx;
  font-size: 20rpx;
  color: #2b6c4d;
  background: #e8f6ec;
}

.meta-count {
  font-size: 22rpx;
  color: #94a3b8;
}

.load-more-box,
.no-more-box {
  padding: 32rpx 0;
  text-align: center;
}

.load-more-text,
.no-more-text {
  font-size: 24rpx;
  color: #94a3b8;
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
  flex-shrink: 0;
}

.tip-text {
  flex: 1;
  margin-left: 16rpx;
  font-size: 25rpx;
  line-height: 1.75;
  color: #445468;
}
</style>