<template>
  <div v-if="auth.role == 2 || auth.role == 3" class="flex overflow-hidden">
    <div class="h-[100vh] w-[18vw] bg-gray-800 relative">
      <h1 class="text-gray-300 text-2xl py-5 font-bold flex justify-center">
        Admin Panel
      </h1>
      <hr />
      <div class="flex flex-col items-start ml-5">
        <button
          class="p-2 w-[13vw] flex justify-start items-center mt-2 rounded-lg text-gray-300 font-bold"
          @click="
            () => {
              bookM = false;
              nxbM = false;
              muonM = false;
              userM = false;
              theLoaiM = false;
              tongQuan = true;
            }
          "
          :class="[tongQuan ? 'bg-gray-100 text-gray-800 ' : 'hover:bg-gray-500 hover: text-gray-200']"
        >
          <i class="fa-solid mr-2 fa-book"></i>Tổng Quan
        </button>
        <!-- <button class="p-4 pl-2 text-gray-300 hover:bg-gray-600 "><i class="fa-solid mr-2 fa-list"></i> Tổng quan</button> -->
        <button
          class="p-2 w-[13vw] flex justify-start items-center mt-2 rounded-lg text-gray-300 font-bold"
          @click="
            () => {
              bookM = true;
              nxbM = false;
              muonM = false;
              userM = false;
              theLoaiM = false;
              tongQuan = false;
            }
          "
          :class="[bookM ? 'bg-gray-100 text-gray-800 ' : 'hover:bg-gray-500 hover: text-gray-200']"
        >
          <i class="fa-solid mr-2 fa-book"></i>Quản lí Sách
        </button>
        <button
          class="p-2 w-[13vw] flex justify-start items-center mt-2 rounded-lg  text-gray-300 font-bold"
          @click="
            () => {
              bookM = false;
              nxbM = true;
              muonM = false;
              userM = false;
              theLoaiM = false;
              tongQuan = false;
            }
          "
          :class="[nxbM ? 'bg-gray-100 text-gray-800 ' : 'hover:bg-gray-500 hover: text-gray-200']"
        >
          <i class="fa-solid fa-disease mr-1"></i>Quản lí Nhà Xuất Bản
        </button>

        <button
          class="p-2 w-[13vw] flex justify-start items-center mt-2 rounded-lg  text-gray-300 font-bold"
          @click="
            () => {
              bookM = false;
              nxbM = false;
              muonM = false;
              userM = false;
              theLoaiM = true;
              tongQuan = false;
            }
          "
          :class="[theLoaiM ? 'bg-gray-100 text-gray-800 ' : 'hover:bg-gray-500 hover: text-gray-200']"
        >
          <i class="fa-solid fa-disease mr-1"></i>Quản lí Thể Loại
        </button>

        <button
          class="p-2 w-[13vw] flex justify-start items-center mt-2 rounded-lg text-gray-300 font-bold"
          @click="
            () => {
              userM = false;
              bookM = false;
              nxbM = false;
              muonM = true;
              theLoaiM = false;
              tongQuan = false;
            }
          "
          :class="[muonM ? 'bg-gray-100 text-gray-800 ' : 'hover:bg-gray-500 hover: text-gray-200']"
        >
          <i class="fa-solid mr-1 fa-hand-holding"></i>Quản lí Mượn Sách
        </button>
        <button
          class="p-2 w-[13vw] flex justify-start items-center mt-2 rounded-lg text-gray-300 font-bold"
          @click="
            () => {
              userM = true;
              bookM = false;
              nxbM = false;
              muonM = false;
              theLoaiM = false;
              tongQuan = false;
            }
          "
          :class="[userM ? 'bg-gray-100 text-gray-800 ' : 'hover:bg-gray-500 hover: text-gray-200']"
        >
          <i class="fa-solid mr-2 fa-person-breastfeeding"></i>Quản lí Người
          Dùng
        </button>
      </div>
      <!-- <div class="absolute bottom-3 w-[100%] flex flex-col">
        <hr />
        <RouterLink to="/" class="text-gray-200 hover:text-white ml-5 mt-3">
          <i class="fa-solid fa-right-from-bracket mr-2"></i>Quay lại trang chủ
        </RouterLink>
      </div> -->
    </div>

    <div class="w-full h-[100vh]">
      <div class="h-[100%] overflow-auto w-full">
        <BookM v-if="bookM" />

        <NxbM v-if="nxbM" />

        <TheLoaiM v-if="theLoaiM" />

        <MuonM v-if="muonM" />

        <UserM v-if="userM" />

        <TongQuan v-if="tongQuan"/>
      </div>
    </div>
  </div>
</template>
<script setup>
import BookM from "../views/Books/BookM.vue";
import NxbM from "../views/NXB/NxbM.vue";
import UserM from "../views/NguoiDung/UserM.vue";
import MuonM from "../views/Muon/MuonM.vue";
import TheLoaiM from "../views/TheLoai/TheLoaiM.vue";
import TongQuan from "../views/TongQuan.vue";
import { ref } from "vue";
import { useAuthStore } from "../stores/auth.js";
const auth = useAuthStore();

const bookM = ref("");
const nxbM = ref("");
const muonM = ref("");
const userM = ref("");
const theLoaiM = ref("");
const tongQuan = ref(true);
</script>
