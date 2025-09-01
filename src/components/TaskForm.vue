<script setup>
import { ref } from 'vue';
const newTask = ref('');
const error = ref('');

const emit = defineEmits(['add-task']);

const handleAddTask = () => {
  if (newTask.value.trim() === '') return (error.value = 'Task cannot be empty');
  emit('add-task', newTask.value);
  newTask.value = '';
  error.value = '';
};
</script>

<template>
  <form @submit.prevent="handleAddTask">
    <label>
      <input type="text" name="text" placeholder="Add task" aria-label="Text" v-model="newTask"
        :aria-invalid="!!error || undefined" @input="error = ''" />
      <small class="invalid-helper" v-if="error">{{ error }}</small>
    </label>
    <div class="button-add">
      <button class="outline">Add</button>
    </div>
  </form>
</template>
