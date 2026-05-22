<template>
	<view class="vip-page">
		<!-- 顶部标题栏 -->
		<view class="top-bar">
			<text class="top-bar-title">VIP会员充值</text>
		</view>

		<!-- Banner 轮播 -->
		<div class="banner">
			<swiper class="swiper" :autoplay="true" :interval="3500" :duration="600" circular indicator-dots indicator-color="rgba(255,255,255,0.4)" indicator-active-color="#fff">
				<swiper-item v-for="(ban, i) in banners" :key="i">
					<view class="banner-item" :style="{ background: ban.bg }">
						<text class="banner-title">{{ ban.title }}</text>
						<text class="banner-subtitle">{{ ban.subtitle }}</text>
					</view>
				</swiper-item>
			</swiper>
		</div>

		<!-- 会员分类卡片区 -->
		<div class="cardview">

			<!-- 影视会员 -->
			<div class="vipView">
				<div class="topname">
					<span class="topname-text">影视会员</span>
				</div>
				<div class="subVipview">
					<div
						class="vipList"
						v-for="item in videoVips"
						:key="item.id"
						@tap="goDetail(item)"
					>
						<div class="vipList-img-wrap">
							<image class="vip-logo" :src="item.logo" mode="aspectFit" />
						</div>
						<span class="vip-name">{{ item.name }}</span>
					</div>
				</div>
			</div>

			<!-- 音频娱乐 -->
			<div class="vipView">
				<div class="topname">
					<span class="topname-text">音频娱乐</span>
				</div>
				<div class="subVipview">
					<div
						class="vipList"
						v-for="item in audioVips"
						:key="item.id"
						@tap="goDetail(item)"
					>
						<div class="vipList-img-wrap">
							<image class="vip-logo" :src="item.logo" mode="aspectFit" />
						</div>
						<span class="vip-name">{{ item.name }}</span>
					</div>
				</div>
			</div>

			<!-- 其他会员 -->
			<div class="vipView">
				<div class="topname">
					<span class="topname-text">其他会员</span>
				</div>
				<div class="subVipview">
					<div
						class="vipList"
						v-for="item in otherVips"
						:key="item.id"
						@tap="goDetail(item)"
					>
						<div class="vipList-img-wrap">
							<image class="vip-logo" :src="item.logo" mode="aspectFit" />
						</div>
						<span class="vip-name">{{ item.name }}</span>
					</div>
				</div>
			</div>

			<!-- 生活服务 -->
			<div class="vipView">
				<div class="topname">
					<span class="topname-text">生活服务</span>
				</div>
				<div class="subVipview">
					<div
						class="vipList"
						v-for="item in lifeVips"
						:key="item.id"
						@tap="goDetail(item)"
					>
						<div class="vipList-img-wrap">
							<image class="vip-logo" :src="item.logo" mode="aspectFit" />
						</div>
						<span class="vip-name">{{ item.name }}</span>
					</div>
				</div>
			</div>

			<!-- 购物优惠 -->
			<div class="vipView">
				<div class="topname">
					<span class="topname-text">购物优惠</span>
				</div>
				<div class="subVipview">
					<div
						class="vipList"
						v-for="item in shopVips"
						:key="item.id"
						@tap="goDetail(item)"
					>
						<div class="vipList-img-wrap">
							<image class="vip-logo" :src="item.logo" mode="aspectFit" />
						</div>
						<span class="vip-name">{{ item.name }}</span>
					</div>
				</div>
			</div>

			<!-- 学习阅读 -->
			<div class="vipView">
				<div class="topname">
					<span class="topname-text">学习阅读</span>
				</div>
				<div class="subVipview">
					<div
						class="vipList"
						v-for="item in studyVips"
						:key="item.id"
						@tap="goDetail(item)"
					>
						<div class="vipList-img-wrap">
							<image class="vip-logo" :src="item.logo" mode="aspectFit" />
						</div>
						<span class="vip-name">{{ item.name }}</span>
					</div>
				</div>
			</div>

		</div>

		<!-- Footer -->
		<div class="footer">
			<p>会员由第三方平台授权充值，售后请联系对应平台</p>
		</div>
	</view>
