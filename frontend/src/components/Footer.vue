<script setup></script>
<template>
    <div class="relative h-[40vh] bg-[url('../../public/images/images-home.jpg')] bg-cover bg-center">
        <div class="absolute inset-0 bg-gray-900/90 z-0"></div>
        
        <div class="relative z-10 container mx-auto flex justify-around text-gray-400 pt-11">
            <div>
                <img src="../../public/images/logo.png" class="h-[10vh] pb-5" alt="">
                <h3>Lan tỏa tri thức, kết nối trái tim</h3>
            </div>
            <div>
                <h1 class="pb-5 text-gray-100">Điều hướng nhanh</h1>
                <div class="flex justify-center flex-col">
                    <a href="/" class="hover:text-gray-200 transition-colors duration-300">Trang Chủ</a>
                    <a href="/book" class="hover:text-gray-200 transition-colors duration-300">Sách</a>
                    <a href="/login" class="hover:text-gray-200 transition-colors duration-300">Đăng Nhập</a>
                </div>
            </div>
            <div>
                <h1 class="pb-5 text-gray-100">Theo dõi chúng tôi</h1>
                <div>
                    <i class="fa-brands fa-facebook pr-5 text-2xl"></i>
                    <i class="fa-brands fa-instagram text-2xl"></i>
                </div>
            </div>
        </div>
    </div>
</template>