<template>
  <div class="task-item">
    <header>
      <div><b>{{ props.task.title }}</b></div>
    </header>
    <main>
      <div>Описание: {{ props.task.text }}</div>
      <slot></slot>
    </main>
    <footer>
      <button type="button" @click="complete">Выполнено</button>
    </footer>
  </div>
</template>

<script setup lang="ts">
interface Task {
  id: number;
  title: string;
  text: string;
  Important?: boolean;
  Impossible?: boolean;
}

const props = defineProps<{
  task: Task;
}>();

function complete() {
  alert(`Задача "${props.task.title}" выполнена!`);
}
</script>

<style>
.task-item {
  display: flex;
  gap: 4px;
  flex-direction: column;
  border: 5px solid #1100ff;
  padding: 12px;
  border-radius: 8px;
  background-color: #f9f9f9;
}
</style>