</template>

<script>
export default {
	data() {
		return {
			banners: [
				{ bg: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)', title: '全网VIP特惠充值', subtitle: '低至3折起' },
				{ bg: 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)', title: '影视音频会员', subtitle: '一站式充值' },
				{ bg: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)', title: '生活学习会员', subtitle: '优惠多多' }
			],
			videoVips: [
				{ id: '002_1', name: '1905电影网', logo: 'https://image.quanma51.com/self/video/logos/1905%E7%94%B5%E5%BD%B1%E7%BD%91%7C%E5%AD%A3%E5%8D%A1!img', color: '#E60012' },
				{ id: '002_2', name: '乐视', logo: 'https://image.quanma51.com/self/video/logos/%E4%B9%90%E8%A7%86!img', color: '#00A0E9' },
				{ id: '002_3', name: '优酷视频', logo: 'https://image.quanma51.com/self/video/logos/%E4%BC%98%E9%85%B7%E8%A7%86%E9%A2%91%7C12%E4%B8%AA%E6%9C%88!img', color: '#00A0E9' },
				{ id: '002_4', name: '华为视频', logo: 'https://image.quanma51.com/self/video/logos/%E5%8D%8E%E4%B8%BA%E8%A7%86%E9%A2%91!img', color: '#FF6B35' },
				{ id: '002_5', name: '咪咕视频', logo: 'https://image.quanma51.com/self/video/logos/%E5%92%AA%E5%92%95%E8%A7%86%E9%A2%91%7C%E5%8D%8A%E5%B9%B4%E5%8D%A1!img', color: '#00A0E9' },
				{ id: '002_6', name: '哔哩哔哩', logo: 'https://image.quanma51.com/self/video/logos/%E5%93%94%E5%93%A9%E5%93%94%E5%93%A9%7C%E5%AD%A3%E5%8D%A1!img', color: '#FB7299' },
				{ id: '002_7', name: '埋堆堆', logo: 'https://image.quanma51.com/self/video/logos/%E5%9F%8B%E5%A0%86%E5%A0%86!img', color: '#FF6B35' },
				{ id: '002_8', name: '央视频', logo: 'https://image.quanma51.com/self/video/logos/%E5%A4%AE%E8%A7%86%E9%A2%91!img', color: '#E60012' },
				{ id: '002_9', name: '小米影视', logo: 'https://image.quanma51.com/self/video/logos/%E5%B0%8F%E7%B1%B3%E5%BD%B1%E8%A7%86!img', color: '#FF6900' },
				{ id: '002_10', name: '搜狐视频', logo: 'https://image.quanma51.com/self/video/logos/%E6%90%9C%E7%8B%90%E8%A7%86%E9%A2%91%7C%E5%8D%8A%E5%B9%B4!img', color: '#E60012' },
				{ id: '002_11', name: '爱奇艺视频', logo: 'https://image.quanma51.com/self/video/logos/%E7%88%B1%E5%A5%87%E8%89%BA%E8%A7%86%E9%A2%91%7C12%E4%B8%AA%E6%9C%88!img', color: '#00BE3D' },
				{ id: '002_12', name: '腾讯体育', logo: 'https://image.quanma51.com/self/video/logos/%E8%85%BE%E8%AE%AF%E4%BD%93%E8%82%B2%7C%E6%9C%88%E5%8D%A1!img', color: '#00A0E9' },
				{ id: '002_13', name: '腾讯动漫', logo: 'https://image.quanma51.com/self/video/logos/%E8%85%BE%E8%AE%AF%E5%8A%A8%E6%BC%AB!img', color: '#00A0E9' },
				{ id: '002_14', name: '腾讯视频', logo: 'https://image.quanma51.com/self/video/logos/%E8%85%BE%E8%AE%AF%E8%A7%86%E9%A2%91%7C12%E4%B8%AA%E6%9C%88%EF%BC%88QQ%E5%8F%B7%EF%BC%89!img', color: '#FF6B35' },
				{ id: '002_15', name: '芒果视频', logo: 'https://image.quanma51.com/self/video/logos/%E8%8A%92%E6%9E%9C%E8%A7%86%E9%A2%91%7C%E4%B8%89%E5%A4%A9!img', color: '#FF5C38' },
				{ id: '002_16', name: '风行影视', logo: 'https://image.quanma51.com/self/video/logos/%E9%A3%8E%E8%A1%8C%E5%BD%B1%E8%A7%86!img', color: '#00A0E9' }
			],
			audioVips: [
				{ id: '003_1', name: 'QQ音乐', logo: 'https://image.quanma51.com/self/video/logos/QQ%E9%9F%B3%E4%B9%90%7C12%E4%B8%AA%E6%9C%88!img', color: '#00BE3D' },
				{ id: '003_2', name: '华为音乐', logo: 'https://image.quanma51.com/self/video/logos/%E5%8D%8E%E4%B8%BA%E9%9F%B3%E4%B9%90!img', color: '#FF6B35' },
				{ id: '003_3', name: '喜马拉雅', logo: 'https://image.quanma51.com/self/video/logos/%E5%96%9C%E9%A9%AC%E6%8B%89%E9%9B%85!img', color: '#E60012' },
				{ id: '003_4', name: '小米K歌', logo: 'https://image.quanma51.com/self/video/logos/%E5%B0%8F%E7%B1%B3K%E6%AD%8C%7C%E5%AD%A3%E5%8D%A1!img', color: '#FF6900' },
				{ id: '003_5', name: '快手', logo: 'https://image.quanma51.com/self/video/logos/%E5%BF%AB%E6%89%8B%7C1%E4%B8%AA%E6%9C%88!img', color: '#FF6B35' },
				{ id: '003_6', name: '抖音', logo: 'https://image.quanma51.com/self/video/logos/%E6%8A%96%E9%9F%B3%7C1%E4%B8%AA%E6%9C%88!img', color: '#161823' },
				{ id: '003_7', name: '新浪微博', logo: 'https://image.quanma51.com/self/video/logos/%E6%96%B0%E6%B5%AA%E5%BE%AE%E5%8D%9A!img', color: '#E60012' },
				{ id: '003_8', name: '晋江', logo: 'https://image.quanma51.com/self/video/logos/%E6%99%8B%E6%B1%9F!img', color: '#00A0E9' },
				{ id: '003_9', name: '汽水音乐', logo: 'https://image.quanma51.com/self/video/logos/%E6%B1%BD%E6%B0%B4%E9%9F%B3%E4%B9%90!img', color: '#00A0E9' },
				{ id: '003_10', name: '网易云音乐', logo: 'https://image.quanma51.com/self/video/logos/%E7%BD%91%E6%98%93%E4%BA%91%E9%9F%B3%E4%B9%90!img', color: '#E60012' },
				{ id: '003_11', name: '蜻蜓FM', logo: 'https://image.quanma51.com/self/video/logos/%E8%9C%BB%E8%9C%93FM%7C%E5%AD%A3%E5%8D%A1!img', color: '#00A0E9' },
				{ id: '003_12', name: '酷我音乐', logo: 'https://image.quanma51.com/self/video/logos/%E9%85%B7%E6%88%91%E9%9F%B3%E4%B9%90!img', color: '#00A0E9' },
				{ id: '003_13', name: '酷狗音乐', logo: 'https://image.quanma51.com/self/video/logos/%E9%85%B7%E7%8B%97%E9%9F%B3%E4%B9%90!img', color: '#00A0E9' }
			],
			otherVips: [
				{ id: '004_1', name: '360AI云盘', logo: 'https://image.quanma51.com/self/video/logos/360AI%E4%BA%91%E7%9B%98!img', color: '#00A0E9' },
				{ id: '004_2', name: 'e袋洗', logo: 'https://image.quanma51.com/self/video/logos/e%E8%A2%8B%E6%B4%97!img', color: '#00BE3D' },
				{ id: '004_3', name: 'KEEP', logo: 'https://image.quanma51.com/self/video/logos/KEEP%7C%E5%AD%A3%E5%8D%A1!img', color: '#333333' },
				{ id: '004_4', name: 'UC浏览器', logo: 'https://image.quanma51.com/self/video/logos/UC!img', color: '#00A0E9' },
				{ id: '004_5', name: '丰巢', logo: 'https://image.quanma51.com/self/video/logos/%E4%B8%B0%E5%B7%A2!img', color: '#00A0E9' },
				{ id: '004_6', name: '乐刻运动', logo: 'https://image.quanma51.com/self/video/logos/%E4%B9%90%E5%88%BBLITTA%E8%BF%90%E5%8A%A8!img', color: '#FF6B35' },
				{ id: '004_7', name: '亚朵会员', logo: 'https://image.quanma51.com/self/video/logos/%E4%BA%9A%E6%9C%B5%E4%BC%9A%E5%91%98!img', color: '#00A0E9' },
				{ id: '004_8', name: '京东PLUS', logo: 'https://image.quanma51.com/self/video/logos/%E4%BA%AC%E4%B8%9CPLUS!img', color: '#E60012' },
				{ id: '004_9', name: '剪映', logo: 'https://image.quanma51.com/self/video/logos/%E5%89%AA%E6%98%A0!img', color: '#161823' },
				{ id: '004_10', name: '即梦', logo: 'https://image.quanma51.com/self/video/logos/%E5%8D%B3%E6%A2%A6!img', color: '#00A0E9' },
				{ id: '004_11', name: '喵喵', logo: 'https://image.quanma51.com/self/video/logos/%E5%92%95%E5%92%9A!img', color: '#FF6900' },
				{ id: '004_12', name: '唯品会', logo: 'https://image.quanma51.com/self/video/logos/%E5%94%AF%E5%93%81%E4%BC%9A!img', color: '#E60012' },
				{ id: '004_13', name: '天猫', logo: 'https://image.quanma51.com/self/video/logos/%E5%A4%A9%E7%8C%AB!img', color: '#FF6B35' },
				{ id: '004_14', name: '夸克', logo: 'https://image.quanma51.com/self/video/logos/%E5%A4%B8%E5%85%8B!img', color: '#00A0E9' },
				{ id: '004_15', name: '奇游加速器', logo: 'https://image.quanma51.com/self/video/logos/%E5%A5%87%E6%B8%B8%E5%8A%A0%E9%80%9F%E5%99%A8!img', color: '#00A0E9' },
				{ id: '004_16', name: '屈臣氏', logo: 'https://image.quanma51.com/self/video/logos/%E5%B1%88%E8%87%A3%E6%B0%8F!img', color: '#00BE3D' },
				{ id: '004_17', name: '怪兽充电', logo: 'https://image.quanma51.com/self/video/logos/%E6%80%AA%E5%85%BD%E5%85%85%E7%94%B5!img', color: '#00A0E9' },
				{ id: '004_18', name: '每日瑜伽', logo: 'https://image.quanma51.com/self/video/logos/%E6%AF%8F%E6%97%A5%E7%91%9C%E4%BC%BD!img', color: '#00BE3D' },
				{ id: '004_19', name: '浩辰CAD看图王', logo: 'https://image.quanma51.com/self/video/logos/%E6%B5%A9%E8%BE%B0cad%E7%9C%8B%E5%9B%BE%E7%8E%8B!img', color: '#00A0E9' },
				{ id: '004_20', name: '特来电', logo: 'https://image.quanma51.com/self/video/logos/%E7%89%B9%E6%9D%A5%E7%94%B5!img', color: '#00A0E9' },
				{ id: '004_21', name: '百度网盘', logo: 'https://image.quanma51.com/self/video/logos/%E7%99%BE%E5%BA%A6%E7%BD%91%E7%9B%98!img', color: '#00A0E9' },
				{ id: '004_22', name: '美图秀秀', logo: 'https://image.quanma51.com/self/video/logos/%E7%BE%8E%E5%9B%BE%E7%A7%80%E7%A7%80!img', color: '#FF6B35' },
				{ id: '004_23', name: '美图', logo: 'https://image.quanma51.com/self/video/logos/%E7%BE%8E%E6%9F%9A!img', color: '#FF6B35' },
				{ id: '004_24', name: '迅雷', logo: 'https://image.quanma51.com/self/video/logos/%E8%BF%85%E9%9B%B7%7C%E4%B8%AA%E4%BA%BA%E4%BC%9A%E5%91%98!img', color: '#00A0E9' },
				{ id: '004_25', name: '醒图', logo: 'https://image.quanma51.com/self/video/logos/%E9%86%92%E5%9B%BE!img', color: '#161823' },
				{ id: '004_26', name: '雷神加速器', logo: 'https://image.quanma51.com/self/video/logos/%E9%9B%B7%E7%A5%9E%E5%8A%A0%E9%80%9F%E5%99%A8!img', color: '#00A0E9' }
			],
			lifeVips: [
				{ id: '005_1', name: '京东', logo: 'https://image.quanma51.com/self/video/logos/%E4%BA%AC%E4%B8%9C!img', color: '#E60012' },
				{ id: '005_2', name: '淘宝天猫', logo: 'https://image.quanma51.com/self/video/logos/%E6%B7%98%E5%AE%9D%E5%A4%A9%E7%8C%AB!img', color: '#FF6B35' },
				{ id: '005_3', name: '滴滴', logo: 'https://image.quanma51.com/self/video/logos/%E6%BB%B4%E6%BB%B4!img', color: '#FF6B35' },
				{ id: '005_4', name: '美团外卖', logo: 'https://image.quanma51.com/self/video/logos/%E7%BE%8E%E5%9B%A2%E5%A4%96%E5%8D%96!img', color: '#FF6B35' },
				{ id: '005_5', name: '美团买菜', logo: 'https://image.quanma51.com/self/video/logos/%E7%BE%8E%E5%9B%A2%E4%B9%B0%E8%8F%9C!img', color: '#00BE3D' },
				{ id: '005_6', name: '青桔单车', logo: 'https://image.quanma51.com/self/video/logos/%E9%9D%92%E6%A1%94%E5%8D%95%E8%BD%A6!img', color: '#00BE3D' },
				{ id: '005_7', name: '饿了么', logo: 'https://image.quanma51.com/self/video/logos/%E9%A5%BF%E4%BA%86%E4%B9%88!img', color: '#00A0E9' },
				{ id: '005_8', name: '高德地图', logo: 'https://image.quanma51.com/self/video/logos/%E9%AB%98%E5%BE%B7%E5%9C%B0%E5%9B%BE!img', color: '#00A0E9' }
			],
			shopVips: [
				{ id: '006_1', name: 'QQ阅读', logo: 'https://image.quanma51.com/self/video/logos/QQ%E9%98%85%E8%AF%BB%7C%E5%AD%A3%E5%8D%A1!img', color: '#00A0E9' },
				{ id: '006_2', name: 'WPS', logo: 'https://image.quanma51.com/self/video/logos/WPS%7C1%E4%B8%AA%E6%9C%88!img', color: '#E60012' },
				{ id: '006_3', name: '书旗小说', logo: 'https://image.quanma51.com/self/video/logos/%E4%B9%A6%E6%97%97%E5%B0%8F%E8%AF%B4!img', color: '#00A0E9' },
				{ id: '006_4', name: '凯叔讲故事', logo: 'https://image.quanma51.com/self/video/logos/%E5%87%AF%E5%8F%94%E8%AE%B2%E6%95%85%E4%BA%8B!img', color: '#FF6B35' },
				{ id: '006_5', name: '咪咕阅读', logo: 'https://image.quanma51.com/self/video/logos/%E5%92%AA%E5%92%95%E9%98%85%E8%AF%BB!img', color: '#00A0E9' },
				{ id: '006_6', name: '得到', logo: 'https://image.quanma51.com/self/video/logos/%E5%BE%97%E5%88%B0!img', color: '#E60012' },
				{ id: '006_7', name: '快兔', logo: 'https://image.quanma51.com/self/video/logos/%E5%BF%AB%E5%85%94!img', color: '#00A0E9' },
				{ id: '006_8', name: '快看漫画', logo: 'https://image.quanma51.com/self/video/logos/%E5%BF%AB%E7%9C%8B%E6%BC%AB%E7%94%BB!img', color: '#FF6B35' },
				{ id: '006_9', name: '懒人听书', logo: 'https://image.quanma51.com/self/video/logos/%E6%87%92%E4%BA%BA%E5%90%AC%E4%B9%A6!img', color: '#00A0E9' },
				{ id: '006_10', name: '掌阅', logo: 'https://image.quanma51.com/self/video/logos/%E6%8E%8C%E9%98%85%7C%E5%AD%A3%E5%8D%A1!img', color: '#00A0E9' },
				{ id: '006_11', name: '知乎', logo: 'https://image.quanma51.com/self/video/logos/%E7%9F%A5%E4%B9%8E!img', color: '#00A0E9' },
				{ id: '006_12', name: '豆瓣阅读', logo: 'https://image.quanma51.com/self/video/logos/%E8%B1%86%E7%93%A3%E9%98%85%E8%AF%BB!img', color: '#00BE3D' }
			],
			studyVips: [
				{ id: '007_1', name: 'QQ阅读', logo: 'https://image.quanma51.com/self/video/logos/QQ%E9%98%85%E8%AF%BB%7C%E5%AD%A3%E5%8D%A1!img', color: '#00A0E9' },
				{ id: '007_2', name: 'WPS', logo: 'https://image.quanma51.com/self/video/logos/WPS%7C1%E4%B8%AA%E6%9C%88!img', color: '#E60012' },
				{ id: '007_3', name: '书旗小说', logo: 'https://image.quanma51.com/self/video/logos/%E4%B9%A6%E6%97%97%E5%B0%8F%E8%AF%B4!img', color: '#00A0E9' },
				{ id: '007_4', name: '凯叔讲故事', logo: 'https://image.quanma51.com/self/video/logos/%E5%87%AF%E5%8F%94%E8%AE%B2%E6%95%85%E4%BA%8B!img', color: '#FF6B35' },
				{ id: '007_5', name: '咪咕阅读', logo: 'https://image.quanma51.com/self/video/logos/%E5%92%AA%E5%92%95%E9%98%85%E8%AF%BB!img', color: '#00A0E9' },
				{ id: '007_6', name: '得到', logo: 'https://image.quanma51.com/self/video/logos/%E5%BE%97%E5%88%B0!img', color: '#E60012' },
				{ id: '007_7', name: '快兔', logo: 'https://image.quanma51.com/self/video/logos/%E5%BF%AB%E5%85%94!img', color: '#00A0E9' },
				{ id: '007_8', name: '快看漫画', logo: 'https://image.quanma51.com/self/video/logos/%E5%BF%AB%E7%9C%8B%E6%BC%AB%E7%94%BB!img', color: '#FF6B35' },
				{ id: '007_9', name: '懒人听书', logo: 'https://image.quanma51.com/self/video/logos/%E6%87%92%E4%BA%BA%E5%90%AC%E4%B9%A6!img', color: '#00A0E9' },
				{ id: '007_10', name: '掌阅', logo: 'https://image.quanma51.com/self/video/logos/%E6%8E%8C%E9%98%85%7C%E5%AD%A3%E5%8D%A1!img', color: '#00A0E9' },
				{ id: '007_11', name: '知乎', logo: 'https://image.quanma51.com/self/video/logos/%E7%9F%A5%E4%B9%8E!img', color: '#00A0E9' },
				{ id: '007_12', name: '豆瓣阅读', logo: 'https://image.quanma51.com/self/video/logos/%E8%B1%86%E7%93%A3%E9%98%85%E8%AF%BB!img', color: '#00BE3D' }
			]
		}
	},
	methods: {
		goDetail(item) {
			uni.navigateTo({
				url: `/pages/detail/detail?id=${item.id}&name=${encodeURIComponent(item.name)}&logo=${encodeURIComponent(item.logo)}&color=${encodeURIComponent(item.color)}`
			})
		}
	}
}
</script>

