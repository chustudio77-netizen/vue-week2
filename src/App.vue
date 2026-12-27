<script setup>
import axios from 'axios'
import { ref, onMounted } from 'vue'

const API_BASE = import.meta.env.VITE_API_BASE
const API_PATH = import.meta.env.VITE_API_PATH

// ===== 狀態 =====
const isChecking = ref(true)   // 重新整理時，正在檢查 token（避免先閃一下登入頁）
const isAuth = ref(false)      // 是否已登入
const isLoading = ref(false)   // 登入按鈕是否在等待中
const errorMessage = ref('')   // 登入失敗的訊息

const formData = ref({
  username: '',
  password: '',
})

const products = ref([])      // 產品列表
const tempProduct = ref(null) // 目前選中的產品

// 金額加上千分位：1200 → 1,200
const toCurrency = (num) => Number(num || 0).toLocaleString('zh-TW')

// ===== 取得產品列表 =====
const getProducts = async () => {
  try {
    const response = await axios.get(`${API_BASE}/api/${API_PATH}/admin/products`)
    products.value = response.data.products
  } catch (error) {
    console.log(`取得產品列表失敗：${error.response?.data?.message}`)
  }
}

// ===== 登入 =====
const handleSubmit = async () => {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const response = await axios.post(`${API_BASE}/admin/signin`, formData.value)
    const { token, expired } = response.data

    // expires 需要 GMT 格式的日期字串
    document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`

    // 之後的每個請求都會自動帶上 token
    axios.defaults.headers.common.Authorization = token

    await getProducts()
    isAuth.value = true
    formData.value.password = '' // 登入成功後清掉密碼
  } catch (error) {
    errorMessage.value = error.response?.data?.message || '登入失敗，請稍後再試'
  } finally {
    isLoading.value = false
  }
}

// ===== 登出 =====
const handleLogout = async () => {
  try {
    await axios.post(`${API_BASE}/logout`)
  } catch (error) {
    console.log(`登出失敗：${error.response?.data?.message}`)
  } finally {
    // 不管 API 成功與否，都把本機的登入狀態清乾淨
    document.cookie = 'hexToken=; path=/; expires=Thu, 01 Jan 1970 00:00:00 GMT;'
    delete axios.defaults.headers.common.Authorization
    isAuth.value = false
    products.value = []
    tempProduct.value = null
  }
}

// ===== 檢查 cookie 內的 token：驗證通過直接進產品頁，否則留在登入頁 =====
const checkLogin = async () => {
  const token = document.cookie
    .split('; ')
    .find((row) => row.startsWith('hexToken='))
    ?.split('=')[1]

  if (!token) {
    isChecking.value = false
    return
  }

  axios.defaults.headers.common.Authorization = token

  try {
    await axios.post(`${API_BASE}/api/user/check`)
    isAuth.value = true
    await getProducts()
  } catch (error) {
    console.error(error.response?.data?.message)
  } finally {
    isChecking.value = false
  }
}

onMounted(() => {
  checkLogin()
})
</script>

<template>
  <!-- ===== 檢查登入狀態中 ===== -->
  <div v-if="isChecking" class="min-vh-100 d-flex justify-content-center align-items-center">
    <div class="spinner-border text-primary" role="status">
      <span class="visually-hidden">載入中...</span>
    </div>
  </div>

  <!-- ===== 登入頁 ===== -->
  <div
    v-else-if="!isAuth"
    class="login-page min-vh-100 d-flex flex-column justify-content-center align-items-center bg-light px-3"
  >
    <div class="card shadow-sm border-0 login-card w-100">
      <div class="card-body p-4 p-md-5">
        <div class="text-center mb-4">
          <h1 class="h3 fw-bold mb-1">後台管理系統</h1>
          <p class="text-muted mb-0">請先登入</p>
        </div>

        <div v-if="errorMessage" class="alert alert-danger py-2" role="alert">
          {{ errorMessage }}
        </div>

        <form @submit.prevent="handleSubmit">
          <div class="form-floating mb-3">
            <input
              id="username"
              v-model="formData.username"
              type="email"
              class="form-control"
              placeholder="name@example.com"
              required
              autofocus
            >
            <label for="username">Email</label>
          </div>
          <div class="form-floating mb-4">
            <input
              id="password"
              v-model="formData.password"
              type="password"
              class="form-control"
              placeholder="Password"
              required
            >
            <label for="password">密碼</label>
          </div>
          
          <button class="btn btn-primary btn-lg w-100" type="submit" :disabled="isLoading">
            <span v-if="isLoading" class="spinner-border spinner-border-sm me-2" role="status"></span>
            {{ isLoading ? '登入中...' : '登入' }}
          </button>
        </form>
      </div>
    </div>

    <p class="mt-4 mb-0 text-muted small">&copy; 2026~∞ - 六角學院</p>
  </div>

  <!-- ===== 產品頁 ===== -->
  <template v-else>
    <!-- 導覽列 -->
    <nav class="navbar navbar-dark bg-dark">
      <div class="container">
        <span class="navbar-brand fw-bold">後台管理系統</span>
        <button type="button" class="btn btn-outline-light btn-sm" @click="handleLogout">
          登出
        </button>
      </div>
    </nav>

    <main class="container py-4">
      <div class="row g-4">
        <!-- 左：產品列表 -->
        <div class="col-lg-7">
          <div class="d-flex justify-content-between align-items-center mb-3">
            <h2 class="h4 fw-bold mb-0">產品列表</h2>
            <span class="badge bg-secondary">共 {{ products.length }} 項</span>
          </div>

          <div class="card border-0 shadow-sm">
            <div class="table-responsive">
              <table class="table table-hover align-middle mb-0">
                <thead class="table-light">
                  <tr>
                    <th scope="col">產品</th>
                    <th scope="col" class="text-end">原價</th>
                    <th scope="col" class="text-end">售價</th>
                    <th scope="col" class="text-center">狀態</th>
                    <th scope="col" class="text-center">操作</th>
                  </tr>
                </thead>
                <tbody>
                  <tr
                    v-for="item in products"
                    :key="item.id"
                    :class="{ 'table-active': tempProduct?.id === item.id }"
                  >
                    <td>
                      <div class="d-flex align-items-center">
                        <img :src="item.imageUrl" :alt="item.title" class="product-thumb rounded me-3">
                        <div>
                          <div class="fw-semibold">{{ item.title }}</div>
                          <small class="text-muted">{{ item.category }}</small>
                        </div>
                      </div>
                    </td>
                    <td class="text-end text-muted">
                      <del>{{ toCurrency(item.origin_price) }}</del>
                    </td>
                    <td class="text-end fw-semibold">{{ toCurrency(item.price) }}</td>
                    <td class="text-center">
                      <span v-if="item.is_enabled" class="badge bg-success">啟用</span>
                      <span v-else class="badge bg-secondary">未啟用</span>
                    </td>
                    <td class="text-center">
                      <button
                        type="button"
                        class="btn btn-outline-primary btn-sm"
                        @click="tempProduct = item"
                      >
                        查看細節
                      </button>
                    </td>
                  </tr>
                  <tr v-if="products.length === 0">
                    <td colspan="5" class="text-center text-muted py-5">目前沒有產品</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>

        <!-- 右：單一產品細節 -->
        <div class="col-lg-5">
          <h2 class="h4 fw-bold mb-3">單一產品細節</h2>

          <div v-if="tempProduct" class="card border-0 shadow-sm detail-card">
            <img :src="tempProduct.imageUrl" class="card-img-top main-image" alt="主圖">
            <div class="card-body">
              <div class="d-flex align-items-center mb-2">
                <h3 class="h5 fw-bold mb-0 me-2">{{ tempProduct.title }}</h3>
                <span class="badge bg-primary">{{ tempProduct.category }}</span>
              </div>

              <p class="mb-3">
                <span class="fs-4 fw-bold text-danger me-2">NT$ {{ toCurrency(tempProduct.price) }}</span>
                <del class="text-muted">NT$ {{ toCurrency(tempProduct.origin_price) }}</del>
                <span class="text-muted"> / {{ tempProduct.unit }}</span>
              </p>

              <h4 class="h6 fw-bold">商品描述</h4>
              <p class="text-muted">{{ tempProduct.description }}</p>

              <h4 class="h6 fw-bold">商品內容</h4>
              <p class="text-muted">{{ tempProduct.content }}</p>

              <template v-if="tempProduct.imagesUrl?.length">
                <h4 class="h6 fw-bold">更多圖片</h4>
                <div class="row g-2">
                  <div v-for="image in tempProduct.imagesUrl" :key="image" class="col-4">
                    <img :src="image" alt="" class="sub-image rounded w-100">
                  </div>
                </div>
              </template>
            </div>
          </div>

          <div v-else class="card border-0 shadow-sm">
            <div class="card-body text-center text-muted py-5">
              請從左側選擇一個商品查看
            </div>
          </div>
        </div>
      </div>
    </main>
  </template>
</template>

