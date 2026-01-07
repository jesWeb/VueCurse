
<script setup>
import { provide, ref } from 'vue';
import TwoComponent from './TwoComponent.vue';

const nombre = ref('Jesus viaja')
provide('name', nombre);


</script>

<template>
    <div class="bg-red-500 p-8">
        <p class="text-2xl">Hola desde el compoenente Uno</p>

        <TwoComponent  />

    </div>
</template>