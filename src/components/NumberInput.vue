<script setup>
defineProps({
    modelValue: Number
})

const emit = defineEmits(['update:modelValue'])

function updateValue(event) {
    emit('update:modelValue', Number(event.target.value))
}
</script>

<template>
    <input
        type="number"
        :value="modelValue"
        @input="updateValue"
    />
</template>