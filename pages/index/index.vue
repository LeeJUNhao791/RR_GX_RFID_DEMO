<template>
	<view class="content">
		<!-- 导航式跳转 -->
		<navigator open-type="switchTab" url="pages/readAndWrite/readAndWrite?tagInfoList=['你好']">传参</navigator>

		<view class="fixed-header">
			<text class="header-item header-index">序号</text>
			<text class="header-item header-epc">EPC</text>
			<text class="header-item header-count">次数</text>
		</view>

		<scroll-view class="tag-scroll" :style="{ 'margin-top': fixedHeaderHeight + 'px' }" scroll-y @scroll="handleScroll">
			<!-- 虚拟滚动容器 -->
			<view :style="{ height: tagInfoList.length * itemHeight + 'px', position: 'relative' }">
				<!-- 只渲染可见的标签项 -->
				<view v-for="(item, index) in visibleTagList" :key="item.epc" 
					class="tag-info" 
					:style="{ 
						position: 'absolute', 
						top: (visibleStart + index) * itemHeight + 'px',
						width: '100%',
						height: itemHeight + 'px'
					}">
					<!-- 显示序号、epc和次数 -->
					<text class="header-item-two data-index"> {{ visibleStart + index + 1 }} </text>
					<text class="header-item-two data-epc"> {{ item.epc }} </text>
					<text class="header-item-two data-count"> {{ item.count }} </text>
				</view>
			</view>
		</scroll-view>

		<view class="button-container">
			<button class="button" :class="{ 'button-disabled': isConnected }" type="primary" :disabled="isConnected" @click="connect">上电</button>
			<button class="button" :class="{ 'button-disabled': !isConnected || isStarted }" type="primary" :disabled="!isConnected || isStarted" @click="startRead">开始存盘</button>
			<button class="button" :class="{ 'button-disabled': !isConnected || !isStarted }" type="primary" :disabled="!isConnected || !isStarted" @click="stopRead">停止存盘</button>
			<button class="button" :class="{ 'button-disabled': !isConnected }" type="primary" :disabled="!isConnected" @click="close">下电</button>
			<button class="button" type="primary" @click="clear">清空</button>
		</view>
	</view>
</template>

<script setup>
// 引入Vue3组合式API
import { ref, onMounted, onUnmounted, computed } from 'vue'

// 获取原生插件
const reader = uni.requireNativePlugin('reader_module')
const globalEvent = uni.requireNativePlugin('globalEvent') // 回调事件

// 定义响应式数据
const tagInfoList = ref([]) // 标签信息列表
const fixedHeaderHeight = ref(50) // 固定表头高度，减少间隔
const innerAudioContext = ref(null) // 音频上下文
const isStarted = ref(false) // 是否已开始读标签
const isConnected = ref(false) // 是否已上电成功

// 虚拟滚动优化 - 只渲染可见项目
const visibleStart = ref(0) // 可见区域开始索引
const visibleEnd = ref(20) // 可见区域结束索引
const itemHeight = 50 // 每个项目的高度
const containerHeight = ref(0) // 容器高度

// 计算可见的标签列表
const visibleTagList = computed(() => {
	return tagInfoList.value.slice(visibleStart.value, visibleEnd.value)
})

// 虚拟滚动处理
const handleScroll = (e) => {
	const scrollTop = e.detail.scrollTop
	const start = Math.floor(scrollTop / itemHeight)
	const end = Math.min(start + Math.ceil(containerHeight.value / itemHeight) + 5, tagInfoList.value.length)
	
	visibleStart.value = start
	visibleEnd.value = end
}

// 数据压缩和内存优化
const compressTagData = (data) => {
	// 压缩标签数据，减少内存占用
	return data.map(tag => ({
		e: tag.epc, // 使用短属性名
		c: tag.count // 使用短属性名
	}))
}

const decompressTagData = (compressedData) => {
	// 解压缩标签数据
	return compressedData.map(tag => ({
		epc: tag.e,
		count: tag.c
	}))
}

// 回调事件注册句柄，便于卸载
let onDataCBHandler = null
let onConnectStateHandler = null
let onDisConnectStateHandler = null
let onReadTidDataHandler = null

