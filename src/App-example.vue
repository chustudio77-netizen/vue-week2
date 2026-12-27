<script setup>
import axios from 'axios'
import { ref, onMounted } from 'vue'
const API_BASE = import.meta.env.VITE_API_BASE;
const API_PATH = import.meta.env.VITE_API_PATH;

const isAuth = ref(false)
const formData = ref({
  username: '',
  password: ''
});
const products = ref([])      // 裝產品列表
const tempProduct = ref(null) // 目前選中的產品

const getProducts = async ()=>{
  try{ 
    const response = await axios.get(`${API_BASE}/api/${API_PATH}/admin/products`);
    console.log('取得產品列表成功', response.data.products);
    products.value = response.data.products;
  }catch(error){
    console.log(`取得產品列表失敗：${error.response?.data?.message}`);
  }
}
const handleSubmit = async () => {
  try {
    const response = await axios.post(
      `${API_BASE}/admin/signin`,
      formData.value,
    );
    const { token, expired } = response.data;

    // cookie
    document.cookie = `hexToken=${token}; path=/; expires=${new Date(expired).toUTCString()};`;

    // 之後的每個請求都會自動帶上 token
    axios.defaults.headers.common.Authorization = token;

    await getProducts();
    isAuth.value = true;
  } catch (error) {
    console.log(`登入失敗：${error.response?.data?.message}`);
  }
};
// 檢查 cookie 內的 token：驗證通過直接進產品頁，否則留在登入頁
// 檢查 cookie 內的 token：驗證通過直接進產品頁，否則留在登入頁
const checkLogin = async () => {
  const token = document.cookie
    .split('; ')
    .find((row) => row.startsWith('hexToken='))
    ?.split('=')[1]

  if (!token) return // 沒有 token，留在登入頁

  axios.defaults.headers.common.Authorization = token

  try {
    await axios.post(`${API_BASE}/api/user/check`) // 驗證 token
    isAuth.value = true                             // 通過才切換到產品頁
    await getProducts()
  } catch (error) {
    console.error(error.response?.data?.message)    // 過期或無效，留在登入頁
  }
}

onMounted(() => {
  checkLogin()
})
</script>

<template>
  <div v-if="!isAuth" class="container text-center mt-5">
    <div class="row justify-content-center align-items-center ">
      <h1 class="h3 mb-3 font-weight-normal">
        請先登入
      </h1>
      <div class="col-8">
        <form id="form" class="form-signin" @submit.prevent="handleSubmit">
          <div class="form-floating mb-3">
            <input v-model="formData.username" type="email" class="form-control" id="username"
              placeholder="name@example.com" required autofocus>
            <label for="username">Email address</label>
          </div>
          <div class="form-floating">
            <input v-model="formData.password" type="password" class="form-control" id="password" placeholder="Password"
              required>
            <label for="password">Password</label>
          </div>
          <button class="btn btn-lg btn-primary w-100 mt-3" type="submit">
            登入
          </button>
        </form>
      </div>
    </div>
    <p class="mt-5 mb-3 text-muted">
      &copy; 2026~∞ - 六角學院
    </p>
  </div>
  <template v-else>
    <div class="container mt-5 ">
      <div class="row py-3">
        <div class="col-md-6">
          <h2>產品列表</h2>

          <table class="table table-hover mt-4">
            <thead>
              <tr>
                <th width="150">產品名稱</th>
                <th width="120">
                  原價
                </th>
                <th width="120">
                  售價
                </th>
                <th width="150">
                  是否啟用
                </th>
                <th width="120">
                  查看細節
                </th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in products" :key="item.id">
                <td width="150">{{ item.title }}</td>
                <td width="120">
                  {{ item.origin_price }}
                </td>
                <td width="120">
                  {{ item.price }}
                </td>
                <td width="150">
                  <span v-if="item.is_enabled" class="text-success">啟用</span>
                  <span v-else>未啟用</span>
                </td>
                <td width="120">
                  <button type="button" class="btn btn-primary" v-on:click="tempProduct = item">查看細節</button>
                </td>
              </tr>
            </tbody>
          </table>
          <p>目前有 <span>{{ products.length }}</span> 項產品</p>
        </div>
        <div class="col-md-6">
          <h2>單一產品細節</h2>
          <template v-if="tempProduct">
            <div class="card mb-3">
              <img :src="tempProduct.imageUrl" class="card-img-top primary-image" alt="主圖">
              <div class="card-body">
                <h5 class="card-title">
                  {{ tempProduct.title }}
                  <span class="badge bg-primary ms-2">{{ tempProduct.category }}</span>
                </h5>
                <p class="card-text">商品描述：{{ tempProduct.description }}</p>
                <p class="card-text">商品內容：{{ tempProduct.content }}</p>
                <div class="d-flex">
                  <p class="card-text me-2">{{ tempProduct.price }}</p>
                  <p class="card-text text-secondary"><del>{{ tempProduct.origin_price }}</del></p>
                  元 / {{ tempProduct.unit }}
                </div>
              </div>

              <template v-for="image in tempProduct.imagesUrl" :key="image">
                <img :src="image" alt="" class="images m-2" />
              </template>

            </div>
          </template>
          <p v-else class="text-secondary">請選擇一個商品查看</p>

        </div>
      </div>
    </div>
  </template>
</template>

<style scoped>

</style>
