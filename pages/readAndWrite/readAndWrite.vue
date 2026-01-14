<template>
	<view class="content">
		<!-- 固定头部 -->
		<view class="fixed-header">
			<text class="header-title">标签读写操作</text>
		</view>

		<!-- 内容区域 -->
		<scroll-view class="main-content" :style="{ 'margin-top': fixedHeaderHeight + 'px' }" scroll-y>
			<!-- 标签选择区域 -->
			<view class="section-card">
				<view class="section-title">选择标签</view>
				<view class="picker-container">
					<picker @change="onEpcChange" :value="index" :range="info.map(item => item.epc)" :range-key="epc" mode="selector">
						<view class="picker-display">
							<text class="picker-text">{{ info[index] ? info[index].epc : '请选择标签' }}</text>
							<image class="picker-icon" src="/static/down.png"></image>
						</view>
					</picker>
				</view>
			</view>

			<!-- 存储区说明 -->
			<view class="section-card">
				<view class="section-title">存储区域 — EPC区 / TID区</view>
			</view>

			<!-- 参数设置区域 -->
			<view class="section-card">
				<view class="section-title">参数设置</view>
				<view class="params-container">
					<view class="param-row">
						<text class="param-label">标签ID:</text>
						<input class="param-input" type="text" placeholder="12345678" v-model="params.epcId"/>
					</view>
					<view class="param-row">
						<text class="param-label">地址:</text>
						<input class="param-input" type="text" placeholder="0" v-model="params.address"/>
					</view>
					<view class="param-row">
						<text class="param-label">长度:</text>
						<input class="param-input" type="text" placeholder="6" v-model="params.length"/>
					</view>
					<view class="param-row">
						<text class="param-label">密码:</text>
						<input class="param-input" type="text" placeholder="00000000" v-model="params.pwd"/>
					</view>
					<view class="param-row">
						<text class="param-label">写入数据:</text>
						<input class="param-input" type="text" placeholder="E2034121EA12BCED32498765" v-model="params.wdata"/>
					</view>
				</view>
			</view>
		</scroll-view>

		<!-- 底部按钮区域 -->
		<view class="button-container">
			<button class="button" type="primary" @click="readEPC">读EPC号</button>
			<button class="button" type="primary" @click="writeEPC">写EPC号</button>
			<button class="button" type="primary" @click="readTid">读TID号</button>
		</view>
		
	</view>
</template>

<script setup>
// 引入Vue3组合式API
import { ref, reactive, onMounted } from 'vue'
// uniapp onShow组合式API
import { onShow } from '@dcloudio/uni-app'

// 获取原生插件
const globalEvent = uni.requireNativePlugin('globalEvent')
const reader = uni.requireNativePlugin('reader_module')

// 响应式数据
const info = ref([]) // 标签列表
const epc = ref('')
const index = ref(0) // 当前选中EPC索引
const value = ref('')
const ReadData = ref('')
const WriteData = ref('')
const ReadTidData = ref('')
const selectedEPC = ref('')
const fixedHeaderHeight = ref(50) // 固定表头高度
const params = reactive({
  epcId: '',
  address: '0',
  length: '6',
  pwd: '00000000',
  wdata: 'E2034121EA12BCED32498765',
})

// 数据解压缩函数 - 与index.vue保持一致
const decompressTagData = (compressedData) => {
	// 解压缩标签数据
	return compressedData.map(tag => ({
		epc: tag.e,
		count: tag.c
	}))
}

// 数据加载函数 - 支持压缩和未压缩数据
const loadTagData = () => {
	try {
		const value = uni.getStorageSync('skey')
		if (value && value.data) {
			// 检查数据是否为压缩格式（通过检查第一个元素的属性名）
			if (value.data.length > 0 && value.data[0].hasOwnProperty('e')) {
				// 压缩数据，需要解压缩
				info.value = decompressTagData(value.data)
			} else {
				// 未压缩数据，直接使用
				info.value = value.data
			}
			
			// 设置默认选中的EPC
			if (info.value.length > 0) {
				params.epcId = info.value[0].epc
			}
		} else {
			info.value = []
		}
	} catch (err) {
		uni.showToast({ title: '数据加载异常', icon: 'none' })
		info.value = []
	}
}

// 读EPC回调
function onReadDataCB(e) {
  // 读EPC的回调
  ReadData.value = e.key
  console.log('ReadData-->', ReadData.value)
  uni.showToast({
    title: ReadData.value,
    duration: 2000
  })
}
// 写EPC回调
function onWriteDataCB(e) {
  WriteData.value = e.key
  console.log('WriteData-->', WriteData.value)
  uni.showToast({
    title: 'WriteData: ' + WriteData.value,
    duration: 2000
  })
  if (WriteData.value == 0) {
    uni.showToast({
      title: '写入成功',
      duration: 2000
    })
  } else if (WriteData.value == -1) {
    uni.showToast({
      title: '写入失败',
      duration: 2000
    })
  }
}
// 读TID回调
function onReadTidData(e) {
  ReadTidData.value = e.key
  console.log('ReadTidData-->', ReadTidData.value)
  uni.showToast({
    title: ReadTidData.value,
    duration: 2000
  })
}

