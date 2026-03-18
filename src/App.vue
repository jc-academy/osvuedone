<script setup>
import { ref } from 'vue'
import NameInput from './components/NameInput.vue'
import Greeting from './components/Greeting.vue'

const name = ref('')

const updateName = (newName) => {
  name.value = newName
}
</script>

<template>
  <div class="container">
    <h1>Ora Sfiduese</h1>

    <NameInput @send-name="updateName" />
    <Greeting :name="name" />
  </div>
</template>

