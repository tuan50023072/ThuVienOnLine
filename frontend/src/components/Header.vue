<script setup>
import { RouterLink } from "vue-router";
import { useAuthStore } from "../stores/auth";
import { ref } from "vue";

const auth = useAuthStore();

const open = ref(false);

const onLogout = () => {
  auth.logout();
  open.value = false;
};
</script>
<template>
  <div class="">
    <div
      class="flex justify-between items-center h-16 sticky top-0 z-50 w-full bg-gray-800 backdrop-blur-md shadow-lg text-slate-200 border-b border-gray-700 animate-fade-in-down-header"
    >
      <div class="flex">
        <img
          src="../../public/images/logo.png"
          class="h-[6vh] ml-40 mt-3 mr-20"
          alt=""
        />
        <ul class="flex justify-between items-center h-16 gap-10">
          <li
            class="relative font-bold hover:scale-110 transition-transform duration-300"
          >
            <RouterLink
              class="px-3 py-2 rounded-md border-slate-50 border hover:border-green-600"
              to="/"
              >Trang Chủ
            </RouterLink>
          </li>
          <li
            class="relative mr-6 font-bold hover:scale-110 transition-transform duration-300"
          >
            <router-link
              class="px-3 py-2 rounded-md border-slate-50 border hover:border-green-600 h-[100%]"
              to="/book"
              >Sách
            </router-link>
          </li>
        </ul>
      </div>

      <div class="flex justify-between items-center h-16 gap-4 relative">
        <button
          v-if="!auth.isLoggedIn"
          class="mr-40 rounded-lg text-white px-4 py-2 hover:bg-blue-700 transition-colors duration-300"
        >
          <router-link to="/login"
            ><i class="fa-solid fa-user" style="color: #fcf7f8"></i
          ></router-link>
        </button>
        <button
          v-else
          @click="open = !open"
          class="flex items-center gap-2 text-white px-4 py-2 rounded mr-40 font-bold border-slate-50 border"
        >
          <!-- chữ -->
          <p>{{ auth.user?.name }}</p>

          <!-- icon -->
          <span
            :class="open ? 'rotate-180' : 'rotate-0'"
            class="transition-transform"
          >
            <i class="fa-solid fa-caret-down"></i>
          </span>
        </button>
        <div
          v-if="open"
          class="absolute flex flex-col p-5 top-[100%] right-[33%] gap-3 z-100 bg-gray-800 w-[15vw] rounded-md"
        >
          <router-link to="/profile" v-if="auth.role == 1"
            ><i class="fa-solid fa-user mr-3" style="color: #fcf7f8"></i>Thông tin người dùng</router-link
          >
          <router-link to="/history" v-if="auth.role == 1"
            ><i class="fa-solid fa-clock-rotate-left mr-3"></i>Lịch sử
            Mượn</router-link
          >
          <div @click="onLogout" class="text-red-600 cursor-pointer">
            <i class="fa-solid fa-right-from-bracket mr-3"></i>Đăng Xuất
          </div>
        </div>
      </div>
    </div>
  </div>
  <!-- <img src="../../public/images/images-home.jpg" class="h-[80vh] w-[100vw]" alt=""></img> -->
</template>

<style scoped></style>
