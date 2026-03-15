<template>
  <scroll-view class="page" scroll-y>
    <view class="hero">
      <text class="eyebrow">LOCAL STORAGE</text>
      <text class="title">本地缓存练习</text>
      <text class="subtitle">学习数据存储、读取、删除和清理操作</text>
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
      <text class="panel-title">同步存储示例</text>
      <view class="demo-box">
        <view class="demo-row">
          <text class="demo-label">存储键名</text>
          <input v-model="syncKey" class="demo-input" placeholder="输入键名" />
        </view>
        <view class="demo-row">
          <text class="demo-label">存储值</text>
          <input v-model="syncValue" class="demo-input" placeholder="输入值" />
        </view>
        <view class="button-row">
          <button class="demo-btn" @click="handleSyncSet">存储数据</button>
          <button class="demo-btn secondary" @click="handleSyncGet">
            读取数据
          </button>
          <button class="demo-btn danger" @click="handleSyncRemove">
            删除数据
          </button>
        </view>
        <view v-if="syncResult" class="result-box">
          <text class="result-title">操作结果</text>
          <text class="result-text">{{ syncResult }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">异步存储示例</text>
      <view class="demo-box">
        <view class="demo-row">
          <text class="demo-label">存储键名</text>
          <input v-model="asyncKey" class="demo-input" placeholder="输入键名" />
        </view>
        <view class="demo-row">
          <text class="demo-label">存储值</text>
          <input v-model="asyncValue" class="demo-input" placeholder="输入值" />
        </view>
        <view class="button-row">
          <button
            class="demo-btn"
            :loading="asyncLoading"
            @click="handleAsyncSet"
          >
            {{ asyncLoading ? "存储中..." : "存储数据" }}
          </button>
          <button
            class="demo-btn secondary"
            :loading="asyncLoading"
            @click="handleAsyncGet"
          >
            {{ asyncLoading ? "读取中..." : "读取数据" }}
          </button>
          <button
            class="demo-btn danger"
            :loading="asyncLoading"
            @click="handleAsyncRemove"
          >
            {{ asyncLoading ? "删除中..." : "删除数据" }}
          </button>
        </view>
        <view v-if="asyncResult" class="result-box">
          <text class="result-title">操作结果</text>
          <text class="result-text">{{ asyncResult }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">对象存储示例</text>
      <view class="demo-box">
        <view class="demo-row">
          <text class="demo-label">用户信息</text>
          <textarea
            v-model="userInfo"
            class="demo-textarea"
            placeholder="输入JSON格式的用户信息"
          />
        </view>
        <view class="button-row">
          <button class="demo-btn" @click="handleSaveUser">保存用户信息</button>
          <button class="demo-btn secondary" @click="handleLoadUser">
            读取用户信息
          </button>
          <button class="demo-btn danger" @click="handleClearUser">
            清除用户信息
          </button>
        </view>
        <view v-if="userResult" class="result-box">
          <text class="result-title">用户信息</text>
          <text class="result-text">{{ userResult }}</text>
        </view>
      </view>
    </view>

    <view class="panel">
      <text class="panel-title">存储信息查看</text>
      <view class="info-box">
        <view class="info-row">
          <text class="info-label">存储空间大小</text>
          <text class="info-value">{{ storageInfo.limitSize }} MB</text>
        </view>
        <view class="info-row">
          <text class="info-label">当前使用大小</text>
          <text class="info-value">{{ storageInfo.currentSize }} KB</text>
        </view>
        <view class="info-row">
          <text class="info-label">存储键数量</text>
          <text class="info-value">{{ storageInfo.keys.length }} 个</text>
        </view>
      </view>
      <button class="demo-btn full-width" @click="handleGetStorageInfo">
        刷新存储信息
      </button>
    </view>

    <view class="panel">
      <text class="panel-title">清理缓存</text>
      <view class="clean-box">
        <view class="clean-item">
          <text class="clean-title">清理指定数据</text>
          <input
            v-model="cleanKey"
            class="demo-input"
            placeholder="输入要清理的键名"
          />
          <button class="demo-btn secondary" @click="handleCleanKey">
            清理
          </button>
        </view>
        <view class="clean-divider"></view>
        <view class="clean-item">
          <text class="clean-title">清理所有数据</text>
          <text class="clean-desc">这将清除所有本地存储的数据</text>
          <button class="demo-btn danger" @click="handleCleanAll">
            清理全部
          </button>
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
import { ref, onMounted } from "vue";

const features = [
  "setStorageSync/getStorageSync",
  "setStorage/getStorage",
  "removeStorageSync/removeStorage",
  "clearStorage/clearStorage",
  "getStorageInfo/getStorageInfo",
];

const bestPractices = [
  "敏感数据不要存储在本地缓存中",
  "存储前对数据进行序列化，读取后反序列化",
  "合理设置缓存过期时间，避免数据过期",
  "定期清理无用数据，释放存储空间",
  "使用异步方法避免阻塞主线程",
  "对存储的数据进行加密处理",
  "注意存储空间限制，避免超出限制",
  "做好异常处理，避免存储失败导致应用崩溃",
];

const syncKey = ref("");
const syncValue = ref("");
const syncResult = ref("");

const asyncKey = ref("");
const asyncValue = ref("");
const asyncResult = ref("");
const asyncLoading = ref(false);

const userInfo = ref("");
const userResult = ref("");

const cleanKey = ref("");

const storageInfo = ref({
  limitSize: 10,
  currentSize: 0,
  keys: [],
});

const handleSyncSet = () => {
  if (!syncKey.value || !syncValue.value) {
    uni.showToast({
      title: "请输入键名和值",
      icon: "none",
    });
    return;
  }

  try {
    uni.setStorageSync(syncKey.value, syncValue.value);
    syncResult.value = `成功存储：${syncKey.value} = ${syncValue.value}`;
    uni.showToast({
      title: "存储成功",
      icon: "success",
    });
    handleGetStorageInfo();
  } catch (error) {
    syncResult.value = `存储失败：${error.message}`;
    uni.showToast({
      title: "存储失败",
      icon: "none",
    });
  }
};

const handleSyncGet = () => {
  if (!syncKey.value) {
    uni.showToast({
      title: "请输入键名",
      icon: "none",
    });
    return;
  }

  try {
    const value = uni.getStorageSync(syncKey.value);
    if (value === "") {
      syncResult.value = `键 "${syncKey.value}" 不存在或值为空`;
    } else {
      syncResult.value = `读取成功：${syncKey.value} = ${value}`;
    }
  } catch (error) {
    syncResult.value = `读取失败：${error.message}`;
  }
};

const handleSyncRemove = () => {
  if (!syncKey.value) {
    uni.showToast({
      title: "请输入键名",
      icon: "none",
    });
    return;
  }

  try {
    uni.removeStorageSync(syncKey.value);
    syncResult.value = `成功删除键：${syncKey.value}`;
    uni.showToast({
      title: "删除成功",
      icon: "success",
    });
    handleGetStorageInfo();
  } catch (error) {
    syncResult.value = `删除失败：${error.message}`;
    uni.showToast({
      title: "删除失败",
      icon: "none",
    });
  }
};

const handleAsyncSet = async () => {
  if (!asyncKey.value || !asyncValue.value) {
    uni.showToast({
      title: "请输入键名和值",
      icon: "none",
    });
    return;
  }

  asyncLoading.value = true;
  asyncResult.value = "";

  try {
    await uni.setStorage({
      key: asyncKey.value,
      data: asyncValue.value,
    });
    asyncResult.value = `成功存储：${asyncKey.value} = ${asyncValue.value}`;
    uni.showToast({
      title: "存储成功",
      icon: "success",
    });
    handleGetStorageInfo();
  } catch (error) {
    asyncResult.value = `存储失败：${error.message}`;
    uni.showToast({
      title: "存储失败",
      icon: "none",
    });
  } finally {
    asyncLoading.value = false;
  }
};

const handleAsyncGet = async () => {
  if (!asyncKey.value) {
    uni.showToast({
      title: "请输入键名",
      icon: "none",
    });
    return;
  }

  asyncLoading.value = true;
  asyncResult.value = "";

  try {
    const res = await uni.getStorage({
      key: asyncKey.value,
    });
    asyncResult.value = `读取成功：${asyncKey.value} = ${res.data}`;
  } catch (error) {
    asyncResult.value = `读取失败：${error.message || "键不存在"}`;
  } finally {
    asyncLoading.value = false;
  }
};

const handleAsyncRemove = async () => {
  if (!asyncKey.value) {
    uni.showToast({
      title: "请输入键名",
      icon: "none",
    });
    return;
  }

  asyncLoading.value = true;
  asyncResult.value = "";

  try {
    await uni.removeStorage({
      key: asyncKey.value,
    });
    asyncResult.value = `成功删除键：${asyncKey.value}`;
    uni.showToast({
      title: "删除成功",
      icon: "success",
    });
    handleGetStorageInfo();
  } catch (error) {
    asyncResult.value = `删除失败：${error.message}`;
    uni.showToast({
      title: "删除失败",
      icon: "none",
    });
  } finally {
    asyncLoading.value = false;
  }
};

const handleSaveUser = () => {
  if (!userInfo.value) {
    uni.showToast({
      title: "请输入用户信息",
      icon: "none",
    });
    return;
  }

  try {
    let data;
    try {
      data = JSON.parse(userInfo.value);
    } catch (e) {
      throw new Error("JSON格式错误");
    }

    uni.setStorageSync("userInfo", data);
    userResult.value = `成功保存用户信息：${JSON.stringify(data, null, 2)}`;
    uni.showToast({
      title: "保存成功",
      icon: "success",
    });
    handleGetStorageInfo();
  } catch (error) {
    userResult.value = `保存失败：${error.message}`;
    uni.showToast({
      title: "保存失败",
      icon: "none",
    });
  }
};

const handleLoadUser = () => {
  try {
    const data = uni.getStorageSync("userInfo");
    if (!data) {
      userResult.value = "用户信息不存在";
      return;
    }
    userResult.value = `用户信息：${JSON.stringify(data, null, 2)}`;
    userInfo.value = JSON.stringify(data, null, 2);
  } catch (error) {
    userResult.value = `读取失败：${error.message}`;
  }
};

const handleClearUser = () => {
  try {
    uni.removeStorageSync("userInfo");
    userResult.value = "已清除用户信息";
    userInfo.value = "";
    uni.showToast({
      title: "清除成功",
      icon: "success",
    });
    handleGetStorageInfo();
  } catch (error) {
    userResult.value = `清除失败：${error.message}`;
  }
};

const handleGetStorageInfo = () => {
  try {
    const info = uni.getStorageInfoSync();
    storageInfo.value = {
      limitSize: info.limitSize,
      currentSize: info.currentSize,
      keys: info.keys,
    };
  } catch (error) {
    uni.showToast({
      title: "获取存储信息失败",
      icon: "none",
    });
  }
};

const handleCleanKey = () => {
  if (!cleanKey.value) {
    uni.showToast({
      title: "请输入键名",
      icon: "none",
    });
    return;
  }

  uni.showModal({
    title: "确认清理",
    content: `确定要清理键 "${cleanKey.value}" 的数据吗？`,
    success: (res) => {
      if (res.confirm) {
        try {
          uni.removeStorageSync(cleanKey.value);
          uni.showToast({
            title: "清理成功",
            icon: "success",
          });
          cleanKey.value = "";
          handleGetStorageInfo();
        } catch (error) {
          uni.showToast({
            title: "清理失败",
            icon: "none",
          });
        }
      }
    },
  });
};

const handleCleanAll = () => {
  uni.showModal({
    title: "确认清理",
    content: "确定要清理所有本地存储的数据吗？此操作不可恢复！",
    confirmColor: "#dc2626",
    success: (res) => {
      if (res.confirm) {
        try {
          uni.clearStorageSync();
          uni.showToast({
            title: "清理成功",
            icon: "success",
          });
          handleGetStorageInfo();
        } catch (error) {
          uni.showToast({
            title: "清理失败",
            icon: "none",
          });
        }
      }
    },
  });
};

onMounted(() => {
  handleGetStorageInfo();
});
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
.feature-text,
.tip-text,
.info-label,
.info-value,
.clean-title,
.clean-desc {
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
.demo-textarea {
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
  gap: 12rpx;
  margin-top: 20rpx;
  flex-wrap: wrap;
}

.demo-btn {
  flex: 1;
  min-width: 120rpx;
  background: #18384e;
  color: #fff8ea;
  border-radius: 18rpx;
}

.demo-btn.secondary {
  background: #dde9ef;
  color: #1d3649;
}

.demo-btn.danger {
  background: #fef2f2;
  color: #dc2626;
  border: 2rpx solid #fecaca;
}

.demo-btn.full-width {
  width: 100%;
  margin-top: 20rpx;
}

.result-box {
  margin-top: 20rpx;
  padding: 20rpx;
  border-radius: 18rpx;
  background: #f7fafc;
  border: 2rpx solid #d5e1ea;
}

.result-title {
  font-size: 26rpx;
  font-weight: 700;
  color: #1d3649;
  margin-bottom: 12rpx;
}

.result-text {
  font-size: 22rpx;
  line-height: 1.6;
  color: #55667b;
  word-break: break-all;
}

.info-box {
  padding: 24rpx;
  border-radius: 20rpx;
  background: #f8fafc;
  border: 2rpx solid #e2e8f0;
}

.info-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16rpx 0;
  border-bottom: 2rpx solid #e2e8f0;
}

.info-row:last-child {
  border-bottom: none;
}

.info-label {
  font-size: 26rpx;
  color: #64748b;
}

.info-value {
  font-size: 26rpx;
  font-weight: 700;
  color: #334155;
}

.clean-box {
  padding: 24rpx;
  border-radius: 20rpx;
  background: #fef2f2;
  border: 2rpx solid #fecaca;
}

.clean-item {
  padding: 20rpx;
}

.clean-divider {
  height: 2rpx;
  background: #fecaca;
  margin: 20rpx 0;
}

.clean-title {
  font-size: 26rpx;
  font-weight: 700;
  color: #991b1b;
  margin-bottom: 12rpx;
}

.clean-desc {
  font-size: 24rpx;
  color: #b91c1c;
  margin-bottom: 16rpx;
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