// 页面加载时注册事件
onMounted(() => {
	// 加载已保存的压缩数据
	try {
		uni.getStorage({
			key: 'skey',
			success: (res) => {
				if (res.data && res.data.data) {
					// 解压缩数据
					tagInfoList.value = decompressTagData(res.data.data)
					console.log('已加载压缩数据:', tagInfoList.value.length, '个标签')
				}
			},
			fail: (err) => {
				// 存储数据不存在是正常情况，不需要报错
				if (err.code === -3) {
					console.log('首次运行，无历史数据')
				} else {
					console.log('加载数据失败:', err)
				}
			}
		})
	} catch (loadErr) {
		console.log('数据加载异常:', loadErr)
	}
	
	// 初始化容器高度
	setTimeout(() => {
		// 使用uni-app的系统信息获取屏幕高度
		uni.getSystemInfo({
			success: (res) => {
				containerHeight.value = res.windowHeight - 200 // 减去表头和按钮区域高度
			},
			fail: () => {
				// 如果获取失败，使用默认值
				containerHeight.value = 400
			}
		})
	}, 100)
	// 注册标签数据回调 - 高性能优化版本，支持大量标签快速处理
	let storageTimer = null // 存储定时器
	let storageCounter = 0 // 存储计数器，控制存储频率
	const STORAGE_THRESHOLD = 10 // 每10个标签才存储一次，大幅减少存储频率
	
	onDataCBHandler = function (e) {
		try {
			// 打印日志EPC值、rssi值
			// console.log('标签数据回调:', e)
			// 查找是否已存在该EPC
			const existingTag = tagInfoList.value.find(tag => tag.epc === e.key)
			if (existingTag) {
				existingTag.count += 1 // 已存在则计数+1
			} else {
				// 新增EPC
				tagInfoList.value.push({ 
					epc: e.key, 
					count: 1
				})
			}
			
			// 增加存储计数器
			storageCounter++
			
			// 使用更智能的存储策略：基于计数器和时间双重控制
			if (storageCounter >= STORAGE_THRESHOLD) {
				// 立即存储并重置计数器
				storageCounter = 0
				// 使用requestIdleCallback进行后台存储，避免阻塞主线程
				const performStorage = () => {
					// 使用压缩数据减少存储大小
					const compressedData = compressTagData(tagInfoList.value)
					uni.setStorage({
						key: 'skey',
						data: { data: compressedData },
						success: () => {
							console.log('批量压缩数据已保存')
						},
						fail: (err) => {
							console.log('批量存储失败:', err)
						}
					})
				}
				
				// 优先使用requestIdleCallback，降级到setTimeout
				if (typeof requestIdleCallback !== 'undefined') {
					requestIdleCallback(performStorage, { timeout: 2000 })
				} else {
					setTimeout(performStorage, 0)
				}
			} else {
				// 使用防抖机制，减少频繁存储操作
				if (storageTimer) {
					clearTimeout(storageTimer)
				}
				storageTimer = setTimeout(() => {
					// 使用requestIdleCallback进行后台存储
					const performDelayedStorage = () => {
						// 使用压缩数据减少存储大小
						const compressedData = compressTagData(tagInfoList.value)
						uni.setStorage({
							key: 'skey',
							data: { data: compressedData },
							success: () => {
								console.log('延迟压缩数据已保存')
							},
							fail: (err) => {
								console.log('延迟存储失败:', err)
							}
						})
					}
					
					if (typeof requestIdleCallback !== 'undefined') {
						requestIdleCallback(performDelayedStorage, { timeout: 1000 })
					} else {
						setTimeout(performDelayedStorage, 0)
					}
				}, 1000) // 增加延迟时间到1秒，进一步减少存储频率
			}
		} catch (err) {
			console.log('数据处理异常:', err)
			// 减少异常提示频率
		}
	}
	globalEvent.addEventListener('onDataCB', onDataCBHandler)

	// 注册上电状态回调
	onConnectStateHandler = function (e) {
		if (e.key == 0) {
			// 上电成功
			isConnected.value = true
			uni.showToast({ title: '上电成功', duration: 2000 })
		} else if (e.key == -1 || e.key == 0x30) {
			// 上电失败
			isConnected.value = false
			uni.showToast({ title: '上电失败', duration: 2000 })
		}
	}
	globalEvent.addEventListener('onConnectState', onConnectStateHandler)

	// 注册下电状态回调
	onDisConnectStateHandler = function (e) {
		if (e.key == 0) {
			// 下电成功
			isConnected.value = false
			isStarted.value = false
			// 停止音频播放
			try {
				if (innerAudioContext.value && typeof innerAudioContext.value.stop === 'function') {
					innerAudioContext.value.stop() // 停止播放
					innerAudioContext.value.destroy() // 销毁实例
					innerAudioContext.value = null
				}
			} catch (audioErr) {
				console.log('音频停止异常:', audioErr)
				// 即使音频停止失败，也要清理引用
				innerAudioContext.value = null
			}
			uni.showToast({ title: '下电成功', duration: 2000 })
		} else {
			// 下电失败
			uni.showToast({ title: '下电失败', duration: 2000 })
		}
	}
	globalEvent.addEventListener('onDisConnectState', onDisConnectStateHandler)

	// 注册TID回调
	onReadTidDataHandler = function (e) {
		uni.showToast({ title: 'tidData: ' + JSON.stringify(e), duration: 2000 })
	}
	globalEvent.addEventListener('onReadTidData', onReadTidDataHandler)

})

