<script setup>
const props = defineProps({
  tasks: {
    id: String,
    title: String,
    completed: Boolean
  }
});

const emit = defineEmits(['toggle-done', 'toggle-remove']);

</script>
<template>
  <TransitionGroup name="list" tag="div" class="task-list">
    <article v-for="task in tasks" :key="task.id" class="task">
      <div>
        <input type="checkbox" @input="emit('toggle-done', task.id)" :checked="task.completed" />
        <span :class="{ done: task.completed }"> {{ task.title }}</span>
      </div>
      <button class="outline" @click="emit('toggle-remove', task.id)">Remove</button>
    </article>
  </TransitionGroup>
</template>



<style scoped>
.task-list {
  margin-top: 2rem;
}

.done {
  text-decoration: line-through;
}

.task {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(300px);
}
</style>
