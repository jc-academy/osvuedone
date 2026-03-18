<script setup>
import { ref } from 'vue'

const emit = defineEmits(['send-name'])
const inputName = ref('')

const sendName = () => {
  emit('send-name', inputName.value)
}
</script>

<template>
  <div class="input-group">
    <input 
      type="text" 
      v-model="inputName" 
      placeholder="Shëno emrin tuaj"
    />
    <button @click="sendName">Dërgo</button>
  </div>
</template>

