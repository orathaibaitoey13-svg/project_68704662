<!-- src/App.vue -->
<template>
  <div>

    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg bg-dark navbar-dark">
      <div class="container">
        <a class="navbar-brand fw-bold" href="#">
          🛍️ MyShop
        </a>

        <button
          class="navbar-toggler"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#navbarNav"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <a class="nav-link active" href="#">หน้าแรก</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#products">สินค้า</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">โปรโมชั่น</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="#">ติดต่อเรา</a>
            </li>
          </ul>
        </div>
      </div>
    </nav>


    <!-- Hero -->
    <section class="hero">
      <div class="container">
        <div class="row align-items-center">

          <div class="col-md-6">
            <span class="badge bg-warning text-dark mb-3">
              🔥 โปรโมชั่นพิเศษ
            </span>

            <h1 class="display-4 fw-bold">
              ช้อปง่าย<br>
              ราคาสบายกระเป๋า
            </h1>

            <p class="lead text-muted mt-3">
              สินค้าคุณภาพ ราคาพิเศษ พร้อมส่งถึงบ้านคุณ
            </p>

            <a href="#products" class="btn btn-dark btn-lg mt-3">
              ดูสินค้า
            </a>
          </div>

          <div class="col-md-6 mt-4 mt-md-0">
            <img
              src="https://images.unsplash.com/photo-1441986300917-64674bd600d8?auto=format&fit=crop&w=1000&q=80"
              class="img-fluid rounded-4 shadow"
              alt="Shopping"
            >
          </div>

        </div>
      </div>
    </section>


    <!-- Products -->
    <section id="products" class="py-5">
      <div class="container">

        <div class="text-center mb-5">
          <h2 class="fw-bold">สินค้าขายดี</h2>
          <p class="text-muted">
            สินค้ายอดนิยมของร้าน
          </p>
        </div>

        <div class="row g-4">

          <div
            v-for="product in products"
            :key="product.id"
            class="col-12 col-sm-6 col-lg-3"
          >
            <div class="card product-card border-0 shadow-sm h-100">

              <img
                :src="product.image"
                :alt="product.name"
                class="card-img-top product-image"
              >

              <div class="card-body">

                <small class="text-muted">
                  {{ product.category }}
                </small>

                <h5 class="fw-bold mt-2">
                  {{ product.name }}
                </h5>

                <div class="text-warning mb-2">
                  ★★★★★
                </div>

                <div>
                  <span class="text-danger fw-bold fs-5">
                    ฿{{ product.price.toLocaleString() }}
                  </span>

                  <del
                    v-if="product.oldPrice"
                    class="text-muted ms-2"
                  >
                    ฿{{ product.oldPrice.toLocaleString() }}
                  </del>
                </div>

                <button class="btn btn-dark w-100 mt-3">
                  ดูรายละเอียด
                </button>

              </div>
            </div>
          </div>

        </div>
      </div>
    </section>


    <!-- Promotion -->
    <section class="py-5">
      <div class="container">

        <div class="promotion text-white rounded-4 p-5">
          <div class="row align-items-center">

            <div class="col-md-8">
              <h2 class="fw-bold">
                ลดสูงสุด 50% 🎉
              </h2>

              <p class="mb-0">
                โปรโมชั่นพิเศษสำหรับลูกค้าใหม่
              </p>
            </div>

            <div class="col-md-4 text-md-end mt-3 mt-md-0">
              <button class="btn btn-warning btn-lg">
                ช้อปเลย
              </button>
            </div>

          </div>
        </div>

      </div>
    </section>

  </div>
</template>


<script setup>

const products = [
  {
    id: 1,
    name: 'เสื้อยืด Premium',
    category: 'แฟชั่น',
    price: 590,
    oldPrice: 790,
    image:
      'https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?auto=format&fit=crop&w=600&q=80'
  },

  {
    id: 2,
    name: 'หูฟัง Wireless',
    category: 'อิเล็กทรอนิกส์',
    price: 1290,
    oldPrice: 1590,
    image:
      'https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=600&q=80'
  },

  {
    id: 3,
    name: 'รองเท้า Sneaker',
    category: 'รองเท้า',
    price: 1890,
    oldPrice: 2290,
    image:
      'https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=600&q=80'
  },

  {
    id: 4,
    name: 'กระเป๋า Leather',
    category: 'กระเป๋า',
    price: 2490,
    oldPrice: 2990,
    image:
      'https://images.unsplash.com/photo-1553062407-98eeb64c6a62?auto=format&fit=crop&w=600&q=80'
  }
]

</script>


<style scoped>

.hero {
  padding: 80px 0;
  background: #f8f9fa;
}

.product-card {
  transition: 0.3s;
  overflow: hidden;
}

.product-card:hover {
  transform: translateY(-8px);
}

.product-image {
  height: 250px;
  object-fit: cover;
}

.promotion {
  background: linear-gradient(
    135deg,
    #212529,
    #495057
  );
}

</style>
