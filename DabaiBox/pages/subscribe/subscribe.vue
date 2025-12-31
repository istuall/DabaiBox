<template>
	<view class="top-bar">
		<view class="selectTitle" @click="toSub()">关注</view>
		<view class="title" @click="toRec()">推荐</view>
	</view>
	<view class="top-bar2">箱友动态</view>
	<view class="content-area">
		<view class="content">
			<image class="userImg" src="/static/logo.png"></image>
			<text class="userNick"s>用户昵称</text>
		</view>
		<view class="content">
			<image class="userImg" src="/static/logo.png"></image>
			<text class="userNick"s>用户昵称</text>
		</view>
		<view class="content">
			<image class="userImg" src="/static/logo.png"></image>
			<text class="userNick"s>用户昵称</text>
		</view>
		<view class="content">
			<image class="userImg" src="/static/logo.png"></image>
			<text class="userNick"s>用户昵称</text>
		</view>
		<view class="content">
			<image class="userImg" src="/static/logo.png"></image>
			<text class="userNick"s>用户昵称</text>
		</view>
		<view class="content">
			<image class="userImg" src="/static/logo.png"></image>
			<text class="userNick"s>用户昵称</text>
		</view>
		<view class="content">
			<image class="userImg" src="/static/logo.png"></image>
			<text class="userNick"s>用户昵称</text>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			
		},
		onLoad() {

		},
		methods: {
			toRec(){
				uni.navigateTo({
					url: '/pages/recommend/recommend',
					success: res => {},
					fail: () => {},
					complete: () => {}
				});
			}
		}
	}
</script>

<style>
	.content{
		display: flex;
		width: 98%;
		height: 100px;
		background-color: pink;
		margin-top: 5px;
		margin-bottom: 5px;
		padding: 5px;
		overflow: hidden;
	}
	.content .userImg{
		width: 32px;
		height: 32px;
		border-radius: 50%;
		margin-left: 3px;
		margin-right: 3px;
	}
	.selectTitle {
		margin: 10px;
		/* background-color: pink; */
		width: auto;
		height: auto;
		font-size: 18px;
		font-weight: 1000;
	}
	.top-bar2 {
		margin: 10px;
		/* background-color: pink; */
		width: auto;
		height: auto;
		font-size: 16px;
		font-weight: 1000;
	}
	.title {
		margin: 10px;
		/* background-color: pink; */
		width: auto;
		height: auto;
		font-size: 15.8px;
	}
	.top-bar {
		position: relative;
		top: 0;
		left: 0;
		width: 100%;
		height: 44px;
		display: flex;
		align-items: center;
		/* justify-content: center; */
		background-color: #fff;
		box-shadow: 0 2px 10px rgba(0,0,0,0.05);
	}
</style>
