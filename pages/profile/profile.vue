<template>
	<scroll-view class="page" scroll-y>
		<view class="hero">
			<text class="hero-title">我的学习面板</text>
			<text class="hero-subtitle">你已经有 Vue 基础，当前建议把重点放在 uni-app 页面基础和页面跳转。</text>
		</view>

		<view class="panel">
			<text class="panel-title">当前阶段</text>
			<view class="status-card">
				<text class="status-label">当前进度</text>
				<text class="status-title">页面实战：登录页</text>
				<text class="status-desc">你已经学完页面基础、生命周期与页面跳转、高频内置组件，现在开始写完整页面。</text>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">已学会</text>
			<view class="done-row">
				<text v-for="item in learnedTopics" :key="item" class="done-tag">{{ item }}</text>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">本周练习建议</text>
			<view v-for="item in practiceList" :key="item" class="practice-item">
				<text class="practice-dot"></text>
				<text class="practice-text">{{ item }}</text>
			</view>
		</view>

		<view class="panel">
			<view class="action-btn" @click="goStudyTab">
				<text class="action-text">去学习页继续看目录</text>
			</view>
		</view>
	</scroll-view>
</template>

<script setup>
const learnedTopics = ['Vue 语法基础', 'uni-app 页面基础', '生命周期与页面跳转', '高频内置组件']

const practiceList = [
	'先把登录页里的手机号、密码、显示密码、记住我写通。',
	'用 view、text、image、v-for 做一个卡片列表页。',
	'用 picker、switch、checkbox 做一个信息选择页。',
	'把列表页和详情页串起来，继续巩固跳转。'
]

const goStudyTab = () => {
	uni.switchTab({
		url: '/pages/study/study'
	})
}
</script>

<style lang="scss" scoped>
.page {
	box-sizing: border-box;
	min-height: 100vh;
	padding: 32rpx 24rpx 48rpx;
	background: linear-gradient(180deg, #f6f4ec 0%, #eef4f8 100%);
}

.hero,
.panel {
	border-radius: 28rpx;
}

.hero {
	padding: 32rpx;
	background: linear-gradient(135deg, #224457 0%, #366f79 100%);
	box-shadow: 0 16rpx 34rpx rgba(24, 45, 64, 0.12);
}

.hero-title,
.hero-subtitle,
.panel-title,
.status-label,
.status-title,
.status-desc,
.practice-text,
.action-text {
	display: block;
}

.hero-title {
	font-size: 40rpx;
	font-weight: 700;
	color: #fff8ea;
}

.hero-subtitle {
	margin-top: 16rpx;
	font-size: 26rpx;
	line-height: 1.7;
	color: rgba(255, 248, 234, 0.9);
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
	color: #1c354b;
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

.status-card {
	padding: 26rpx;
	border-radius: 22rpx;
	background: #f7fafc;
	border: 2rpx solid #dde7ef;
}

.status-label {
	font-size: 22rpx;
	color: #2b6770;
}

.status-title {
	margin-top: 10rpx;
	font-size: 34rpx;
	font-weight: 700;
	color: #22384b;
}

.status-desc {
	margin-top: 12rpx;
	font-size: 25rpx;
	line-height: 1.75;
	color: #55667b;
}

.practice-item {
	display: flex;
	align-items: flex-start;
}

.practice-item + .practice-item {
	margin-top: 16rpx;
}

.practice-dot {
	width: 14rpx;
	height: 14rpx;
	margin-top: 12rpx;
	border-radius: 50%;
	background: #2d6a73;
}

.practice-text {
	flex: 1;
	margin-left: 16rpx;
	font-size: 25rpx;
	line-height: 1.75;
	color: #445468;
}

.action-btn {
	padding: 24rpx;
	border-radius: 20rpx;
	text-align: center;
	background: #18384e;
}

.action-text {
	font-size: 28rpx;
	font-weight: 700;
	color: #fff8ea;
}
</style>
