<template>
	<scroll-view class="page" scroll-y>
		<view class="hero">
			<text class="hero-kicker">LEARN STEP BY STEP</text>
			<text class="hero-title">{{ currentTopic.title }}</text>
			<text class="hero-desc">{{ currentTopic.description }}</text>
		</view>

		<view class="panel">
			<text class="panel-title">先学这些点</text>
			<view v-for="point in currentTopic.points" :key="point" class="point-item">
				<text class="point-dot"></text>
				<text class="point-text">{{ point }}</text>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">建议练习</text>
			<view v-for="task in currentTopic.tasks" :key="task" class="task-card">
				<text class="task-text">{{ task }}</text>
			</view>
		</view>

		<view v-if="currentTopic.actionText" class="panel">
			<view class="action-btn action-btn-light" @click="handleAction">
				<text class="action-text action-text-dark">{{ currentTopic.actionText }}</text>
			</view>
		</view>

		<view class="panel">
			<view class="action-btn" @click="goStudyTab">
				<text class="action-text">返回学习导航</text>
			</view>
		</view>
	</scroll-view>
</template>

<script setup>
import { reactive } from 'vue'
import { onLoad } from '@dcloudio/uni-app'

const topicMap = {
	'page-basic': {
		title: 'uni-app 页面基础',
		description: '你有 Vue 基础后，最先要补的是 uni-app 的页面组织方式。',
		points: [
			'理解 pages.json 的作用：页面注册、导航栏配置、tabBar 配置。',
			'知道一个页面通常由 template、script setup、style 三部分组成。',
			'分清 tabBar 页面和普通页面的跳转方式。',
			'学会自己新增一个页面并确保能正常打开。'
		],
		tasks: [
			'新建一个 about 页面，并在 pages.json 里注册。',
			'修改页面标题，观察 navigationBarTitleText 的效果。',
			'给项目补一个 3 项 tabBar，理解一级页面入口。'
		]
	},
	'lifecycle-route': {
		title: '生命周期与页面跳转',
		description: '页面能打开只是第一步，接下来要把页面间通信和进入时机搞懂。',
		points: [
			'掌握 onLoad 用来接收页面参数。',
			'掌握 onShow 用来处理页面再次显示时的刷新。',
			'理解 navigateTo、redirectTo、switchTab、navigateBack 的区别。',
			'知道为什么 tabBar 页面必须用 switchTab。'
		],
		tasks: [
			'做一个列表页，点击进入详情页并传入 id。',
			'在详情页 onLoad 中打印并显示 id。',
			'从普通页跳回 tabBar 页，分别试 switchTab 和 navigateBack。'
		]
	},
	'component-practice': {
		title: '高频内置组件练习',
		description: '这个阶段不用学全，只练最常用组件。',
		points: [
			'优先练 view、text、button、input、image、picker、scroll-view。',
			'学会 v-model、事件绑定和列表渲染一起用。',
			'能独立写出登录页、表单页、列表页。'
		],
		tasks: [
			'做一个登录页，包含 input 和 button。',
			'做一个商品列表页，用 v-for 渲染。',
			'做一个日期选择功能，练习 picker。'
		],
		actionText: '进入组件练习页'
	},
	'request-storage': {
		title: '请求与本地缓存',
		description: '页面基础差不多后，就可以开始接真实数据。',
		points: [
			'学会 uni.request 的基础调用格式。',
			'理解成功回调里的数据结构如何取值。',
			'掌握 uni.setStorageSync 和 uni.getStorageSync 的简单使用。'
		],
		tasks: [
			'请求一份公开接口数据并渲染到列表。',
			'把用户名缓存起来，重新进入页面后自动读取。',
			'做一个“退出登录时清除缓存”的小练习。'
		]
	},
	'uni-ui': {
		title: 'uni-ui 组件入门',
		description: '这个阶段是提效，不是打基础。先会原生流程，再用组件库。',
		points: [
			'先学 uni-forms、uni-easyinput、uni-card、uni-popup。',
			'用 uni-ui 替换你自己写过的一版页面，更容易理解价值。',
			'不要一开始过度依赖组件库，先知道底层流程。'
		],
		tasks: [
			'把登录页改成 uni-forms + uni-easyinput。',
			'给列表页加一个 uni-card 展示样式。',
			'做一个 uni-popup 弹窗练习。'
		]
	}
}

const currentTopic = reactive({
	title: '加载中',
	description: '',
	points: [],
	tasks: [],
	actionText: ''
})

onLoad((options) => {
	const id = options.id || 'page-basic'
	const topic = topicMap[id] || topicMap['page-basic']

	currentTopic.title = topic.title
	currentTopic.description = topic.description
	currentTopic.points = topic.points
	currentTopic.tasks = topic.tasks
	currentTopic.actionText = topic.actionText || ''
})

const handleAction = () => {
	if (currentTopic.actionText === '进入组件练习页') {
		uni.navigateTo({
			url: '/pages/component-practice/index'
		})
	}
}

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
	background: linear-gradient(180deg, #f6f1e8 0%, #eef5f9 100%);
}

.hero,
.panel {
	border-radius: 28rpx;
}

.hero {
	padding: 32rpx;
	background: linear-gradient(135deg, #1f3a4f 0%, #356772 100%);
	box-shadow: 0 16rpx 34rpx rgba(24, 45, 64, 0.12);
}

.hero-kicker,
.hero-title,
.hero-desc,
.panel-title,
.point-text,
.task-text,
.action-text {
	display: block;
}

.hero-kicker {
	font-size: 22rpx;
	letter-spacing: 3rpx;
	color: rgba(255, 248, 234, 0.82);
}

.hero-title {
	margin-top: 14rpx;
	font-size: 40rpx;
	font-weight: 700;
	color: #fff8ea;
}

.hero-desc {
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

.point-item {
	display: flex;
	align-items: flex-start;
}

.point-item + .point-item {
	margin-top: 16rpx;
}

.point-dot {
	width: 14rpx;
	height: 14rpx;
	margin-top: 12rpx;
	border-radius: 50%;
	background: #2d6a73;
}

.point-text {
	flex: 1;
	margin-left: 16rpx;
	font-size: 25rpx;
	line-height: 1.75;
	color: #445468;
}

.task-card {
	padding: 22rpx;
	border-radius: 22rpx;
	background: #f8fafc;
	border: 2rpx solid #e2e8f0;
}

.task-card + .task-card {
	margin-top: 16rpx;
}

.task-text {
	font-size: 25rpx;
	line-height: 1.72;
	color: #445468;
}

.action-btn {
	padding: 24rpx;
	border-radius: 20rpx;
	text-align: center;
	background: #18384e;
}

.action-btn-light {
	background: #e4f2ef;
}

.action-text {
	font-size: 28rpx;
	font-weight: 700;
	color: #fff8ea;
}

.action-text-dark {
	color: #1f4d54;
}
</style>
