<script setup>
import { computed, ref } from 'vue';
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'
import FilterButton from './components/FilterButton.vue'
const tasks = ref([]);
const filter = ref('all');
const handleAddTask = (task) => {
  // Logic to handle adding a task will go here
  tasks.value.push({
    id: crypto.randomUUID(),
    title: task,
    completed: false
  });
};
const handleToggleDone = (id) => {
  const task = tasks.value.find(t => t.id === id);
  if (task) {
    task.completed = !task.completed;
  }
};

const handleToggleRemove = (id) => {
  tasks.value = tasks.value.filter(t => t.id !== id);
};

const totalCompleted = computed(() => tasks.value.filter(t => t.completed).length);

const filteredTask = computed(() => {
  switch (filter.value) {
    case 'active':
      return tasks.value.filter(t => !t.completed);
    case 'completed':
      return tasks.value.filter(t => t.completed);
    default:
      return tasks.value;
  }
});

const setFilter = (value) => {
  filter.value = value;
};
</script>
<template>
  <main>
    <h1>Task Manager</h1>
    <TaskForm @add-task="handleAddTask" />
    <h2 v-if="!tasks.length">Add a task to get started.</h2>
    <h3 v-else> {{ totalCompleted }} / {{ tasks.length }} tasks completed</h3>
    <div class="button-container">
      <FilterButton :current-filter="filter" filter="all" @set-filter="setFilter" />
      <FilterButton :current-filter="filter" filter="active" @set-filter="setFilter" />
      <FilterButton :current-filter="filter" filter="completed" @set-filter="setFilter" />
    </div>
    <TaskList :tasks="filteredTask" @toggle-done="handleToggleDone" @toggle-remove="handleToggleRemove" />
  </main>
</template>

<style>
main {
  max-width: 600px;
  margin: 0 auto;
  padding: 1rem;
}

.button-add {
  display: flex;
  justify-content: flex-end;
  margin-top: 1rem;
}

.button-container {
  display: flex;
  gap: 0.5rem;
  justify-content: end;
}
</style>
