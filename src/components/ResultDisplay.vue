<script setup>
defineProps({
    resultado: [Number, String]
})
</script>

<template>
    <h2>O Resultado foi: {{ resultado }}</h2>
</template>