<style lang="scss" scoped>
/* ========== 全局 ========== */
.vip-page {
	background: #f0f0f0;
	min-height: 100vh;
	font-family: -apple-system, 'PingFang SC', 'Helvetica Neue', sans-serif;
}

	/* ========== 顶部标题栏 ========== */
	.top-bar {
		display: flex;
		align-items: center;
		justify-content: center;
		background: #FFFFFF;
		padding: 0 24rpx;
		height: 88rpx;
		position: relative;
	}

	.top-bar-title {
		font-size: 34rpx;
		font-weight: bold;
		color: #333333;
	}

	/* ========== Banner 轮播 ========== */
	.banner {
	width: 100%;
	height: 300rpx;
	position: relative;
}

.swiper {
	width: 100%;
	height: 100%;
}

.banner-item {
	width: 100%;
	height: 100%;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
}

.banner-title {
	font-size: 42rpx;
	font-weight: 700;
	color: #fff;
	margin-bottom: 14rpx;
	letter-spacing: 2rpx;
}

.banner-subtitle {
	font-size: 24rpx;
	color: rgba(255, 255, 255, 0.8);
	letter-spacing: 1rpx;
}

/* ========== 会员分类区 ========== */
.cardview {
	padding: 0 24rpx 40rpx;
}

/* 分类标题 */
.vipView {
	margin-top: 28rpx;
}

