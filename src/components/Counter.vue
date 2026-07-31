<script setup>
import { defineProps, defineEmits } from 'vue';

const props = defineProps({
  count: {
    type: Number,
    required: true
  }
})

const emit = defineEmits(['increment', 'decrement'])
</script>

<template>
  <div class="counter">
    <button @click="emit('decrement')">–</button>
    <span>{{ props.count }}</span>
    <button @click="emit('increment')">+</button>
  </div>
</template>

<style>

</style>