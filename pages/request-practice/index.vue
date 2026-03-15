<template>
  <scroll-view class="page" scroll-y>
    <view class="hero">
      <text class="eyebrow">NETWORK REQUEST</text>
      <text class="title">网络请求练习</text>
      <text class="subtitle">学习 uni.request API、接口封装和错误处理</text>
    </view>

    <view class="panel">
      <text class="panel-title">学习要点</text>
      <view class="feature-grid">
        <view v-for="feature in features" :key="feature" class="feature-item">
          <text class="feature-text">{{ feature }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">GET 请求示例</text>
      <view class="demo-box">
        <view class="demo-row">
          <text class="demo-label">请求地址</text>
          <input
            v-model="getUrl"
            class="demo-input"
            placeholder="输入API地址"
          />
        </view>
        <view class="button-row">
          <button
            class="demo-btn"
            :loading="getLoading"
            @click="handleGetRequest"
          >
            {{ getLoading ? "请求中..." : "发送GET请求" }}
          </button>
          <button class="demo-btn secondary" @click="fillGetUrl">
            填充示例
          </button>
        </view>
        <view v-if="getResponse" class="result-box">
          <text class="result-title">响应结果</text>
          <text class="result-text">{{ getResponse }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">POST 请求示例</text>
      <view class="demo-box">
        <view class="demo-row">
          <text class="demo-label">请求地址</text>
          <input
            v-model="postUrl"
            class="demo-input"
            placeholder="输入API地址"
          />
        </view>
        <view class="demo-row">
          <text class="demo-label">请求参数</text>
          <textarea
            v-model="postData"
            class="demo-textarea"
            placeholder="输入JSON格式参数"
          />
        </view>
        <view class="button-row">
          <button
            class="demo-btn"
            :loading="postLoading"
            @click="handlePostRequest"
          >
            {{ postLoading ? "请求中..." : "发送POST请求" }}
          </button>
          <button class="demo-btn secondary" @click="fillPostData">
            填充示例
          </button>
        </view>
        <view v-if="postResponse" class="result-box">
          <text class="result-title">响应结果</text>
          <text class="result-text">{{ postResponse }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">封装的请求方法</text>
      <view class="code-box">
        <text class="code-text">{{ codeExample }}</text>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">错误处理示例</text>
      <view class="error-demo">
        <view class="error-row">
          <text class="error-label">模拟错误类型</text>
          <picker
            :range="errorTypes"
            @change="handleErrorTypeChange"
            :value="errorTypeIndex"
          >
            <view class="picker-box">{{ errorTypes[errorTypeIndex] }}</view>
          </picker>
        </view>
        <button
          class="demo-btn"
          :loading="errorLoading"
          @click="handleErrorRequest"
        >
          {{ errorLoading ? "测试中..." : "测试错误处理" }}
        </button>
        <view v-if="errorMessage" class="error-result">
          <text class="error-title">错误信息</text>
          <text class="error-text">{{ errorMessage }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">最佳实践</text>
      <view v-for="tip in bestPractices" :key="tip" class="tip-item">
        <text class="tip-dot"></text>
        <text class="tip-text">{{ tip }}</text>
      </view>
    </view>
  </scroll-view>
</template>

<script setup>
import { ref } from "vue";

const features = [
  "uni.request 基础用法",
  "GET 和 POST 请求",
  "请求拦截和响应拦截",
  "错误处理和重试机制",
  "请求取消和超时控制",
];

const bestPractices = [
  "封装统一的请求方法，便于维护和复用",
  "添加请求拦截器，统一处理token和请求头",
  "添加响应拦截器，统一处理错误和状态码",
  "设置合理的超时时间，避免长时间等待",
  "使用Promise和async/await，代码更清晰",
  "做好错误提示，提升用户体验",
  "敏感数据使用HTTPS传输",
  "避免频繁请求，做好防抖节流",
];

const getUrl = ref("");
const postUrl = ref("");
const postData = ref("");
const getResponse = ref("");
const postResponse = ref("");
const getLoading = ref(false);
const postLoading = ref(false);
const errorLoading = ref(false);
const errorMessage = ref("");

const errorTypes = ["网络错误", "超时错误", "服务器错误", "业务错误"];
const errorTypeIndex = ref(0);

const codeExample = `// 封装的请求方法
const request = (options) => {
  return new Promise((resolve, reject) => {
    uni.request({
      url: baseUrl + options.url,
      method: options.method || 'GET',
      data: options.data || {},
      header: {
        'Content-Type': 'application/json',
        'Authorization': getToken()
      },
      timeout: 10000,
      success: (res) => {
        if (res.statusCode === 200) {
          resolve(res.data)
        } else {
          reject(new Error('请求失败'))
        }
      },
      fail: (err) => {
        reject(err)
      }
    })
  })
}

// 使用示例
const getData = async () => {
  try {
    const res = await request({
      url: '/api/data',
      method: 'GET'
    })
    console.log(res)
  } catch (error) {
    console.error(error)
  }
}`;

const fillGetUrl = () => {
  getUrl.value = "https://jsonplaceholder.typicode.com/posts/1";
};

const fillPostData = () => {
  postUrl.value = "https://jsonplaceholder.typicode.com/posts";
  postData.value = JSON.stringify(
    {
      title: "测试标题",
      body: "测试内容",
      userId: 1,
    },
    null,
    2
  );
};

const handleGetRequest = async () => {
  if (!getUrl.value) {
    uni.showToast({
      title: "请输入请求地址",
      icon: "none",
    });
    return;
  }

  getLoading.value = true;
  getResponse.value = "";

  try {
    const res = await uni.request({
      url: getUrl.value,
      method: "GET",
      timeout: 10000,
    });

    if (res[0]) {
      throw new Error(res[0].errMsg || "请求失败");
    }

    const response = res[1];
    getResponse.value = JSON.stringify(response.data, null, 2);

    uni.showToast({
      title: "请求成功",
      icon: "success",
    });
  } catch (error) {
    getResponse.value = `请求失败: ${error.message}`;
    uni.showToast({
      title: "请求失败",
      icon: "none",
    });
  } finally {
    getLoading.value = false;
  }
};

const handlePostRequest = async () => {
  if (!postUrl.value) {
    uni.showToast({
      title: "请输入请求地址",
      icon: "none",
    });
    return;
  }

  if (!postData.value) {
    uni.showToast({
      title: "请输入请求参数",
      icon: "none",
    });
    return;
  }

  postLoading.value = true;
  postResponse.value = "";

  try {
    let data;
    try {
      data = JSON.parse(postData.value);
    } catch (e) {
      throw new Error("JSON格式错误");
    }

    const res = await uni.request({
      url: postUrl.value,
      method: "POST",
      data: data,
      header: {
        "Content-Type": "application/json",
      },
      timeout: 10000,
    });

    if (res[0]) {
      throw new Error(res[0].errMsg || "请求失败");
    }

    const response = res[1];
    postResponse.value = JSON.stringify(response.data, null, 2);

    uni.showToast({
      title: "请求成功",
      icon: "success",
    });
  } catch (error) {
    postResponse.value = `请求失败: ${error.message}`;
    uni.showToast({
      title: "请求失败",
      icon: "none",
    });
  } finally {
    postLoading.value = false;
  }
};

const handleErrorTypeChange = (event) => {
  errorTypeIndex.value = Number(event.detail.value);
};

const handleErrorRequest = async () => {
  errorLoading.value = true;
  errorMessage.value = "";

  try {
    await new Promise((resolve) => setTimeout(resolve, 1000));

    const errorType = errorTypes[errorTypeIndex.value];

    switch (errorType) {
      case "网络错误":
        throw new Error("网络连接失败，请检查网络设置");
      case "超时错误":
        throw new Error("请求超时，请稍后重试");
      case "服务器错误":
        throw new Error("服务器内部错误(500)");
      case "业务错误":
        throw new Error("业务逻辑错误：参数不合法");
      default:
        throw new Error("未知错误");
    }
  } catch (error) {
    errorMessage.value = error.message;

    uni.showModal({
      title: "请求失败",
      content: error.message,
      showCancel: false,
    });
  } finally {
    errorLoading.value = false;
  }
};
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
.demo-label,
.result-title,
.result-text,
.code-text,
.error-label,
.error-title,
.error-text,
.feature-text,
.tip-text {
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

.feature-grid {
  display: flex;
  flex-wrap: wrap;
  margin: -8rpx;
}

.feature-item {
  box-sizing: border-box;
  width: calc(50% - 16rpx);
  margin: 8rpx;
  padding: 20rpx;
  border-radius: 20rpx;
  background: linear-gradient(180deg, #eff8f2 0%, #f7fbff 100%);
  border: 2rpx solid #dbe8df;
}

.feature-text {
  font-size: 24rpx;
  font-weight: 700;
  color: #1f3c2c;
}

.demo-box {
  padding: 24rpx;
  border-radius: 20rpx;
  background: #f8fafc;
  border: 2rpx solid #e2e8f0;
}

.demo-row {
  margin-bottom: 20rpx;
}

.demo-row:last-of-type {
  margin-bottom: 0;
}

.demo-label {
  margin-bottom: 12rpx;
  font-size: 26rpx;
  font-weight: 700;
  color: #243b4f;
}

.demo-input,
.demo-textarea,
.picker-box {
  width: 100%;
  padding: 20rpx;
  border-radius: 18rpx;
  background: #fff;
  border: 2rpx solid #dbe4ee;
  font-size: 26rpx;
  color: #334155;
}

.demo-textarea {
  min-height: 120rpx;
  resize: none;
}

.button-row {
  display: flex;
  gap: 16rpx;
  margin-top: 20rpx;
}

.demo-btn {
  flex: 1;
  background: #18384e;
  color: #fff8ea;
  border-radius: 18rpx;
}

.demo-btn.secondary {
  background: #dde9ef;
  color: #1d3649;
}

.result-box,
.code-box,
.error-result {
  margin-top: 20rpx;
  padding: 20rpx;
  border-radius: 18rpx;
  background: #f7fafc;
  border: 2rpx solid #d5e1ea;
}

.result-title,
.code-title,
.error-title {
  font-size: 26rpx;
  font-weight: 700;
  color: #1d3649;
  margin-bottom: 12rpx;
}

.result-text,
.code-text,
.error-text {
  font-size: 22rpx;
  line-height: 1.6;
  color: #55667b;
  word-break: break-all;
}

.code-text {
  font-family: "Courier New", monospace;
}

.error-demo {
  padding: 24rpx;
  border-radius: 20rpx;
  background: #fef2f2;
  border: 2rpx solid #fecaca;
}

.error-row {
  margin-bottom: 20rpx;
}

.error-label {
  margin-bottom: 12rpx;
  font-size: 26rpx;
  font-weight: 700;
  color: #991b1b;
}

.error-result {
  background: #fef2f2;
  border-color: #fecaca;
}

.error-title {
  color: #991b1b;
}

.error-text {
  color: #b91c1c;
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
</style>