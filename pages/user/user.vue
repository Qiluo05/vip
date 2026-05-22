<template>
	<view class="container">
		<!-- 用户信息 -->
		<view class="user-header">
			<view class="avatar">
				<text>👤</text>
			</view>
			<view class="user-info">
				<text class="username">{{ userInfo.nickname }}</text>
				<text class="user-id">ID: {{ userInfo.id }}</text>
			</view>
			<view class="setting-icon" @tap="goSetting">
				<text>⚙️</text>
			</view>
		</view>

		<!-- 统计卡片 -->
		<view class="stats-card">
			<view class="stat-item" @tap="goOrder(0)">
				<text class="stat-num">{{ stats.total }}</text>
				<text class="stat-label">全部订单</text>
			</view>
			<view class="stat-item" @tap="goOrder(1)">
				<text class="stat-num">{{ stats.pending }}</text>
				<text class="stat-label">待支付</text>
			</view>
			<view class="stat-item" @tap="goOrder(2)">
				<text class="stat-num">{{ stats.done }}</text>
				<text class="stat-label">已完成</text>
			</view>
			<view class="stat-item">
				<text class="stat-num">¥{{ stats.saved }}</text>
				<text class="stat-label">已省金额</text>
			</view>
		</view>

		<!-- 功能菜单 -->
		<view class="menu-section">
			<view class="menu-item" v-for="(menu, index) in menus" :key="index" @tap="handleMenu(menu)">
				<view class="menu-left">
					<text class="menu-icon">{{ menu.icon }}</text>
					<text class="menu-name">{{ menu.name }}</text>
				</view>
				<text class="menu-arrow">›</text>
			</view>
		</view>

		<!-- 联系客服 -->
		<view class="contact-btn" @tap="contactService">
			<text>💬 联系客服</text>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			userInfo: {
				nickname: '会员用户',
				id: 'VIP' + Math.random().toString(36).substr(2, 8).toUpperCase()
			},
			stats: {
				total: 12,
				pending: 2,
				done: 9,
				saved: 268
			},
			menus: [
				{ icon: '🎫', name: '优惠券', action: 'coupon' },
				{ icon: '💰', name: '余额充值', action: 'recharge' },
				{ icon: '👥', name: '邀请好友', action: 'invite' },
				{ icon: '📦', name: '充值卡兑换', action: 'exchange' },
				{ icon: '❓', name: '常见问题', action: 'faq' },
				{ icon: '📜', name: '用户协议', action: 'agreement' },
				{ icon: '🔒', name: '隐私政策', action: 'privacy' },
				{ icon: 'ℹ️', name: '关于我们', action: 'about' }
			]
		}
	},
	methods: {
		goOrder(tab) {
			uni.switchTab({ url: '/pages/order/order' })
		},
		goSetting() {
			uni.showToast({ title: '设置功能开发中', icon: 'none' })
		},
		handleMenu(menu) {
			const actions = {
				coupon: '暂无可用优惠券',
				recharge: '余额充值开发中',
				invite: '邀请功能开发中',
				exchange: '兑换功能开发中',
				faq: '常见问题整理中',
				agreement: '用户协议',
				privacy: '隐私政策',
				about: '视频会员充值 v1.0.0'
			}
			uni.showToast({ title: actions[menu.action] || '功能开发中', icon: 'none' })
		},
		contactService() {
			uni.showModal({
				title: '联系客服',
				content: '客服电话：400-888-8888\n工作时间：9:00-21:00',
				showCancel: false
			})
		}
	}
}
</script>

<style lang="scss" scoped>
.container {
	min-height: 100vh;
	background: #F5F5F5;
}

.user-header {
	background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	padding: 60rpx 30rpx 50rpx;
	display: flex;
	align-items: center;
}

.avatar {
	width: 110rpx;
	height: 110rpx;
	border-radius: 50%;
	background: rgba(255, 255, 255, 0.25);
	display: flex;
	align-items: center;
	justify-content: center;
	margin-right: 24rpx;
}

.avatar text {
	font-size: 50rpx;
}

.user-info {
	flex: 1;
	display: flex;
	flex-direction: column;
}

.username {
	font-size: 34rpx;
	font-weight: bold;
	color: #FFFFFF;
	margin-bottom: 6rpx;
}

.user-id {
	font-size: 22rpx;
	color: rgba(255, 255, 255, 0.7);
}

.setting-icon {
	padding: 10rpx;
}

.setting-icon text {
	font-size: 40rpx;
}

.stats-card {
	margin: -30rpx 24rpx 24rpx;
	background: #FFFFFF;
	border-radius: 16rpx;
	padding: 30rpx 0;
	display: flex;
	box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.08);
}

.stat-item {
	flex: 1;
	display: flex;
	flex-direction: column;
	align-items: center;
}

.stat-num {
	font-size: 36rpx;
	font-weight: bold;
	color: #333333;
	margin-bottom: 8rpx;
}

.stat-label {
	font-size: 22rpx;
	color: #999999;
}

.menu-section {
	margin: 0 24rpx;
	background: #FFFFFF;
	border-radius: 16rpx;
	overflow: hidden;
}

.menu-item {
	display: flex;
	align-items: center;
	justify-content: space-between;
	padding: 30rpx 24rpx;
	border-bottom: 1rpx solid #F5F5F5;
}

.menu-item:last-child {
	border-bottom: none;
}

.menu-left {
	display: flex;
	align-items: center;
}

.menu-icon {
	font-size: 36rpx;
	margin-right: 20rpx;
}

.menu-name {
	font-size: 28rpx;
	color: #333333;
}

.menu-arrow {
	font-size: 36rpx;
	color: #CCCCCC;
}

.contact-btn {
	margin: 40rpx 24rpx;
	background: #FFFFFF;
	border-radius: 16rpx;
	padding: 28rpx;
	text-align: center;
}

.contact-btn text {
	font-size: 28rpx;
	color: #667eea;
}
</style>