.topname {
	padding: 0 0 16rpx;
}

.topname-text {
	font-size: 30rpx;
	font-weight: 700;
	color: #222;
	position: relative;
	padding-left: 20rpx;
}

.topname-text::before {
	content: '';
	position: absolute;
	left: 0;
	top: 50%;
	transform: translateY(-50%);
	width: 8rpx;
	height: 32rpx;
	border-radius: 4rpx;
	background: linear-gradient(180deg, #667eea, #764ba2);
}

/* 网格布局 */
.subVipview {
	display: flex;
	flex-wrap: wrap;
	justify-content: center;
		margin: 0 -8rpx;
}

/* 单个卡片 */
.vipList {
	width: calc(25% - 30rpx);
	margin: 8rpx;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: flex-start;
	background: #fff;
	border-radius: 16rpx;
	padding: 16rpx 4rpx 12rpx;
	box-shadow: 0 1rpx 6rpx rgba(0, 0, 0, 0.04);
	transition: transform 0.15s;
}

.vipList:active {
	transform: scale(0.95);
}

/* Logo 图片容器 */
.vipList-img-wrap {
	width: 45rpx;
	height: 45rpx;
	border-radius: 20rpx;
	overflow: hidden;
	margin-bottom: 14rpx;
	background: #f8f8f8;
	display: flex;
	align-items: center;
	justify-content: center;
}

.vip-logo {
	width: 60rpx;
	height: 60rpx;
}

/* 平台名称 */
.vip-name {
	font-size: 22rpx;
	color: #555;
	text-align: center;
	line-height: 1.4;
	white-space: nowrap;
	overflow: hidden;
	text-overflow: ellipsis;
	width: 100%;
}

/* ========== Footer ========== */
.footer {
	text-align: center;
	padding: 30rpx 40rpx 50rpx;
}

.footer p {
	font-size: 20rpx;
	color: #bbb;
}
</style>
