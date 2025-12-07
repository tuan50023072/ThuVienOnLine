<template>
  <div>
    <div>
      <input
        v-model="query"
        type="text"
        placeholder="Tìm kiếm đơn mượn..."
        class="ml-5 border pl-4 py-4 rounded-xl w-[95%]"
      />
      <!-- <button
        @click="addBook = true"
        class="bg-blue-600 hover:bg-blue-800 px-2 py-4 w-[23%] ml-5 rounded-xl font-bold text-gray-100"
      >
        Thêm Nhân Viên +
      </button> -->
    </div>

    <div class="overflow-y-auto h-[30%] w-[100%]">
      <table class="mx-5 my-5 w-[95%]">
        <thead class="bg-gray-800 text-gray-100">
          <tr>
            <th class="px-4 py-2 text-left rounded-tl-2xl">Username</th>
            <th class="px-4 py-2 text-left">Tên Sách</th>
            <th class="px-4 py-2 text-left">Ngày Đăng ký</th>
            <th class="px-4 py-2 text-left">Ngày Trả</th>
            <th class="px-4 py-2 text-left rounded-tr-2xl">Trạng Thái</th>
          </tr>
        </thead>
        <tbody class="bg-white">
          <tr
            v-for="item in filteredData"
            :key="item._id"
            class="hover:bg-gray-200"
          >
            <td class="border-b px-4 py-2">{{ item.MaDocGia?.Username || '-'}}</td>
            <td class="border-b px-4 py-2">{{ item.MaSach.TENSACH }}</td>
            <td class="border-b px-4 py-2 w-[20%]">
              {{ new Date(item.NgayMuon).toLocaleDateString("vi-VN") }}
            </td>
            <td class="border-b px-4 py-2 w-[20%] mx-auto">
              {{ new Date(item.NgayTra).toLocaleDateString("vi-VN") }}
            </td>
            <td
              v-if="item.TrangThai == 0"
              class="border-b px-4 py-2 w-[10%] mx-auto bg-yellow-500 font-bold text-sm"
            >
              Chờ duyệt
            </td>
            <td
              v-else-if="item.TrangThai == 1"
              class="border-b px-4 py-2 w-[10%] mx-auto bg-green-300 font-bold text-sm"
            >
              Chưa lấy sách
            </td>
              <td
              v-else-if="item.TrangThai == 2"
              class="border-b px-4 py-2 w-[10%] mx-auto bg-green-500 font-bold text-sm"
            >
              Đang Mượn
            </td>
            <td
              v-else-if="item.TrangThai == 3"
              class="border-b px-4 py-2 w-[10%] mx-auto bg-red-600 font-bold text-sm"
            >
              Từ chối
            </td>
            <td
              v-else-if="item.TrangThai == 4"
              class="border-b px-4 py-2 w-[10%] mx-auto bg-blue-600 font-bold text-sm"
            >
              Hoàn Thành
            </td>
            <!-- <td class="border-b px-4 py-2 w-[3%] mx-auto bg-red-600">
              <i
                v-if="item.TrangThai == 0"
                class="fa-solid fa-trash-can p-2 cursor-pointer"
              ></i>
            </td> -->
          </tr>
          <tr v-if="filteredData.length === 0">
            <td colspan="5" class="text-center p-4">Không có Đơn mượn!</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import { onMounted } from "vue";
import axios from "axios";

const books = ref([]);
const loading = ref(true);
const error = ref(null);
const addBook = ref(null);

onMounted(async () => {
  try {
    const res = await axios.get("http://localhost:3000/api/muon");
    books.value = res.data;
  } catch (err) {
    error.value = "Không thể tải dữ liệu!";
  } finally {
    loading.value = false;
  }
});

const query = ref("");

const filteredData = computed(() => {
  if (!query.value) return books.value;
  return books.value.filter(
    (item) =>
      item.MaSach.TENSACH.toLowerCase().includes(query.value.toLowerCase()) ||
      item.MaDocGia.Username.toLowerCase().includes(query.value.toLowerCase())
  );
});

const showEditModal = ref(false);
const selectedBookId = ref(null);

// Hàm khi click vào icon chỉnh sửa
const editBook = (id) => {
  selectedBookId.value = id; // lưu _id sách
  showEditModal.value = true; // mở modal/component con
};
</script>
