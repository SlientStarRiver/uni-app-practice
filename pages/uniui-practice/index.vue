<template>
	<scroll-view class="page" scroll-y>
		<view class="hero">
			<text class="eyebrow">UNI-UI COMPONENTS</text>
			<text class="title">uni-ui 组件库</text>
			<text class="subtitle">学习 uni-ui 组件库的安装配置和常用组件使用</text>
		</view>

		<view class="panel">
			<text class="panel-title">什么是 uni-ui</text>
			<view class="intro-box">
				<text class="intro-text">uni-ui 是 DCloud 官方提供的 Vue 3 组件库，包含几十个高质量组件，覆盖了移动端开发的常见场景。</text>
				<view class="feature-tags">
					<text v-for="feature in features" :key="feature" class="feature-tag">{{ feature }}</text>
				</view>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">安装方法</text>
			<view class="install-box">
				<text class="install-title">方法一：通过 HBuilderX 导入</text>
				<text class="install-step">1. 打开 HBuilderX</text>
				<text class="install-step">2. 点击 工具 → 插件安装 → uni-ui 插件</text>
				<text class="install-step">3. 点击 导入 uni-ui</text>
				<text class="install-step">4. 选择要导入的组件</text>
				
				<text class="install-title">方法二：通过 npm 安装</text>
				<view class="code-block">
					<text class="code-text">npm install @dcloudio/uni-ui</text>
				</view>
				<text class="install-step">然后在 pages.json 中配置 easycom</text>
				<view class="code-block">
					<text class="code-text">"easycom": {
  "autoscan": true,
  "custom": {
    "^uni-(.*)": "@dcloudio/uni-ui/lib/uni-$1/uni-$1.vue"
  }
}</text>
				</view>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">常用组件示例</text>
			<view class="component-section">
				<text class="component-title">1. uni-card 卡片组件</text>
				<view class="demo-card">
					<text class="demo-card-title">卡片标题</text>
					<text class="demo-card-content">这是卡片的内容区域，可以放置任意内容。</text>
					<view class="demo-card-actions">
						<text class="demo-action">操作按钮</text>
						<text class="demo-action">更多</text>
					</view>
				</view>
				<text class="component-desc">用于展示内容的卡片容器，支持标题、内容、操作按钮等。</text>
			</view>

			<view class="component-section">
				<text class="component-title">2. uni-list 列表组件</text>
				<view class="demo-list">
					<view class="demo-list-item">
						<text class="demo-list-title">列表项 1</text>
						<text class="demo-list-arrow">></text>
					</view>
					<view class="demo-list-item">
						<text class="demo-list-title">列表项 2</text>
						<text class="demo-list-arrow">></text>
					</view>
					<view class="demo-list-item">
						<text class="demo-list-title">列表项 3</text>
						<text class="demo-list-arrow">></text>
					</view>
				</view>
				<text class="component-desc">用于展示列表项，支持图标、右侧箭头、点击事件等。</text>
			</view>

			<view class="component-section">
				<text class="component-title">3. uni-badge 徽标组件</text>
				<view class="demo-badges">
					<view class="demo-badge-item">
						<text class="demo-badge-text">消息</text>
						<view class="demo-badge">5</view>
					</view>
					<view class="demo-badge-item">
						<text class="demo-badge-text">通知</text>
						<view class="demo-badge red">99+</view>
					</view>
					<view class="demo-badge-item">
						<text class="demo-badge-text">更新</text>
						<view class="demo-badge dot"></view>
					</view>
				</view>
				<text class="component-desc">用于显示数量标记或状态指示，支持数字、红点等形式。</text>
			</view>

			<view class="component-section">
				<text class="component-title">4. uni-tag 标签组件</text>
				<view class="demo-tags">
					<text class="demo-tag primary">标签一</text>
					<text class="demo-tag success">标签二</text>
					<text class="demo-tag warning">标签三</text>
					<text class="demo-tag error">标签四</text>
				</view>
				<text class="component-desc">用于展示标签或分类信息，支持多种颜色和样式。</text>
			</view>

			<view class="component-section">
				<text class="component-title">5. uni-rate 评分组件</text>
				<view class="demo-rate">
					<text class="demo-rate-star" v-for="i in 5" :key="i">★</text>
				</view>
				<text class="component-desc">用于展示或选择评分，支持半星、自定义图标等。</text>
			</view>

			<view class="component-section">
				<text class="component-title">6. uni-popup 弹出层组件</text>
				<view class="demo-popup">
					<text class="demo-popup-text">点击按钮弹出层</text>
					<view class="demo-popup-btn">打开弹窗</view>
				</view>
				<text class="component-desc">用于显示弹出层内容，支持底部弹出、中间弹出等多种形式。</text>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">组件使用示例代码</text>
			<view class="code-box">
				<text class="code-title">使用 uni-card</text>
				<text class="code-text">&lt;uni-card title="卡片标题" :is-shadow="true"&gt;
  &lt;view&gt;卡片内容&lt;/view&gt;
  &lt;template v-slot:actions&gt;
    &lt;button size="mini"&gt;操作&lt;/button&gt;
  &lt;/template&gt;
