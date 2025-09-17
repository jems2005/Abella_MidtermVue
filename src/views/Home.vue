<!-- eslint-disable vue/multi-word-component-names -->
<script setup name="HomeView">
import { ref, onMounted } from "vue"

const productName = ref("")
const productPrice = ref("")
const errors = ref([])

const products = ref([])
const query = ref("")
const result = ref(null)
const error = ref("")

const validateForm = () => {
  errors.value = []
  if (!productName.value) errors.value.push("Product name is required.")
  if (!productPrice.value) errors.value.push("Product price is required.")
  else if (isNaN(productPrice.value)) errors.value.push("Price must be a number.")
}

const fetchProducts = async () => {
  const res = await fetch("https://fakestoreapi.com/products?limit=6")
  products.value = await res.json()
}
onMounted(fetchProducts)

const searchProduct = async () => {
  error.value = ""
  result.value = null
  try {
    const res = await fetch("https://fakestoreapi.com/products")
    const data = await res.json()
    const found = data.find(p =>
      p.title.toLowerCase().includes(query.value.toLowerCase())
    )
    if (!found) throw new Error("No product found.")
    result.value = found
  } catch (err) {
    error.value = err.message
  }
}
</script>

<template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-md-8">
        <h2>Add Product</h2>
        <form @submit.prevent="validateForm" class="mb-3">
          <div class="mb-3">
            <label class="form-label">Product Name</label>
            <input v-model="productName" type="text" class="form-control" />
          </div>
          <div class="mb-3">
            <label class="form-label">Product Price</label>
            <input v-model="productPrice" type="text" class="form-control" />
          </div>
          <button class="btn btn-success">Validate</button>
        </form>

        <div v-if="errors.length" class="alert alert-danger">
          <ul>
            <li v-for="(err, i) in errors" :key="i">{{ err }}</li>
          </ul>
        </div>

        <hr />

        <h2>Product Catalog (from API)</h2>
        <div class="row">
          <div v-for="p in products" :key="p.id" class="col-md-6 col-lg-4">
            <div class="card mb-3 h-100 shadow-sm">
              <img :src="p.image" class="card-img-top" style="height:200px; object-fit:contain;" />
              <div class="card-body">
                <h5 class="card-title">{{ p.title }}</h5>
                <p class="card-text">${{ p.price }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="col-md-2">
        <h2>Search Product</h2>
        <form @submit.prevent="searchProduct" class="mb-3">
          <input
            v-model="query"
            type="text"
            class="form-control"
            placeholder="Enter product name"
          />
          <button class="btn btn-primary w-100 mt-2">Search</button>
        </form>

        <div v-if="error" class="alert alert-danger">{{ error }}</div>

        <div v-if="result" class="card shadow-sm">
          <img :src="result.image" class="card-img-top" style="height:200px; object-fit:contain;" />
          <div class="card-body">
            <h5 class="card-title">{{ result.title }}</h5>
            <p class="card-text">${{ result.price }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
