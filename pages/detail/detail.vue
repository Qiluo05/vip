<template>
	<view class="container">
		<!-- 平台头部 -->
		<view class="header" :style="{ background: color }">
			<view class="header-icon" v-if="!logo">
				<text>{{ name.charAt(0) }}</text>
			</view>
			<image class="header-logo" v-if="logo" :src="logo" mode="aspectFit" />
			<text class="header-name">{{ name }}</text>
		</view>

		<!-- 套餐列表 -->
		<view class="package-section">
			<text class="section-title">选择套餐</text>
			<view class="package-list">
				<view
					class="package-card"
					v-for="(pkg, index) in packages"
					:key="index"
					:class="{ active: selectedIndex === index }"
					@tap="selectPackage(index)"
				>
					<view class="pkg-left">
						<text class="pkg-name">{{ pkg.name }}</text>
						<text class="pkg-desc">{{ pkg.desc }}</text>
					</view>
					<view class="pkg-right">
						<text class="pkg-price">¥{{ pkg.price }}</text>
						<text class="pkg-original" v-if="pkg.original">¥{{ pkg.original }}</text>
					</view>
					<view class="pkg-tag" v-if="pkg.tag">
						<text>{{ pkg.tag }}</text>
					</view>
				</view>
			</view>
		</view>

		<!-- 充值账号 -->
		<view class="account-section">
			<text class="section-title">充值账号</text>
			<input
				class="account-input"
				type="text"
				v-model="account"
				placeholder="请输入手机号/账号"
				placeholder-style="color: #CCCCCC"
			/>
		</view>

		<!-- 底部结算 -->
		<view class="bottom-bar">
			<view class="total-info">
				<text class="total-label">合计：</text>
				<text class="total-price">¥{{ selectedIndex >= 0 ? packages[selectedIndex].price : '0.00' }}</text>
			</view>
			<view class="submit-btn" :style="{ background: color }" @tap="submitOrder">
				<text>立即充值</text>
			</view>
		</view>
	</view>
</template>

<script>
export default {
	data() {
		return {
			name: '',
			color: '#667eea',
			price: 0,
			logo: '',
			selectedIndex: -1,
			account: '',
			packages: []
		}
	},
	onLoad(options) {
		this.name = decodeURIComponent(options.name || '平台')
		this.color = decodeURIComponent(options.color || '#667eea')
		this.logo = decodeURIComponent(options.logo || '')
		this.price = Number(options.price) || 0
		this.generatePackages()
	},
	methods: {
		generatePackages() {
			const base = this.price
			this.packages = [
				{ name: '1个月', desc: '连续包月', price: base, original: Math.round(base * 1.5) },
				{ name: '3个月', desc: '节省' + Math.round(base * 0.5) + '元', price: Math.round(base * 2.8), original: base * 3, tag: '热销' },
				{ name: '6个月', desc: '节省' + Math.round(base * 1.2) + '元', price: Math.round(base * 5), original: base * 6, tag: '推荐' },
				{ name: '12个月', desc: '节省' + Math.round(base * 3) + '元', price: Math.round(base * 9), original: base * 12, tag: '最划算' }
			]
		},
		selectPackage(index) {
			this.selectedIndex = index
		},
		submitOrder() {
			if (this.selectedIndex < 0) {
				uni.showToast({ title: '请选择套餐', icon: 'none' })
				return
			}
			if (!this.account) {
				uni.showToast({ title: '请输入充值账号', icon: 'none' })
				return
			}
			const pkg = this.packages[this.selectedIndex]
			uni.showModal({
				title: '确认订单',
				content: `${this.name} ${pkg.name} ¥${pkg.price}\n账号：${this.account}`,
				success: (res) => {
					if (res.confirm) {
						uni.showLoading({ title: '下单中...' })
						setTimeout(() => {
							uni.hideLoading()
							uni.showToast({ title: '下单成功', icon: 'success' })
							setTimeout(() => {
								uni.switchTab({ url: '/pages/order/order' })
							}, 1000)
						}, 1500)
					}
				}
			})
		}
	}
}
</script>