// 页面卸载时移除事件监听，防止内存泄漏
onUnmounted(() => {
	// 清理存储定时器
	if (typeof storageTimer !== 'undefined' && storageTimer) {
		clearTimeout(storageTimer)
		storageTimer = null
	}
	
	// 移除事件监听器
	globalEvent.removeEventListener && globalEvent.removeEventListener('onDataCB', onDataCBHandler)
	globalEvent.removeEventListener && globalEvent.removeEventListener('onConnectState', onConnectStateHandler)
	globalEvent.removeEventListener && globalEvent.removeEventListener('onDisConnectState', onDisConnectStateHandler)
	globalEvent.removeEventListener && globalEvent.removeEventListener('onReadTidData', onReadTidDataHandler)
})

// 上电
function connect() {
	try {
		console.log('模块上电')
		reader.autoConnect()
	} catch (err) {
		uni.showToast({ title: '上电异常', icon: 'none' })
	}
}

// 开始读标签
function startRead() {
	try {
		console.log('开始读标签')
		if (!isStarted.value) {
			isStarted.value = true
			uni.showToast({ title: '开始存盘', icon: 'success', duration: 1000 })
			// 创建音频上下文
			try {
				innerAudioContext.value = uni.createInnerAudioContext()
				// 注册音频事件
				innerAudioContext.value.onPlay(() => {
					console.log('音频开始播放')
				})
				innerAudioContext.value.onStop(() => {
					console.log('音频停止播放')
				})
				innerAudioContext.value.onPause(() => {
					console.log('音频暂停播放')
				})
				innerAudioContext.value.onError((err) => {
					// 音频播放失败时，使用系统提示音作为备用
					console.log('音频播放错误:', err)
				})
				// 设置音频源，优先使用a.mp3，备用barcodebeep.ogg
				innerAudioContext.value.src = '/static/a.mp3' // 音频路径
				innerAudioContext.value.autoplay = true // 自动播放
				
				// 手动触发播放，确保音频能够播放
				setTimeout(() => {
					if (innerAudioContext.value && typeof innerAudioContext.value.play === 'function') {
						try {
							// 直接调用play()，不依赖Promise
							innerAudioContext.value.play()
							console.log('音频播放已触发')
						} catch (playErr) {
							console.log('播放a.mp3失败，尝试播放备用音频:', playErr)
							// 如果a.mp3播放失败，尝试播放备用音频
							if (innerAudioContext.value) {
								try {
									innerAudioContext.value.src = '/static/barcodebeep.ogg'
									innerAudioContext.value.play()
									console.log('备用音频播放已触发')
								} catch (backupPlayErr) {
									// 所有音频播放都失败，使用系统提示音
									console.log('备用音频播放也失败:', backupPlayErr)
								}
							}
						}
					}
				}, 100) // 延迟100ms确保音频上下文完全初始化
				
			} catch (audioErr) {
				console.log('音频创建异常:', audioErr)
				// 即使音频创建失败，也要继续执行读标签功能
				innerAudioContext.value = null
				// 使用系统提示音作为备用
				uni.showToast({ title: '开始存盘', icon: 'success', duration: 1000 })
			}
			
			// 开始读标签
			reader.startRead()
		}
	} catch (err) {
		uni.showToast({ title: '开始读标签异常', icon: 'none' })
	}
}

