<template>
  <div>
    <h1>Мой Список Дел</h1>
    <FilterTasks @updateSearch="setSearchText" />
    <p>Найдено задач: {{ tasksCount }}</p>
    <div class="tasks">
      <TaskItem 
        v-for="task in filteredTasks" 
        :key="task.id" 
        :task="task"
      >
        <span v-if="task.Important">Важная задача!</span>
        <span v-else-if="task.Impossible">Невозможно!</span>
      </TaskItem>
    </div>
    <p v-if="filteredTasks.length === 0">Задачи не найдены</p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";
import FilterTasks from "./components/FilterTasks.vue";
import TaskItem from "./components/TaskItem.vue";

const tasks = [
  { id: 1, title: "Уборка", text: "Убраться дома", Important: true },
  { id: 2, title: "Уроки", text: "Сделать уроки на затвра", Important: true },
  { id: 3, title: "Выспаться", text: "Спать по 8 часов в день", Impossible: true },
];

const searchFilter = ref("");

function setSearchText(searchText: string) {
  searchFilter.value = searchText;
}

const filteredTasks = computed(() => {
  if (!searchFilter.value) {
    return tasks;
  }
  
  const searchLower = searchFilter.value.toLowerCase();
  return tasks.filter(
    (task) => 
      task.title.toLowerCase().includes(searchLower) || 
      task.text.toLowerCase().includes(searchLower)
  );
});

const tasksCount = computed(() => {
  return `${filteredTasks.value.length} из ${tasks.length}`;
});
</script>

<style>
.tasks {
  display: flex;
  gap: 16px;
  flex-direction: column;
  max-width: 600px;
  color: #007bf7;
}

body {
  background-color: #120174;
  padding: 20px;

}

h1 {
  text-align: center;
  color: #1a7de0;
}

h3 {
  text-align: center;
  color: #1b78d4;
}
</style>