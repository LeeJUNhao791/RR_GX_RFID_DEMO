<template>
	<view>
		<view class="view_tupian_wenzi">
			<view class="org">
				<view>天线功率:</view>
				<view class="uni-input">
					<picker class="org" :value="selectedPower" :range="frequency" @change="onDicPowerChange" mode="selector">
						<view>{{frequency[selectedPower]}}</view>
						<image class="img" src="../../static/down.png"></image>
					</picker>
				</view>
			</view>
			<view class="org">
				<view>读取功率:</view>
				<text class="text">
					{{myPower}}
				</text>
			</view>
			<!-- TODO:2023-12-21 -->
			<view class="org">
				<view>session:</view>
				<view class="uni-input">
					<picker class="org" :value="selectedSession" :range="session"  @change="onSessionChange" mode="selector">
						<view>{{session[selectedSession]}}</view>
						<image class="img" src="../../static/down.png"></image>
					</picker>
				</view>
			</view>
			<view class="org">
				<view>读取session:</view>
				<text class="text">
					{{mySession}}
				</text>
			</view>
			<!-- TODO:end -->
			<!-- TODO:2023-12-21 -->
			<view class="org">
				<view>QValue:</view>
				<view class="uni-input">
					<picker class="org" :value="selectedQValue" :range="QValue"  @change="onQValueChange" mode="selector">
						<view>{{QValue[selectedQValue]}}</view>
						<image class="img" src="../../static/down.png"></image>
					</picker>
				</view>
			</view>
			<view class="org">
				<view>读取QValue:</view>
				<text class="text">
					{{myQValue}}
				</text>
			</view>
			<!-- TODO:end -->
		</view>
		<view class="view_wenzi">
			<view class="org">
				<button class="btn" type="primary" @click="setPower">设置功率</button>
				<button class="btn" type="primary" @click="getPower">读取功率</button>
			</view>
			<view class="org">
				<button class="btn" type="primary" @click="setSession">设置Session值</button>
				<button class="btn" type="primary" @click="getSession">读取Session值</button>
			</view>
			<view class="org">
				<button class="btn" type="primary" @click="setqValue">设置QValue值</button>
				<button class="btn" type="primary" @click="getQValue">读取QValue值</button>
			</view>
		</view>
	</view>
</template>

<script setup>
// 引入Vue3组合式API
import { ref, onMounted } from 'vue'

// 获取原生插件
const reader = uni.requireNativePlugin('reader_module')
const globalEvent = uni.requireNativePlugin('globalEvent')

// 响应式数据
const selectedPower = ref(30)
const frequency = ref([
  '0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12', '13', '14', '15', '16',
  '17', '18', '19', '20', '21', '22', '23', '24', '25', '26', '27', '28', '29', '30', '31', '32', '33'
])
const selectedSession = ref(0)
const session = ref(['0', '1', '2', '3', '4'])
const selectedQValue = ref(0)
const QValue = ref(['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12', '13', '14', '15', '16'])
const myPower = ref('')
const setPowerValue = ref('')
const mySession = ref('')
const setSessionValue = ref('')
const myQValue = ref('')
const setQValue = ref('')

// 天线功率选择改变
function onDicPowerChange(event) {
  selectedPower.value = event.detail.value
}
// session 选择改变
function onSessionChange(event) {
  selectedSession.value = event.detail.value
}
// QValue选择改变
function onQValueChange(event) {
  selectedQValue.value = event.detail.value
}
// 设置功率
function setPower() {
  try {
    reader.setRfPower({
      powerValue: frequency.value[selectedPower.value], //设置的功率值
    })
  } catch (err) {
    uni.showToast({ title: '设置功率异常', icon: 'none' })
  }
}
// 读取功率
async function getPower() {
  try {
    await reader.readRfPower()
  } catch (error) {
    uni.showToast({ title: '读取功率失败', icon: 'none' })
  }
}
// 设置Session
function setSession() {
  try {
    reader.setSession({
      sessionValue: session.value[selectedSession.value],
    })
  } catch (err) {
    uni.showToast({ title: '设置Session异常', icon: 'none' })
  }
}
// 读取Session
function getSession() {
  try {
    reader.getSession()
  } catch (err) {
    uni.showToast({ title: '读取Session异常', icon: 'none' })
  }
}
// 设置QValue
function setqValue() {
  try {
    reader.setQValue({
      QValue: QValue.value[selectedQValue.value],
    })
  } catch (err) {
    uni.showToast({ title: '设置QValue异常', icon: 'none' })
  }
}
// 读取QValue
function getQValue() {
  try {
    reader.getQValue()
  } catch (err) {
    uni.showToast({ title: '读取QValue异常', icon: 'none' })
  }
}