// 停止读标签 - 高性能优化版本，支持大量标签快速停止
function stopRead() {
	try {
		console.log('停止读标签')
		if (isStarted.value) {
			// 立即更新UI状态，给用户即时反馈
			isStarted.value = false
			
			// 立即清理存储定时器，避免继续存储
			if (typeof storageTimer !== 'undefined' && storageTimer) {
				clearTimeout(storageTimer)
				storageTimer = null
			}
			
			// 显示停止操作提示
			uni.showLoading({ title: '正在停止...', mask: true })
			
			// 使用requestIdleCallback进行后台数据存储，避免阻塞主线程
			const saveDataInBackground = () => {
				try {
					// 使用压缩数据减少存储大小和存储时间
					const compressedData = compressTagData(tagInfoList.value)
					uni.setStorage({
						key: 'skey',
						data: { data: compressedData },
						success: () => {
							console.log('后台压缩数据已保存')
						},
						fail: (err) => {
							console.log('后台数据保存失败:', err)
						}
					})
				} catch (storageErr) {
					console.log('后台存储异常:', storageErr)
				}
			}
			
			// 优先使用requestIdleCallback，降级到setTimeout
			if (typeof requestIdleCallback !== 'undefined') {
				requestIdleCallback(saveDataInBackground, { timeout: 1000 })
			} else {
				setTimeout(saveDataInBackground, 0)
			}
			
			// 并行处理音频停止和原生插件停止，提高响应速度
			const audioStopPromise = new Promise((resolve) => {
				setTimeout(() => {
					try {
						if (innerAudioContext.value && typeof innerAudioContext.value.stop === 'function') {
							innerAudioContext.value.stop() // 停止播放
							innerAudioContext.value.destroy() // 销毁实例
							innerAudioContext.value = null
							console.log('音频停止成功')
						}
						resolve('音频停止完成')
					} catch (audioErr) {
						console.log('音频停止异常:', audioErr)
						innerAudioContext.value = null
						resolve('音频停止异常')
					}
				}, 0)
			})
			
			const readerStopPromise = new Promise((resolve, reject) => {
				try {
					// 立即调用原生插件停止，不等待
					reader.stopRead()
					// 给原生插件很短的时间处理，减少等待时间
					setTimeout(() => {
						resolve('原生插件停止完成')
					}, 50) // 减少等待时间从100ms到50ms
				} catch (err) {
					reject(err)
				}
			})
			
			// 并行执行音频停止和原生插件停止，使用更短的超时时间
			Promise.race([
				Promise.allSettled([audioStopPromise, readerStopPromise]),
				// 大幅减少超时时间，从3秒减少到500ms
				new Promise((resolve) => {
					setTimeout(() => {
						resolve('快速停止完成')
					}, 500) // 进一步减少超时时间
				})
			]).then((result) => {
				console.log('停止操作结果:', result)
				uni.hideLoading()
				uni.showToast({ title: '停止存盘成功', icon: 'success', duration: 800 })
			}).catch((err) => {
				console.log('停止操作异常:', err)
				uni.hideLoading()
				uni.showToast({ title: '停止存盘异常', icon: 'none' })
			})
			
			// 添加强制停止机制，确保在极端情况下也能快速响应
			setTimeout(() => {
				if (isStarted.value === false) {
					// 如果状态已经改变，说明停止操作可能还在进行，强制完成
					uni.hideLoading()
				}
			}, 800) // 800ms后强制完成，确保用户不会等待太久
		}
	} catch (err) {
		uni.hideLoading()
		uni.showToast({ title: '停止读标签异常', icon: 'none' })
	}
}

// 下电
function close() {
	try {
		console.log('模块下电')
		reader.close()
	} catch (err) {
		uni.showToast({ title: '下电异常', icon: 'none' })
	}
}

// 清空列表
function clear() {
	try {
		console.log('清空列表')
		tagInfoList.value = []
	} catch (err) {
		uni.showToast({ title: '清空异常', icon: 'none' })
	}
}
</script>

