<script setup>
  defineProps(['nome', 'tipo', 'basic'])

  const emit = defineEmits(['clique'])
</script>

<template>
  <button :class="[basic, tipo]" @click.prevent="emit('clique', nome)">
    <slot></slot>
  </button>
</template>

<style scoped>
.btn {
  background-color: grey;
  color: white;
  padding: 10px 20px;
  border: none;
  cursor: pointer;
  margin: 1px;
  border-radius: 5px;
}

.btn.salvar {
  background-color: green;
  color: white;
}

.btn.cancelar {
  background-color: red;
  color: white;
}
.btn.alerta {
  background-color: yellow;
  color: black;
}

.btn.novo {
  background-color: #3B82F6;
  color: white;
}
.btn.editar {
  background-color: #8B5CF6;
  color: black;
}
.btn.excluir {
  background-color: #1F2937;
  color: white;
}
</style>
