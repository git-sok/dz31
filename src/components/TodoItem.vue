<script setup>
import { defineProps, defineEmits } from 'vue';

const props = defineProps({
  text: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['remove'])
</script>

<template>
  <li class="todo-item">
    <span>{{ props.text }}</span>
    <button @click="emit('remove')">×</button>
  </li>
</template>


<style>

</style>