// 生命周期：页面加载
onMounted(() => {
  // 监听功率读取回调
  globalEvent.addEventListener('onReadPowerCB', function (e) {
    myPower.value = e.key
    console.log('当前功率:', myPower.value)
    uni.showToast({
      title: 'getPstate: ' + myPower.value,
      duration: 2000
    })
    if (myPower.value == 0) {
      uni.showToast({
        title: '读取成功',
        duration: 2000
      })
    } else if (myPower.value == -1 || myPower.value == 0x30) {
      uni.showToast({
        title: '设置失败',
        duration: 2000
      })
    }
  })
  // 监听功率设置回调
  globalEvent.addEventListener('onPowerCB', function (e) {
    setPowerValue.value = e.key
    uni.showToast({
      title: 'setPstate: ' + setPowerValue.value,
      duration: 2000
    })
    if (setPowerValue.value == 0) {
      uni.showToast({
        title: '读取成功',
        duration: 2000
      })
    } else if (setPowerValue.value == -1 || setPowerValue.value == 0x30) {
      uni.showToast({
        title: '读取失败',
        duration: 2000
      })
    }
  })
  // 监听Session设置回调
  globalEvent.addEventListener('onSessionCB', function (e) {
    setSessionValue.value = e.key
    uni.showToast({
      title: 'setSValue: ' + setSessionValue.value,
      duration: 2000
    })
  })
  // 监听Session读取回调
  globalEvent.addEventListener('onGetSession', function (e) {
    mySession.value = e.key
    console.log('当前session:', mySession.value)
    uni.showToast({
      title: 'getSValue: ' + mySession.value,
      duration: 2000
    })
    if (mySession.value == 0) {
      uni.showToast({
        title: '读取成功',
        duration: 2000
      })
    } else if (mySession.value == -1 || mySession.value == 0x30) {
      uni.showToast({
        title: '读取失败',
        duration: 2000
      })
    }
  })
  // 监听QValue设置回调
  globalEvent.addEventListener('onQValueCB', function (e) {
    setQValue.value = e.key
    uni.showToast({
      title: 'setQValue: ' + setQValue.value,
      duration: 2000
    })
  })
  // 监听QValue读取回调
  globalEvent.addEventListener('onGetQValue', function (e) {
    myQValue.value = e.key
    console.log('当前session:', myQValue.value)
    uni.showToast({
      title: 'getQValue: ' + myQValue.value,
      duration: 2000
    })
    if (myQValue.value == 0) {
      uni.showToast({
        title: '读取成功',
        duration: 2000
      })
    } else if (myQValue.value == -1 || myQValue.value == 0x30) {
      uni.showToast({
        title: '读取失败',
        duration: 2000
      })
    }
  })
})
</script>

<style lang="scss">
	.org {
		display: flex;
		flex-direction: row;
		flex-wrap: nowrap;
		margin: 10rpx;

		justify-content: space-between;
		align-items: center;
	}

	.view_tupian_wenzi {
		height: 500rpx;
		display: flex;
		flex-direction: column;

		/* 圆角 */
		border-radius: 18rpx;
		/* 边 */
		border: 1rpx solid #E0E3DA;
		/* 阴影 */
		box-shadow: 2rpx 6rpx 0rpx #e5e8df;
		background-color: #ffffff;
		margin: 30rpx;
		/* padding使得文字和图片不至于贴着边框 */
		padding: 25rpx;
	}

	.view_wenzi {
		height: 600rpx;
		display: flex;
		flex-direction: column;

		/* 圆角 */
		border-radius: 18rpx;
		/* 边 */
		border: 1rpx solid #E0E3DA;
		/* 阴影 */
		box-shadow: 2rpx 6rpx 0rpx #e5e8df;
		background-color: #ffffff;
		margin: 30rpx;
		/* padding使得文字和图片不至于贴着边框 */
		padding: 25rpx;
	}

	.uni-input {
		color: red;
		border: 1rpx solid #E0E3DA;
		width: 400rpx;
	}

	.text {
		color: blue;
	}

	.img {
		width: 40rpx;
		height: 40rpx;

	}
</style>