&lt;/uni-card&gt;</text>

				<text class="code-title">使用 uni-list</text>
				<text class="code-text">&lt;uni-list&gt;
  &lt;uni-list-item title="列表项1" note="描述信息" /&gt;
  &lt;uni-list-item title="列表项2" showArrow /&gt;
  &lt;uni-list-item title="列表项3" showSwitch /&gt;
&lt;/uni-list&gt;</text>

				<text class="code-title">使用 uni-badge</text>
				<text class="code-text">&lt;uni-badge text="5" absolute="true"&gt;
  &lt;view&gt;消息&lt;/view&gt;
&lt;/uni-badge&gt;</text>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">最佳实践</text>
			<view v-for="tip in bestPractices" :key="tip" class="tip-item">
				<text class="tip-dot"></text>
				<text class="tip-text">{{ tip }}</text>
			</view>
		</view>

		<view class="panel">
			<text class="panel-title">推荐学习路径</text>
			<view class="path-list">
				<view v-for="(path, index) in learningPath" :key="path" class="path-item">
					<text class="path-index">{{ index + 1 }}</text>
					<text class="path-text">{{ path }}</text>
				</view>
			</view>
		</view>
	</scroll-view>
</template>

<script setup>
const features = [
	'官方维护',
	'高质量',
	'易使用',
	'多端兼容',
	'持续更新'
]

const bestPractices = [
	'优先使用 uni-ui 组件，减少重复开发',
	'根据项目需求选择性导入组件，减小包体积',
	'熟悉组件的属性和事件，合理使用',
	'注意组件的兼容性，查看官方文档',
	'对于复杂需求，可以基于 uni-ui 组件二次封装',
	'关注组件库的更新，及时升级版本',
	'合理使用 easycom 自动引入，提高开发效率',
	'学习组件的源码，提升自己的开发能力'
]

const learningPath = [
	'先学习基础组件：uni-card、uni-list、uni-badge',
	'再学习表单组件：uni-forms、uni-data-picker、uni-datetime-picker',
	'然后学习数据展示：uni-table、uni-pagination、uni-tag',
	'最后学习交互组件：uni-popup、uni-drawer、uni-fab'
]
</script>

