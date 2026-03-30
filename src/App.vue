<script setup>
import ButtonChild from './components/ButtonChild.vue'
</script>

<template>
  <div class="container">
    <div>
      <ButtonChild :basic="'btn'" :tipo="'salvar'">Salvar</ButtonChild>
      <ButtonChild :basic="'btn'" :tipo="'cancelar'">cancelar</ButtonChild>
    </div>
    <div>
      <ButtonChild :basic="'btn'" :tipo="'alerta'">Alerta</ButtonChild>
    </div>
  </div>
</template>

<style scoped>
</style>
