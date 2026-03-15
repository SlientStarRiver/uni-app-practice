<template>
	<scroll-view class="page" scroll-y>
		<view class="hero">
			<text class="eyebrow">LEARNING NAVIGATION</text>
			<text class="title">学习导航页</text>
			<text class="subtitle">你已经完成前 3 个阶段，当前建议直接进入“页面实战：登录页”。</text>
		</view>

		<view class="panel">
			<text class="panel-title">已学会</text>
			<view class="done-row">
				<text v-for="item in completedTopics" :key="item" class="done-tag">{{ item }}</text>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">核心目录</text>
			<view v-for="topic in topics" :key="topic.id" class="topic-card" @click="openTopic(topic.id)">
				<view class="topic-top">
					<text class="topic-tag" :class="topic.done ? 'topic-tag-done' : (topic.recommended ? 'topic-tag-active' : '')">
						{{ topic.done ? '已学会' : (topic.recommended ? '建议先学' : '继续补充') }}
					</text>
					<text class="topic-arrow">查看</text>
				</view>
				<text class="topic-title">{{ topic.title }}</text>
				<text class="topic-desc">{{ topic.description }}</text>
			</view>
		</view>
	</scroll-view>
</template>

<script setup>
const completedTopics = ['Vue 语法基础', 'uni-app 页面基础', '生命周期与页面跳转', '高频内置组件']

const topics = [
	{
		id: 'page-basic',
		title: 'uni-app 页面基础',
		description: '页面注册、pages.json、导航栏、tabBar、页面文件结构。',
		recommended: true,
		done: true
	},
	{
		id: 'lifecycle-route',
		title: '生命周期与跳转',
		description: 'onLoad、onShow、navigateTo、redirectTo、switchTab、navigateBack。',
		recommended: true,
		done: true
	},
	{
		id: 'component-practice',
		title: '高频内置组件练习',
		description: '现在开始集中练 view、text、button、input、image、picker、switch、checkbox。',
		recommended: false,
		done: true
	},
	{
		id: 'login-practice',
		title: '页面实战：登录页',
		description: '把输入框、按钮、状态切换和表单校验真正串到一个完整页面里。',
		recommended: true,
		done: false
	},
	{
		id: 'request-storage',
		title: '请求与本地缓存',
		description: 'uni.request、uni.setStorageSync、uni.getStorageSync 的基础用法。',
		recommended: false,
		done: false
	},
	{
		id: 'uni-ui',
		title: 'uni-ui 组件入门',
		description: '等基础流程顺了，再学 uni-forms、uni-popup、uni-card 这些组件。',
		recommended: false,
		done: false
	}
]

const openTopic = (id) => {
	if (id === 'component-practice') {
		uni.navigateTo({
			url: '/pages/component-practice/index'
		})
		return
	}

	if (id === 'login-practice') {
		uni.navigateTo({
			url: '/pages/login-practice/index'
		})
		return
	}

	uni.navigateTo({
		url: `/pages/lesson/detail?id=${id}`
	})
}
</script>

<style lang="scss" scoped>
.page {
	box-sizing: border-box;
	min-height: 100vh;
	padding: 32rpx 24rpx 48rpx;
	background: linear-gradient(180deg, #f7efe4 0%, #f4f7fb 52%, #edf4fa 100%);
}

.hero,
.panel {
	border-radius: 28rpx;
}

.hero {
	padding: 32rpx;
	background: linear-gradient(135deg, #23384a 0%, #4a7c78 100%);
	box-shadow: 0 16rpx 34rpx rgba(24, 45, 64, 0.12);
}

.eyebrow,
.title,
.subtitle,
.panel-title,
.topic-tag,
.topic-arrow,
.topic-title,
.topic-desc {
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

.topic-card {
	padding: 24rpx;
	border-radius: 22rpx;
	background: #f8fafc;
	border: 2rpx solid #e2e8f0;
}

.topic-card + .topic-card {
	margin-top: 18rpx;
}

.topic-top {
	display: flex;
	justify-content: space-between;
	align-items: center;
}

.topic-tag {
	padding: 8rpx 16rpx;
	border-radius: 999rpx;
	font-size: 20rpx;
	color: #5b6777;
	background: #eef2f6;
}

.topic-tag-active {
	color: #214f63;
	background: #dff0f3;
}

.topic-tag-done {
	color: #2b6c4d;
	background: #e8f6ec;
}

.topic-arrow {
	font-size: 22rpx;
	font-weight: 700;
	color: #2d6a73;
}

.topic-title {
	margin-top: 16rpx;
	font-size: 30rpx;
	font-weight: 700;
	color: #213547;
}

.topic-desc {
	margin-top: 12rpx;
	font-size: 25rpx;
	line-height: 1.72;
	color: #55667b;
}
</style>
