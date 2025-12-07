<template>
  <div
    class="fixed inset-0 bg-black bg-opacity-30 backdrop-blur-sm flex items-center justify-center z-50"
  >
    <div class="bg-gray-100 w-[45vw] h-[38vh] flex flex-col rounded-2xl p-10">
      <h1 class="font-bold text-2xl mb-5">Xác nhận từ chối Đơn mượn</h1>
      <form  class="space-y-2">
        <div class="">
          <label class="block text-sm font-medium mb-2 whitespace-nowrap"
            >Nhập lí do từ chối</label
          >
          <input
            v-model="muon.reason"
            type="text"
            required
            class="w-full bg-gray-200 px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-green-300"
          />
        </div>

        <div class="">
          <button
            @click="tuChoiDon"
            type="cancel"
            class="w-full py-2 rounded-lg bg-red-400 text-gray-100 font-semibold hover:bg-red-500 transition"
          >
            Xác nhận Từ chối
          </button>
          <button
            @click.self="$emit('close')"
            type="cancel"
            class="w-full py-2 rounded-lg bg-gray-400 text-gray-700 font-semibold hover:bg-gray-600 transition my-3"
          >
            Hủy
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive, defineProps} from "vue";
import axios from "axios";


const props = defineProps({
  donMuon: String
});
const muon = reactive({
  reason: ""
});

// Khi bookId thay đổi, load dữ liệu sách

//
const emit = defineEmits(['close']);

const tuChoiDon = async () => {
    const don ={
        message : muon.reason
    }
    try {
    await axios.patch(`http://localhost:3000/api/tuchoiduyet/${props.donMuon}`,don);
    alert("Cập nhật thành công");
    emit("close");
  } catch (err) {
    console.error(err);
    alert("Cập nhật thất bại");
  }
};


</script>