<style lang="scss" scoped>
.page {
	box-sizing: border-box;
	min-height: 100vh;
	padding: 32rpx 24rpx 48rpx;
	background: linear-gradient(180deg, #f4efe6 0%, #f4f7fb 54%, #edf4fa 100%);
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
.intro-text,
.install-title,
.install-step,
.component-title,
.component-desc,
.code-title,
.code-text,
.tip-text,
.path-text,
.demo-card-title,
.demo-card-content,
.demo-action,
.demo-list-title,
.demo-list-arrow,
.demo-badge-text,
.demo-tag,
.demo-popup-text {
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

.intro-box {
	padding: 24rpx;
	border-radius: 20rpx;
	background: #f8fafc;
	border: 2rpx solid #e2e8f0;
}

.intro-text {
	font-size: 26rpx;
	line-height: 1.8;
	color: #475569;
	margin-bottom: 20rpx;
}

.feature-tags {
	display: flex;
	flex-wrap: wrap;
	gap: 12rpx;
}

.feature-tag {
	padding: 10rpx 20rpx;
	border-radius: 999rpx;
	font-size: 22rpx;
	color: #2b6c4d;
	background: #e8f6ec;
	border: 2rpx solid #d1e7dd;
}

.install-box {
	padding: 24rpx;
	border-radius: 20rpx;
	background: #f8fafc;
	border: 2rpx solid #e2e8f0;
}

.install-title {
	margin-top: 24rpx;
	margin-bottom: 16rpx;
	font-size: 28rpx;
	font-weight: 700;
	color: #1d3649;
}

.install-title:first-child {
	margin-top: 0;
}

.install-step {
	margin-bottom: 12rpx;
	padding-left: 24rpx;
	font-size: 24rpx;
	color: #64748b;
	line-height: 1.6;
}

.code-block {
	margin: 16rpx 0;
	padding: 20rpx;
	border-radius: 16rpx;
	background: #1e293b;
}

.code-text {
	font-family: 'Courier New', monospace;
	font-size: 22rpx;
	line-height: 1.6;
	color: #e2e8f0;
	word-break: break-all;
}

.component-section {
	margin-top: 32rpx;
	padding: 24rpx;
	border-radius: 20rpx;
	background: #f8fafc;
	border: 2rpx solid #e2e8f0;
}

.component-title {
	margin-bottom: 16rpx;
	font-size: 28rpx;
	font-weight: 700;
	color: #1d3649;
}

.component-desc {
	margin-top: 16rpx;
	font-size: 24rpx;
	line-height: 1.6;
	color: #64748b;
}

.demo-card {
	padding: 24rpx;
	border-radius: 16rpx;
	background: #fff;
	border: 2rpx solid #e2e8f0;
}

.demo-card-title {
	font-size: 28rpx;
	font-weight: 700;
	color: #1e293b;
	margin-bottom: 12rpx;
}

.demo-card-content {
	font-size: 24rpx;
	line-height: 1.6;
	color: #64748b;
	margin-bottom: 16rpx;
}

.demo-card-actions {
	display: flex;
	gap: 16rpx;
}

.demo-action {
	padding: 10rpx 20rpx;
	border-radius: 999rpx;
	font-size: 22rpx;
	color: #2d6a73;
	background: #e8f6ec;
}

.demo-list {
	border-radius: 16rpx;
	background: #fff;
	border: 2rpx solid #e2e8f0;
	overflow: hidden;
}

.demo-list-item {
	display: flex;
	justify-content: space-between;
	align-items: center;
	padding: 24rpx;
	border-bottom: 2rpx solid #f1f5f9;
}

.demo-list-item:last-child {
	border-bottom: none;
}

.demo-list-title {
	font-size: 26rpx;
	color: #334155;
}

.demo-list-arrow {
	font-size: 24rpx;
	color: #94a3b8;
}

.demo-badges {
	display: flex;
	gap: 24rpx;
}

.demo-badge-item {
	position: relative;
	display: inline-block;
}

.demo-badge-text {
	padding: 12rpx 24rpx;
	border-radius: 999rpx;
	font-size: 24rpx;
	color: #334155;
	background: #f1f5f9;
	border: 2rpx solid #e2e8f0;
}

.demo-badge {
	position: absolute;
	top: -8rpx;
	right: -8rpx;
	min-width: 36rpx;
	height: 36rpx;
	padding: 0 10rpx;
	border-radius: 18rpx;
	background: #ef4444;
	color: #fff;
	font-size: 20rpx;
	font-weight: 700;
	display: flex;
	align-items: center;
	justify-content: center;
}

.demo-badge.red {
	background: #dc2626;
}

.demo-badge.dot {
	width: 16rpx;
	height: 16rpx;
	min-width: 16rpx;
	padding: 0;
	border-radius: 50%;
}

.demo-tags {
	display: flex;
	flex-wrap: wrap;
	gap: 16rpx;
}

.demo-tag {
	padding: 12rpx 24rpx;
	border-radius: 999rpx;
	font-size: 24rpx;
	color: #fff;
}

.demo-tag.primary {
	background: #3b82f6;
}

.demo-tag.success {
	background: #10b981;
}

.demo-tag.warning {
	background: #f59e0b;
}

.demo-tag.error {
	background: #ef4444;
}

.demo-rate {
	display: flex;
	gap: 8rpx;
}

.demo-rate-star {
	font-size: 48rpx;
	color: #fbbf24;
}

.demo-popup {
	padding: 24rpx;
	border-radius: 16rpx;
	background: #fff;
	border: 2rpx solid #e2e8f0;
	text-align: center;
}

.demo-popup-text {
	font-size: 26rpx;
	color: #64748b;
	margin-bottom: 20rpx;
}

.demo-popup-btn {
	display: inline-block;
	padding: 16rpx 32rpx;
	border-radius: 999rpx;
	font-size: 26rpx;
	color: #fff;
	background: #2d6a73;
}

.code-box {
	padding: 24rpx;
	border-radius: 20rpx;
	background: #1e293b;
}

.code-title {
	margin-top: 20rpx;
	margin-bottom: 12rpx;
	font-size: 24rpx;
	font-weight: 700;
	color: #94a3b8;
}

.code-title:first-child {
	margin-top: 0;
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

.path-list {
	display: flex;
	flex-direction: column;
	gap: 16rpx;
}

.path-item {
	display: flex;
	align-items: flex-start;
}

.path-index {
	width: 48rpx;
	height: 48rpx;
	border-radius: 50%;
	background: #2d6a73;
	color: #fff;
	font-size: 24rpx;
	font-weight: 700;
	display: flex;
	align-items: center;
	justify-content: center;
	flex-shrink: 0;
}

.path-text {
	flex: 1;
	margin-left: 16rpx;
	font-size: 26rpx;
	line-height: 1.6;
	color: #475569;
	padding-top: 10rpx;
}
</style>