// 选择标签事件
function onEpcChange(event) {
  // 处理选择事件
  index.value = event.detail.value
  if (info.value && info.value[index.value]) {
    params.epcId = info.value[index.value].epc
  } else {
    params.epcId = ''
  }
}

// 读EPC区的标签
function readEPC() {
  try {
    console.log('readEPC-->', readEPC)
    reader.ReadEPC({
      EPCID: params.epcId, // 选中的EPCId
      wordptr: params.address, // 起始地址
      num: params.length,
      password: params.pwd, // 密码
    })
  } catch (err) {
    uni.showToast({ title: '读EPC异常', icon: 'none' })
  }
}
// 写EPC区的标签
function writeEPC() {
  try {
    console.log('writeEPC-->', writeEPC)
    reader.WriteEPC({
      EPCID: params.epcId, // 选中的EPCId
      wordptr: params.address, // 起始地址
      Password: params.pwd, // 密码
      wdata: params.wdata, // 写入的EPC数据
    })
  } catch (err) {
    uni.showToast({ title: '写EPC异常', icon: 'none' })
  }
}
// 读TID区的标签
function readTid() {
  try {
    console.log('读取TID的数据')
    reader.ReadTID({
      EPCID: params.epcId,
      num: params.length,
      password: params.pwd,
    })
  } catch (err) {
    uni.showToast({ title: '读TID异常', icon: 'none' })
  }
}

// 生命周期：页面加载
onMounted(() => {
  // 注册全局事件监听
  globalEvent.addEventListener('onReadDataCB', onReadDataCB)
  globalEvent.addEventListener('onWriteDataCB', onWriteDataCB)
  globalEvent.addEventListener('onReadTidData', onReadTidData)
  // 页面加载时加载数据
  loadTagData()
})
// 生命周期：页面展示
onShow(() => {
  // 每次页面展示都重新加载数据
  loadTagData()
})
</script>

<style>
	/* 整体布局样式 */
	.content {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: flex-start;
		min-height: 100vh;
		background-color: #f8f9fa;
	}

	/* 固定头部样式 */
	.fixed-header {
		display: flex;
		justify-content: center;
		align-items: center;
		background-color: #ffffff;
		position: fixed;
		top: 0;
		width: 100%;
		z-index: 999;
		border-bottom: 2px solid #e9ecef;
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
		height: 50px;
		box-sizing: border-box;
	}

	.header-title {
		font-size: 18px;
		font-weight: bold;
		color: #333;
	}

	/* 主内容区域样式 */
	.main-content {
		height: calc(100vh - 150px);
		margin: 5px 10px 0 10px;
		padding-top: 10px;
		padding-bottom: 15px;
		margin-bottom: 5px;
	}

	/* 卡片样式 */
	.section-card {
		background-color: #ffffff;
		border: 1px solid #ddd;
		border-radius: 8px;
		margin-bottom: 15px;
		padding: 15px;
		box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
	}

	.section-title {
		font-size: 16px;
		font-weight: bold;
		color: #333;
		margin-bottom: 12px;
		border-bottom: 1px solid #e9ecef;
		padding-bottom: 8px;
	}

	/* 选择器样式 */
	.picker-container {
		width: 100%;
	}

	.picker-display {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 12px 15px;
		border: 1px solid #ddd;
		border-radius: 6px;
		background-color: #f8f9fa;
	}

	.picker-text {
		flex: 1;
		font-size: 14px;
		color: #333;
	}

	.picker-icon {
		width: 20px;
		height: 20px;
		margin-left: 10px;
	}


	/* 存储信息样式 */
	.storage-info {
		text-align: center;
		padding: 8px;
	}

	.storage-text {
		font-size: 14px;
		color: #28a745;
		font-weight: bold;
	}

	/* 参数设置样式 */
	.params-container {
		display: flex;
		flex-direction: column;
		gap: 12px;
	}

	.param-row {
		display: flex;
		align-items: center;
		gap: 10px;
	}

	.param-label {
		width: 80px;
		font-size: 14px;
		color: #333;
		font-weight: 500;
		flex-shrink: 0;
	}

	.param-input {
		flex: 1;
		padding: 10px 12px;
		border: 1px solid #ddd;
		border-radius: 6px;
		font-size: 14px;
		background-color: #ffffff;
		transition: border-color 0.3s ease;
	}

	.param-input:focus {
		border-color: #0000ff;
		outline: none;
	}

	.param-input::placeholder {
		color: #999;
	}

	/* 底部按钮容器样式 */
	.button-container {
		position: fixed;
		bottom: 0;
		width: 100%;
		display: flex;
		justify-content: space-around;
		padding: 15px 10px;
		background-color: #ffffff;
		border-top: 1px solid #ddd;
		box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.1);
		min-height: 70px;
		box-sizing: border-box;
	}

	/* 按钮样式 */
	.button {
		font-size: 14px;
		text-align: center;
		width: 30%;
		height: 45px;
		line-height: 45px;
		background-color: #0000ff;
		border: none;
		border-radius: 6px;
		color: #ffffff;
		transition: all 0.3s ease;
		font-weight: 500;
	}

	.button:hover {
		background-color: #0000cc;
		transform: translateY(-1px);
	}

	.button:active {
		transform: translateY(0);
		background-color: #000099;
	}

</style>
