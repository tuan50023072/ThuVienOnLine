<template>
  <div class="overflow-x-hidden">
    <div
      class="bg-zoom h-[80vh] flex justify-center items-center flex-col animation-zoom overflow-x-hidden"
    >
      <p
        class="text-white font-black text-6xl text-center drop-shadow-[0_4px_6px_rgba(0,0,0,0.8)] animate-scale-up"
      >
        Khám phá Thế Giới Từ  Trang Sách
      </p>
      <p
        class="text-white font-black text-xl text-center drop-shadow-[0_4px_6px_rgba(0,0,0,0.8)] pt-5 animate-scale-up"
      >
        Đắm mình vào thế giới sách, từ những câu chuyện cổ điển đến tri thức
        hiện <br />đại, mọi lúc mọi nơi.
      </p>
      <div
      @click="gotoBook"
        class="flex items-center bg-white rounded-full shadow-md w-[600px] p-2 backdrop-blur-sm transition-all duration-300 hover:shadow-xl focus-within:shadow-xl hover:scale-[1.02] mt-5"
      >
        <button class="flex-1 bg-transparent  placeholder-gray-500 text-lg px-4 focus:outline-none text-left text-gray-500">Tìm kiếm sách, thể loại, nhà xuất bản...</button>
        <button
          class="bg-gray-800 hover:bg-gray-700 text-white p-3 rounded-full transition-all duration-200 active:scale-95 shadow-md"
        >
          <i class="fa-solid fa-magnifying-glass"></i>
        </button>
      </div>
    </div>
  </div>
  <div>
    <div class="p-6 bg-gray-100 min-h-screen">
      <h1
        class="text-3xl font-bold text-gray-800 mb-10 flex items-center gap-2 text-center justify-center"
      >
        Nổi Bật Trong Tuần
      </h1>

      <!-- Nếu đang tải -->
      <p v-if="loading" class="text-gray-500 text-lg">Đang tải dữ liệu...</p>

      <!-- Nếu có lỗi -->
      <p v-else-if="error" class="text-red-500 text-lg font-medium">
        {{ error }}
      </p>

      <!-- Danh sách sách -->
      <div
        v-else
        class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6"
      >
        <div
          v-for="book in top10Books"
          :key="book._id"
          @click="
            () => {
              (selectedBook = book), lockScroll();
            }
          "
          class="rounded-md shadow-md overflow-hidden hover:shadow-lg hover:scale-110 transform transition-all duration-600 flex flex-col bg-[#D9D9D9] cursor-pointer"
        >
          <div class="flex justify-between relative  ">
            <img
              :src="book.COVER || '/placeholder.jpg'"
              alt="Ảnh bìa"
              class="ml-5 h-[30vh] w-[10vw] my-5"
              @error="(e) => (e.target.src = '/placeholder.jpg')"
            />
            <div class="p-4 mt-5">
              <h3 class="text-lg font-semibold text-gray-800 mb-2">
                {{ book.TENSACH }}
              </h3>
              <div class="flex justify-between">
                <div>
                  <p class="text-gray-600 text-sm">
                    <span class="font-semibold">Tác giả:</span>
                    {{ book.TACGIA || "Chưa rõ" }}
                  </p>
                  <p class="text-gray-600 text-sm">
                    <span class="font-semibold">Năm Xuất Bản:</span>
                    {{ book.NAMXUATBAN || "—" }}
                  </p>

                  <p>
                    <span
                      class="text-3xl font-bold bg-clip-text text-orange-900 absolute bottom-5"
                    >
                      {{ book.DONGIA }}₫</span
                    >
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <section
    class="bg-gray-100 h-[100vh] flex items-center justify-center"
    ref="box"
    :class="[
      'transition-all duration-700',
      isVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10',
    ]"
  >
    <!-- Bên trái -->
    <div
      class="bg-white flex flex-col md:flex-row items-center justify-between px-10 h-[90%] w-[90%]"
    >
      <div class="w-1/2 md:w-1/2 space-y-6 ml-20">
        <h1 class="text-4xl md:text-5xl font-extrabold text-gray-900">
          Đọc Sách Mọi Lúc, Mọi Nơi
        </h1>
        <p class="text-gray-600 leading-relaxed text-lg">
          Trải nghiệm đọc sách tiện lợi trên mọi thiết bị của bạn. Với giao diện
          thân thiện và tính năng đồng bộ, bạn có thể tiếp tục hành trình tri
          thức của mình dù ở nhà, trên đường, hay bất cứ đâu.
        </p>

        <button
          class="group flex items-center gap-2 bg-gray-900 text-white px-6 py-3 rounded-full shadow-lg hover:bg-gray-800 hover:scale-105 transition-all duration-300"
        >
          <RouterLink to ="/login">Đăng Ký Miễn Phí</RouterLink>
          <span class="transition-transform group-hover:translate-x-1">✦</span>
        </button>
      </div>

      <!-- Bên phải (ảnh) -->
      <div class="w-full md:w-1/2 flex justify-center mt-10 md:mt-0">
        <div class="overflow-hidden rounded-2xl shadow-xl">
          <img
            src="../../public/images/section1.jpg"
            alt="Ảnh minh họa sách"
            class="w-full h-[80vh] object-cover transform transition-transform duration-500 hover:scale-110"
          />
        </div>
      </div>
    </div>
  </section>

  <section
    class="bg-gray-100 h-[100vh] flex items-center justify-center mt-2"
    ref="box1"
    :class="[
      'transition-all duration-700',
      isVisible1 ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10',
    ]"
  >
    <!-- Bên phai -->
    <div
      class="bg-white flex flex-col md:flex-row items-center justify-between h-[90%] w-[90%]"
    >
      <div class="w-1/2 flex justify-center mt-2">
        <div class="overflow-hidden rounded-2xl shadow-xl">
          <img
            src="../../public/images/section2.jpg"
            alt="Ảnh minh họa sách"
            class="w-full h-[80vh] object-cover transform transition-transform duration-500 hover:scale-110"
          />
        </div>
      </div>
      <div class="w-100 md:w-1/2 space-y-6 mr-20">
        <h1 class="text-4xl md:text-5xl font-extrabold text-gray-900">
          Đọc Sách Mọi Lúc, Mọi Nơi
        </h1>
        <p class="text-gray-600 leading-relaxed text-lg">
          Những quyển sách mới nhất luôn được cập nhật. Với hệ thống quán lý
          hiệu quả và tính năng đồng bộ, bạn có thể thỏa sức tìm tòi, khám phá
          và chinh phục giới hạn tri thức của bản thân. Bạn của hôm nay sẽ luôn
          tốt hơn hôm qua !
        </p>

        <button
          class="group flex items-center gap-2 bg-gray-900 text-white px-6 py-3 rounded-full shadow-lg hover:bg-gray-800 hover:scale-105 transition-all duration-300"
        >
          <RouterLink to ="/login">Đăng Nhập Ngay</RouterLink>
          <span class="transition-transform group-hover:translate-x-1">✦</span>
        </button>
      </div>
    </div>
  </section>

  <!-- hien thi khi duoc chon -->
  <BookDetail
    v-if="selectedBook"
    :book="selectedBook"
    @close="
      () => {
        selectedBook = null;
        unlockScroll();
      }
    "
  />
