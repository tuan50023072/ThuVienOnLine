<template>
    <div class="w-full min-h-screen bg-gray-500 pr-5">
        <h1 class="text-2xl font-extrabold text-center text-gray-100 py-10">Tổng quan Thư viện</h1>

        <div class="ml-5 flex flex-col gap-4">
            <div class="flex gap-4 p-6 bg-gray-100 rounded-md">
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Đầu sách hiện có : <span class="text-red-500 text-2xl">{{ books.length }}</span></div>
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Sách hiện có : <span class="text-red-500 text-2xl">{{tongSach}}</span>  </div>
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Sách đã hết : <span class="text-red-500 text-2xl">{{ sachDaHet }}</span> </div>
            </div>

             <div class="flex gap-4 p-6 bg-gray-100 rounded-md">
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center text-gray-100">Nhà xuất bản : <span class="text-red-500 text-2xl">{{ nxbs.length }}</span></div>
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Nhà xuất bản còn hoạt động : <span class="text-red-500 text-2xl">{{ nxbCon}}</span></div>
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Nhà xuất bản dừng hoạt động : <span class="text-red-500 text-2xl">{{ nxbs.length - nxbCon }}</span></div>
            </div>

             <div class="flex gap-4 p-6 bg-gray-100 rounded-md">
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Thể loại hiện có : <span class="text-red-500 text-2xl">{{ theLoais.length }}</span></div>
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Thể loại còn lấy sách : <span class="text-red-500 text-2xl">{{ loaiCon }}</span></div>
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Thể loại dừng lấy sách : <span class="text-red-500 text-2xl">{{ theLoais.length-loaiCon }}</span></div>
            </div>

             <div class="flex gap-4 p-6 bg-gray-100 rounded-md">
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 text-gray-100 rounded-md w-1/3 text-center">Đơn đang chờ Duyệt : <span class="text-red-500 text-2xl">{{ choDuyet }}</span></div>
                <div class="px-4 py-3 text-xl font-semibold  bg-gray-700 text-gray-100 rounded-md w-1/3 text-center">Đơn đang Mượn  : <span class="text-red-500 text-2xl">{{ dangMuon }}</span></div>
                <div class="px-4 py-3 text-xl font-semibold  bg-gray-700 text-gray-100 rounded-md w-1/3 text-center">Đơn đã Hoàn Thành : <span class="text-red-500 text-2xl">{{ hoanThanh }}</span></div>
            </div>

             <div class="flex gap-4 p-6 bg-gray-100 rounded-md">
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Người dùng : <span class="text-red-500 text-2xl">{{ users.length }}</span></div>
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Người dùng đã khóa : <span class="text-red-500 text-2xl">{{ khoaUser }}</span></div>
                <div class="px-4 py-3 text-xl font-semibold bg-gray-700 rounded-md w-1/3 text-center  text-gray-100">Nhân viên : <span class="text-red-500 text-2xl">{{ staffs.length -1 }}</span></div>
            </div>
        </div>
        
    </div>
</template>
<script setup>
import axios from 'axios';
import { onMounted, ref, computed } from 'vue';

const books = ref([]);
const nxbs = ref([]);
const theLoais = ref([]);
const muons = ref([]);
const users = ref([]);
const staffs = ref([]);


const fetchData = async () => {
  try {
    const book = await axios.get("http://localhost:3000/api/sach");
    books.value = book.data;


    const nxb = await axios.get("http://localhost:3000/api/nxbadmin");
    nxbs.value = nxb.data;
    const theLoai = await axios.get("http://localhost:3000/api/theloaiadmin");
    theLoais.value = theLoai.data;
    const user = await axios.get("http://localhost:3000/api/user");
    users.value = user.data;
    const staff = await axios.get("http://localhost:3000/api/staff");
    staffs.value = staff.data;
    const muon = await axios.get("http://localhost:3000/api/muon");
    muons.value = muon.data;
  } catch (err) {
    error.value = "Không thể tải dữ liệu!";
  }
}
onMounted(
  fetchData
);

const tongSach = computed(() => {
  if (!books.value || books.value.length === 0) {
    return 0;
  }

  return books.value.reduce((sum, item) => sum + item.SOLUONG, 0);
});

const sachDaHet = computed(() => {
  if (!books.value || books.value.length === 0) {
    return 0;
  }
  const x1 = books.value.filter(item => item.SOLUONG == 0) // Bước 1: Lọc lấy item được chọn
  return x1.length;
});

const nxbCon = computed(() => {
  if (!nxbs.value || nxbs.value.length === 0) {
    return 0;
  }
  const x1 = nxbs.value.filter(item => item.XOA == 0) // Bước 1: Lọc lấy item được chọn
  return x1.length;
});
const loaiCon = computed(() => {
  if (!theLoais.value || theLoais.value.length === 0) {
    return 0;
  }
  const x1 = theLoais.value.filter(item => item.XOA == 0) // Bước 1: Lọc lấy item được chọn
  return x1.length;
});
const khoaUser = computed(() => {
  if (!users.value || users.value.length === 0) {
    return 0;
  }
  const x1 = users.value.filter(item => item.XOA == 1) // Bước 1: Lọc lấy item được chọn
  return x1.length;
});

const choDuyet = computed(() => {
  if (!muons.value || muons.value.length === 0) {
    return 0;
  }
  const x1 = muons.value.filter(item => item.TrangThai == 0) // Bước 1: Lọc lấy item được chọn
  return x1.length;
});

const dangMuon = computed(() => {
  if (!muons.value || muons.value.length === 0) {
    return 0;
  }
  const x1 = muons.value.filter(item => (item.TrangThai == 1 || item.TrangThai == 2)) // Bước 1: Lọc lấy item được chọn
  return x1.length;
});

const hoanThanh = computed(() => {
  if (!muons.value || muons.value.length === 0) {
    return 0;
  }
  const x1 = muons.value.filter(item => (item.TrangThai == 4)) // Bước 1: Lọc lấy item được chọn
  return x1.length;
});

</script>