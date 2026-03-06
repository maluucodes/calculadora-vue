<script setup>
import { ref, computed } from 'vue'

import NumberInput from './components/NumberInput.vue'
import OperationSelect from './components/OperationSelect.vue'
import ResultDisplay from './components/ResultDisplay.vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  const n1 = Number(numero1.value)
  const n2 = Number(numero2.value)

  switch (operacao.value) {
    case '+':
      return n1 + n2
    case '-':
      return n1 - n2
    case '*':
      return n1 * n2
    case '/':
      return n2 !== 0 ? n1 / n2 : 'Erro'
    default:
      return 0
  }
})
</script>

<template>
  <div class="container">
    <h1>Calculadora Aritmética com Vue</h1>

    <NumberInput v-model="numero1" />

    <OperationSelect v-model="operacao" />

    <NumberInput v-model="numero2" />

    <ResultDisplay :resultado="resultado" />
  </div>
</template>

<style>
.container {
      text-align: center;
      max-width: 960px;
      width: 100%;
      margin: 100px auto;
      font-family: Arial, sans-serif;
      background-color: antiquewhite;
      border-radius: 10px;
      padding: 48px 24px;
}

input, select {
  padding: 8px;
  margin: 10px;
  font-size: 16px;
  border-radius: 10px;
}
</style>
