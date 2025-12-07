<template>
  <div class="min-h-screen w-full">
    <div class="p-4 bg-white shadow rounded space-y-4">
      <h1 class="text-center my-10 text-3xl font-extrabold"> Tất cả Sách</h1>

      <div
        class="flex items-center bg-gray-200 rounded-full  w-full px-2 py-5 backdrop-blur-sm transition-all duration-300 hover:shadow-xl focus-within:shadow-xl hover:scale-[1.02] mt-5"
      >
        <input
          type="text"
          v-model="searchQuery"
          placeholder="Tìm kiếm sách, tác giả, thể loại..."
          class="flex-1 bg-transparent text-gray-900 placeholder-gray-500 text-lg px-4 focus:outline-none"
        />
      </div>
      <!-- Lọc theo loại -->
      <div class="flex">
        <div class="w-1/4 ml-5">
          <label class="block text-sm font-medium mb-2">Nhà xuất bản</label>
          <select
            v-model="filter.nxb"
            class="w-full bg-gray-200 px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-green-300"
          >
            <option value="">Tất cả</option>
            <option v-for="nxb in nxbsUnique" :key="nxb" :value="nxb">
              {{ nxb }}
            </option>
          </select>
        </div>
        <div class="w-1/4 ml-4 mr-4">
          <label class="block text-sm font-medium mb-2">Thể loại</label>
          <select
            v-model="filter.theloai"
            class="w-full bg-gray-200 px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-green-300"
          >
            <option value="">Tất cả</option>
            <option
              v-for="theLoai in theLoaiUnique"
              :key="theLoai"
              :value="theLoai"
            >
              {{ theLoai }}
            </option>
          </select>
        </div>
        <!-- Lọc theo giá -->
        <div class="w-full">
          <label class="block text-sm font-medium mb-2">Khoảng giá</label>
          <div class="flex items-center space-x-3">
            Từ:
            <input
              type="number"
              placeholder="Min"
              v-model="filter.minPrice"
              class="w-full bg-gray-200 px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-green-300 ml-3 mr-3"
            />
            đến:
            <input
              type="number"
              placeholder="Max"
              v-model="filter.maxPrice"
              class="w-full bg-gray-200 px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-green-300 ml-3"
            />
            <button
              @click="filter.resetFilters()"
              class="bg-gray-200 px-3 py-2 rounded ml-5 whitespace-nowrap"
            >
              Đặt lại
            </button>
          </div>
        </div>
      </div>
      
    </div>

    <div class="grid grid-cols-4 gap-6 mt-4 p-4">
      <div
        v-for="p in filteredProducts"
        :key="p._id"
        @click="
          () => {
            (selectedBook = p), lockScroll();
          }
        "
        class="rounded-md shadow-md overflow-hidden hover:shadow-lg hover:scale-110 transform transition-all duration-600 flex flex-col bg-[#D9D9D9] cursor-pointer"
      >
        <div class="flex justify-between relative">
          <img
            :src="p.COVER || '/placeholder.jpg'"
            alt="Ảnh bìa"
            class="ml-5 h-[30vh] w-[10vw] my-5"
            @error="(e) => (e.target.src = '/placeholder.jpg')"
          />
          <div class="p-4 mt-5">
            <h3 class="text-lg font-bold text-gray-800 mb-2">
              {{ p.TENSACH }}
            </h3>
            <div class="flex justify-between">
              <div>
                <p class="text-gray-600 text-sm">
                  <span class="font-semibold">Tác giả:</span>
                  {{ p.TACGIA || "Chưa rõ" }}
                </p>
                <p class="text-gray-600 text-sm">
                  <span class="font-semibold">Nhà Xuất Bản:</span>
                  {{ p.MANXB.TENNXB || "—" }}
                </p>
                <p class="text-gray-600 text-sm">
                  <span class="font-semibold">Thể Loại:</span>
                  {{ p.THELOAI.TenTheLoai || "—" }}
                </p>

                <p>
                  <span
                    class="text-3xl font-bold bg-clip-text text-orange-900 absolute bottom-5"
                  >
                    {{ p.DONGIA }}₫</span
                  >
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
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
import { computed, onMounted, ref } from "vue";
import axios from "axios";
import { useFilterStore } from "../../stores/auth";
import BookDetail from "./BookDetail.vue";

const products = ref([]);
const filter = useFilterStore();

onMounted(async () => {
  try {
    const book = await axios.get("http://localhost:3000/api/sach");
    products.value = book.data;

    const res = await axios.get("http://localhost:3000/api/nxb");
    nxbs.value = res.data; // danh sách NXB

    const res1 = await axios.get("http://localhost:3000/api/theloai");
    theLoais.value = res1.data;

    theLoaiUnique.value = [
      ...new Set(theLoais.value.map((theLoai) => theLoai.TenTheLoai)),
    ];

    nxbsUnique.value = [...new Set(nxbs.value.map((nxb) => nxb.TENNXB))];
  } catch (err) {
    console.error(err);
  }
});

const selectedBook = ref(null); // khởi tạo ban đầu khoogn có sách nào được chọn
const searchQuery = ref("");

const filteredProducts = computed(() => {
  if (!products.value) return [];
  return products.value.filter((p) => {

    const query = searchQuery.value.trim().toLowerCase();
    const tenSach = p.TENSACH?.toLowerCase().includes(query);
    const tenTacGia = p.TACGIA?.toLowerCase().includes(query);
    const theLoai = p.THELOAI?.TenTheLoai?.toLowerCase().includes(query);
    const nxb = p.MANXB?.TENNXB?.toLowerCase().includes(query);
    return (
      (filter.nxb === "" || p.MANXB.TENNXB === filter.nxb) &&
      (filter.theloai === "" || p.THELOAI.TenTheLoai === filter.theloai) &&
      p.DONGIA >= filter.minPrice &&
      p.DONGIA <= filter.maxPrice &&
      (tenSach || tenTacGia || theLoai || nxb)
    );
  });
});

const nxbs = ref([]);
const theLoais = ref([]);
const nxbsUnique = ref([]);
const theLoaiUnique = ref([]);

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
</script>