</template>

<script setup>
import { ref, onMounted, computed } from "vue";
import axios from "axios";
import { useAuthStore } from "../stores/auth";

const auth = useAuthStore();

const books = ref([]);
const loading = ref(true);
const error = ref(null);

onMounted(async () => {
  try {
    const res = await axios.get("http://localhost:3000/api/sach");
    books.value = res.data;
  } catch (err) {
    error.value = "Không thể tải dữ liệu!";
  } finally {
    loading.value = false;
  }
});

const top10Books = computed(() => {
  if (!books.value || books.value.length === 0) return [];

  // 2. Xử lý logic
  return [...books.value] 
    .sort((a, b) => b.LUOTMUON - a.LUOTMUON)
    .slice(0, 12); 
});

import BookDetail from "../views/Books/BookDetail.vue";
import { RouterLink } from "vue-router";


const selectedBook = ref(null); // khởi tạo ban đầu khoogn có sách nào được chọn

const lockScroll = () => {
  document.body.style.overflow = "hidden";
};

const unlockScroll = () => {
  document.body.style.overflow = "auto";
};

//luot toi moi hien ra cac section
const box = ref(null);
const box1 = ref(null);
const isVisible = ref(false);
const isVisible1 = ref(false);

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    if (entries[0].isIntersecting) {
      isVisible.value = true;
      isVisible1.value = true;
    }
  });

  observer.observe(box.value);
  observer.observe(box1.value);
});
import { useRouter } from 'vue-router';

// 1. Khởi tạo router
const router = useRouter();
const gotoBook = () => {
  router.push('/book');
};
</script>

<style scoped>
/* ============animation cho background chính ============*/
.bg-zoom {
  position: relative;
  width: 100%;
  height: 90vh;
  overflow: hidden;
}

.bg-zoom::before {
  content: "";
  position: absolute;
  inset: 0;
  background: url("../../public/images/images-home.jpg") center/cover no-repeat;
  transform: scale(2);
  animation: zoomBg 3s ease-in-out forwards;
  will-change: transform;
}

@keyframes zoomBg {
  to {
    transform: scale(1);
  }
}

@keyframes scale-up {
  0% {
    transform: scale(0.5);
    opacity: 0;
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

.animate-scale-up {
  animation: scale-up 2.5 ease-in-out;
}
</style>
