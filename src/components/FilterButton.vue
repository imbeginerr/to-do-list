<script setup>

const prop = defineProps({
  filter: {
    type: String,
    required: true
  },
  currentFilter: {
    type: String,
    required: true
  }
});

const emit = defineEmits(['setFilter']);
</script>
<template>
  <button :class="{
    contrast: prop.currentFilter === prop.filter
  }" class="secondary" @click="emit('setFilter', prop.filter)">{{ prop.filter }}</button>
</template>
<style scoped>
.secondary {
  text-transform: capitalize;
}
</style>