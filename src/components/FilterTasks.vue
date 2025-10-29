<template>
  <div>
    <h3>Фильтр задач</h3>
    <label>
      Поиск: 
      <input v-model="searchText" 
      type="text" 
      placeholder="Введите текст" />
    </label>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from "vue";

const searchText = ref("");
const emit = defineEmits(["updateSearch"]);

watch(searchText, (newSearchText) => {
  emit("updateSearch", newSearchText);
});
</script>