<style lang="scss" scoped>
.container {
	min-height: 100vh;
	background: #f0f0f0;
	padding-bottom: 160rpx;
}

/* ========== 头部 ========== */
.header {
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 50rpx 0 60rpx;
}

.header-icon {
	width: 120rpx;
	height: 120rpx;
	border-radius: 28rpx;
	background: rgba(255, 255, 255, 0.2);
	display: flex;
	align-items: center;
	justify-content: center;
	margin-bottom: 18rpx;
}

.header-icon text {
	font-size: 48rpx;
	color: #fff;
	font-weight: 700;
}

.header-logo {
	width: 120rpx;
	height: 120rpx;
	border-radius: 28rpx;
	margin-bottom: 18rpx;
	background: rgba(255, 255, 255, 0.15);
}

.header-name {
	font-size: 34rpx;
	color: #fff;
	font-weight: 700;
	letter-spacing: 1rpx;
}

/* ========== 套餐 ========== */
.section-title {
	font-size: 28rpx;
	font-weight: 700;
	color: #222;
	display: block;
	margin-bottom: 16rpx;
	position: relative;
	padding-left: 18rpx;
}

.section-title::before {
	content: '';
	position: absolute;
	left: 0;
	top: 50%;
	transform: translateY(-50%);
	width: 6rpx;
	height: 28rpx;
	border-radius: 3rpx;
	background: linear-gradient(180deg, #667eea, #764ba2);
}

.package-section {
	padding: 24rpx;
}

.package-list {
	display: flex;
	flex-direction: column;
	gap: 14rpx;
}

.package-card {
	background: #fff;
	border-radius: 16rpx;
	padding: 26rpx 24rpx;
	display: flex;
	align-items: center;
	position: relative;
	border: 3rpx solid transparent;
	box-shadow: 0 1rpx 6rpx rgba(0, 0, 0, 0.04);
}

.package-card.active {
	border-color: #667eea;
	background: #f8f7ff;
}

.pkg-left {
	flex: 1;
}

.pkg-name {
	font-size: 28rpx;
	font-weight: 600;
	color: #222;
	margin-bottom: 6rpx;
	display: block;
}

.pkg-desc {
	font-size: 22rpx;
	color: #999;
}

.pkg-right {
	display: flex;
	flex-direction: column;
	align-items: flex-end;
}

.pkg-price {
	font-size: 34rpx;
	font-weight: 700;
	color: #ff4d4f;
}

.pkg-original {
	font-size: 20rpx;
	color: #ccc;
	text-decoration: line-through;
}

.pkg-tag {
	position: absolute;
	top: 0;
	right: 0;
	background: linear-gradient(135deg, #ff4d4f, #ff7875);
	border-radius: 0 16rpx 0 14rpx;
	padding: 4rpx 14rpx;
}

.pkg-tag text {
	font-size: 18rpx;
	color: #fff;
	font-weight: 600;
}

/* ========== 账号输入 ========== */
.account-section {
	padding: 0 24rpx 24rpx;
}

.account-input {
	background: #fff;
	border-radius: 14rpx;
	padding: 26rpx 24rpx;
	font-size: 26rpx;
	color: #333;
	box-shadow: 0 1rpx 6rpx rgba(0, 0, 0, 0.04);
}

/* ========== 底部结算 ========== */
.bottom-bar {
	position: fixed;
	bottom: 0;
	left: 0;
	right: 0;
	background: #fff;
	padding: 20rpx 24rpx;
	display: flex;
	align-items: center;
	justify-content: space-between;
	box-shadow: 0 -2rpx 16rpx rgba(0, 0, 0, 0.06);
}

.total-info {
	display: flex;
	align-items: baseline;
}

.total-label {
	font-size: 24rpx;
	color: #888;
}

.total-price {
	font-size: 42rpx;
	font-weight: 700;
	color: #ff4d4f;
}

.submit-btn {
	padding: 20rpx 56rpx;
	border-radius: 40rpx;
	background: linear-gradient(135deg, #667eea, #764ba2);
}

.submit-btn text {
	color: #fff;
	font-size: 28rpx;
	font-weight: 700;
}
</style>
