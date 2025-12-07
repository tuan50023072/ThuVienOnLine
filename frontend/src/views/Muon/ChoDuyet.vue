<template>
  <div>
    <div>
      <input
        v-model="query"
        type="text"
        placeholder="Tìm kiếm đơn mượn..."
        class="ml-5 border pl-4 py-4 rounded-xl w-[95%]"
      />
      
    </div>

    <div class="overflow-y-auto h-[30%] w-[100%]">
      <table class="mx-5 my-5 w-[95%] ">
        <thead class="bg-gray-800 text-gray-100">
          <tr>
            <th class="px-4 py-2 text-left rounded-tl-2xl">Username</th>
            <th class="px-4 py-2 text-left">Tên Sách</th>
            <th class="px-4 py-2 text-left">Sách còn</th>
            <th class="px-4 py-2 text-left">Ngày Đăng ký</th>
            <th class="px-4 py-2 text-left">Ngày Trả</th>
            <th class="px-4 py-2 text-left rounded-tr-2xl">Hành động</th>
          </tr>
        </thead>
        <tbody class="bg-white">
          <tr
            v-for="item in filteredData"
            :key="item._id"
            class="hover:bg-gray-200"
          >
            <td class="border-b px-4 py-2">{{ item.MaDocGia?.Username }}</td>
            <td class="border-b px-4 py-2">{{ item.MaSach.TENSACH }}</td>
            <td class="border-b px-4 py-2">{{ item.MaSach.SOLUONG }}</td>
            <td class="border-b px-4 py-2 w-[20%]">
              {{ new Date(item.NgayMuon).toLocaleDateString("vi-VN") }}
            </td>
            <td class="border-b px-4 py-2 w-[20%] mx-auto">
              {{ new Date(item.NgayTra).toLocaleDateString("vi-VN") }}
            </td>
            <td
              class="border-b py-1 px-1 w-[13%] mx-auto bg-blue-100 font-bold text-sm"
            >
              <button @click="duyetDon(item._id)" class="p-3 bg-green-600 text-gray-200 rounded-md shadow-sm">Duyệt</button>
              <button @click="()=>{tuChoi = true; donMuon = item._id }" class="p-3 bg-red-600 ml-2  text-gray-200 rounded-md shadow-sm">Từ chối</button>
            </td>
           
            <!-- <td class="border-b px-4 py-2 w-[3%] mx-auto bg-red-600">
              <i
                v-if="item.TrangThai == 0"
                class="fa-solid fa-trash-can p-2 cursor-pointer"
              ></i>
            </td> -->
          </tr>
          <tr v-if="filteredData.length === 0">
            <td colspan="6" class="text-center p-4">Không có Đơn chờ duyệt!</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <TuChoi
  v-if="tuChoi"
  :donMuon ="donMuon"
  @close="()=>{tuChoi= false, fetchData()}"
  />

</template>

<script setup>
import { ref, computed } from "vue";
import { onMounted } from "vue";
import axios from "axios";
import TuChoi from "./TuChoi.vue";

const books = ref([]);
const loading = ref(true);
const error = ref(null);

const tuChoi = ref(false);
const donMuon = ref("");

const fetchData = async () => {
  try {
    const res = await axios.get("http://localhost:3000/api/choduyet");
    books.value = res.data;
  } catch (err) {
    error.value = "Không thể tải dữ liệu!";
  } finally {
    loading.value = false;
  }
}

onMounted(fetchData);

const query = ref("");

const filteredData = computed(() => {
  if (!query.value) return books.value;
  return books.value.filter(
    (item) =>
      item.MaSach.TENSACH.toLowerCase().includes(query.value.toLowerCase()) ||
      item.MaDocGia.Username.toLowerCase().includes(query.value.toLowerCase())
  );
});

// Hàm khi click vào icon chỉnh sửa
const duyetDon = async (id) => {
    try {
    const res = await axios.put(`http://localhost:3000/api/choduyet/${id}`);
    alert(res.data.message);
    fetchData();
  } catch (err) {
    console.error(err);
    alert(err.response.data.message);
  }
};

</script>
