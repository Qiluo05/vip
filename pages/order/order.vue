<template>
	<view class="container">
		<!-- 订单状态筛选 -->
		<view class="tab-bar">
			<view
				class="tab-item"
				v-for="(tab, index) in tabs"
				:key="index"
				:class="{ active: activeTab === index }"
				@tap="switchTab(index)"
			>
				<text>{{ tab }}</text>
			</view>
		</view>

		<!-- 订单列表 -->
		<view class="order-list" v-if="filteredOrders.length > 0">
			<view class="order-card" v-for="(order, index) in filteredOrders" :key="index">
				<view class="order-header">
					<text class="order-platform">{{ order.platform }}</text>
					<text class="order-status" :class="order.statusClass">{{ order.statusText }}</text>
				</view>
				<view class="order-body">
					<view class="order-info">
						<text class="order-package">{{ order.package }}</text>
						<text class="order-account">账号：{{ order.account }}</text>
						<text class="order-time">{{ order.time }}</text>
					</view>
					<text class="order-price">¥{{ order.price }}</text>
				</view>
				<view class="order-footer" v-if="order.status === 0">
					<view class="order-btn cancel" @tap="cancelOrder(order)">
						<text>取消订单</text>
					</view>
					<view class="order-btn pay" @tap="payOrder(order)">
						<text>去支付</text>
					</view>
				</view>
				<view class="order-footer" v-if="order.status === 1">
					<view class="order-btn detail" @tap="viewDetail(order)">
						<text>查看详情</text>
					</view>
				</view>
			</view>
		</view>

		<!-- 空状态 -->
		<view class="empty" v-else>
			<text class="empty-icon">📋</text>
			<text class="empty-text">暂无订单记录</text>
			<view class="empty-btn" @tap="goHome">
				<text>去充值</text>
			</view>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			tabs: ['全部', '待支付', '已完成', '已取消'],
			activeTab: 0,
			orders: [
				{ platform: '爱奇艺', package: '黄金VIP 12个月', account: '138****8888', price: 108, time: '2026-05-18 14:30', status: 1, statusText: '充值成功', statusClass: 'success' },
				{ platform: '腾讯视频', package: 'VIP 3个月', account: '159****6666', price: 48, time: '2026-05-17 10:20', status: 1, statusText: '充值成功', statusClass: 'success' },
				{ platform: '哔哩哔哩', package: '大会员 1个月', account: '186****1234', price: 25, time: '2026-05-19 08:45', status: 0, statusText: '待支付', statusClass: 'pending' },
				{ platform: '芒果TV', package: '影视会员 6个月', account: '177****5555', price: 68, time: '2026-05-15 16:00', status: 2, statusText: '已取消', statusClass: 'cancel' },
				{ platform: '优酷视频', package: 'VIP 1个月', account: '136****9999', price: 16, time: '2026-05-14 20:10', status: 1, statusText: '充值成功', statusClass: 'success' }
			]
		}
	},
	computed: {
		filteredOrders() {
			if (this.activeTab === 0) return this.orders
			return this.orders.filter(o => o.status === this.activeTab - 1)
		}
	},
	methods: {
		switchTab(index) {
			this.activeTab = index
		},
		cancelOrder(order) {
			uni.showModal({
				title: '提示',
				content: '确定取消该订单？',
				success: (res) => {
					if (res.confirm) {
						order.status = 2
						order.statusText = '已取消'
						order.statusClass = 'cancel'
						uni.showToast({ title: '已取消', icon: 'success' })
					}
				}
			})
		},
		payOrder(order) {
			uni.showLoading({ title: '支付中...' })
			setTimeout(() => {
				uni.hideLoading()
				order.status = 1
				order.statusText = '充值成功'
				order.statusClass = 'success'
				uni.showToast({ title: '支付成功', icon: 'success' })
			}, 1500)
		},
		viewDetail(order) {
			uni.showToast({ title: '订单号：' + Math.random().toString(36).substr(2, 10).toUpperCase(), icon: 'none' })
		},
		goHome() {
			uni.switchTab({ url: '/pages/index/index' })
		}
	}
}
</script>

<style lang="scss" scoped>
.container {
	min-height: 100vh;
	background: #F5F5F5;
}

.tab-bar {
	display: flex;
	background: #FFFFFF;
	padding: 0 24rpx;
	position: sticky;
	top: 0;
	z-index: 10;
}

.tab-item {
	flex: 1;
	text-align: center;
	padding: 28rpx 0;
	position: relative;
}

.tab-item text {
	font-size: 28rpx;
	color: #666666;
}

.tab-item.active text {
	color: #667eea;
	font-weight: bold;
}

.tab-item.active::after {
	content: '';
	position: absolute;
	bottom: 0;
	left: 50%;
	transform: translateX(-50%);
	width: 40rpx;
	height: 6rpx;
	background: #667eea;
	border-radius: 3rpx;
}

.order-list {
	padding: 24rpx;
}

.order-card {
	background: #FFFFFF;
	border-radius: 16rpx;
	padding: 28rpx 24rpx;
	margin-bottom: 20rpx;
	box-shadow: 0 2rpx 12rpx rgba(0, 0, 0, 0.06);
}

.order-header {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-bottom: 20rpx;
}

.order-platform {
	font-size: 30rpx;
	font-weight: bold;
	color: #333333;
}

.order-status {
	font-size: 24rpx;
}

.order-status.success {
	color: #07C160;
}

.order-status.pending {
	color: #FF9800;
}

.order-status.cancel {
	color: #999999;
}

.order-body {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-bottom: 20rpx;
}

.order-info {
	display: flex;
	flex-direction: column;
}

.order-package {
	font-size: 28rpx;
	color: #333333;
	margin-bottom: 6rpx;
}

.order-account {
	font-size: 22rpx;
	color: #999999;
	margin-bottom: 4rpx;
}

.order-time {
	font-size: 22rpx;
	color: #CCCCCC;
}

.order-price {
	font-size: 36rpx;
	font-weight: bold;
	color: #FF4D4F;
}

.order-footer {
	display: flex;
	justify-content: flex-end;
	gap: 16rpx;
	border-top: 1rpx solid #F5F5F5;
	padding-top: 20rpx;
}

.order-btn {
	padding: 12rpx 32rpx;
	border-radius: 30rpx;
	border: 1rpx solid #DDDDDD;
}

.order-btn text {
	font-size: 24rpx;
	color: #666666;
}

.order-btn.pay {
	background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	border: none;
}

.order-btn.pay text {
	color: #FFFFFF;
}

.order-btn.detail {
	background: #F0F0F0;
}

.empty {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding-top: 200rpx;
}

.empty-icon {
	font-size: 100rpx;
	margin-bottom: 20rpx;
}

.empty-text {
	font-size: 28rpx;
	color: #999999;
	margin-bottom: 40rpx;
}

.empty-btn {
	background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	padding: 18rpx 60rpx;
	border-radius: 40rpx;
}

.empty-btn text {
	color: #FFFFFF;
	font-size: 28rpx;
}
</style>