<style>
	/* 样式 */
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: flex-start;
		/* 改为顶部对齐 */
		min-height: 100vh;
		/* 设置最小高度为视口高度 */
		background-color: #f8f9fa;
		/* 添加背景色 */
	}

	.table-header {
		display: flex;
		justify-content: space-between;
		padding: 5px;
		align-items: center;
		/* 垂直居中对齐 */
		background-color: #ffffff;
	}

	.logo {
		height: 200rpx;
		width: 200rpx;
		margin-top: 200rpx;
		margin-left: auto;
		margin-right: auto;
		margin-bottom: 50rpx;
	}

	.text-area {
		display: flex;
		justify-content: center;
	}

	.title {
		font-size: 36rpx;
		color: #8f8f94;
	}

	/* 多行输入css*/
	.uni-textarea {
		max-height: 300px;
		/* 设置最大高度 */
		width: 100%;
		overflow: auto;
		/* 添加滚动条 */
	}


	.button {
		/* button的样式*/
		font-size: 12px;
		text-align: center;
		width: 33.33%upx;
		/* 每个元素宽度占比父类的三分之一 */
		height: 100upx;
		line-height: 100upx;
		/* 修改此行，使文字垂直居中 */
		background-color: #0000ff;
		border: none;
		/* 移除默认边框 */
		border-radius: 4px;
		/* 添加圆角 */
		transition: all 0.3s ease;
		/* 添加过渡效果 */
	}

	/* 禁用按钮样式 */
	.button-disabled {
		background-color: #cccccc !important;
		/* 禁用时背景色为灰色 */
		color: #666666 !important;
		/* 禁用时文字颜色为深灰色 */
		cursor: not-allowed;
		/* 鼠标悬停时显示禁用图标 */
		opacity: 0.6;
		/* 降低透明度 */
	}

	.tag-info {
		display: flex;
		justify-content: space-between;
		align-items: center;
		/* 垂直居中对齐 */
		margin: 3px 0;
		/* 减少行间距 */
		padding: 6px 5px;
		/* 调整内边距 */
		border: 1px solid #ddd;
		/* 添加边框 */
		background-color: #ffffff;
		/* 设置背景色 */
		border-radius: 4px;
		/* 添加圆角 */
		min-height: 40px;
		/* 设置最小高度 */
	}

	.header-item {
		font-weight: bold;
		text-align: center;
		padding: 5px;
		/* 调整标题内边距，减少padding避免竖向显示 */
		white-space: nowrap;
		/* 防止文字换行 */
	}

	/* 表头列宽设置 */
	.header-index {
		flex: 0 0 60px;
		/* 序号列固定宽度 */
	}

	.header-epc {
		flex: 1;
		/* EPC列占据剩余空间 */
		min-width: 0;
		/* 允许收缩 */
	}

	.header-count {
		flex: 0 0 60px;
		/* 次数列固定宽度 */
	}


	.header-item-two {
		font-weight: bold;
		text-align: center;
		padding: 5px;
		/* 调整标题内边距 */
		white-space: nowrap;
		/* 防止文字换行，确保横向显示 */
		overflow: hidden;
		/* 超出部分隐藏 */
		text-overflow: ellipsis;
		/* 超出部分显示省略号 */
	}

	/* 数据行列宽设置 */
	.data-index {
		flex: 0 0 60px;
		/* 序号列固定宽度 */
	}

	.data-epc {
		flex: 1;
		/* EPC列占据剩余空间 */
		min-width: 0;
		/* 允许收缩 */
		text-align: left;
		/* EPC左对齐显示 */
		padding-left: 10px;
		/* 增加左边距 */
	}

	.data-count {
		flex: 0 0 60px;
		/* 次数列固定宽度 */
	}

	.row-parent {
		width: 750upx;
		height: 150upx;
	}

	.row-item {
		display: flex;
		flex-direction: row;
		/* 设置布局方向为水平 */
	}

	.tag-scroll {
		height: calc(100vh - 150px);
		/* 动态计算高度，减去表头(50px)和按钮区域(80px)及间隔(20px) */
		margin: 5px 10px 0 10px;
		/* 减少上下边距，底部边距设为0 */
		padding-top: 5px;
		/* 添加顶部内边距 */
		padding-bottom: 15px;
		/* 底部内边距，确保最后一条数据可见 */
		margin-bottom: 5px;
		/* 添加底部外边距 */
	}

	.fixed-header {
		display: flex;
		justify-content: space-between;
		padding: 8px 5px;
		align-items: center;
		/* 垂直居中对齐 */
		background-color: #f8f9fa;
		/* 统一背景色，与页面背景保持一致 */
		position: fixed;
		top: 0;
		width: 100%;
		z-index: 999;
		/* 提高 z-index，确保标题栏在上层 */
		border-bottom: 2px solid #e9ecef;
		/* 增加底部边框厚度，增强层次感 */
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
		/* 添加轻微阴影，增强表头层次感 */
		height: 50px;
		/* 固定表头高度 */
		box-sizing: border-box;
		/* 包含边框和内边距 */
	}

	.button-container {
		position: fixed;
		bottom: 0;
		width: 100%;
		display: flex;
		justify-content: space-around;
		padding: 10px;
		/* 增加上下内边距，确保按钮有足够空间 */
		background-color: #ffffff;
		border-top: 1px solid #ddd;
		/* 添加顶部边框 */
		box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.1);
		/* 添加阴影效果 */
		min-height: 60px;
		/* 设置最小高度 */
		box-sizing: border-box;
		/* 包含边框和内边距 */
	}
</style>