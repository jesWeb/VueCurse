<!-- //forma vieja -->
<!-- <script>

import TwoComponent from './TwoComponent.vue';
export default {

    components: {
        TwoComponent
    },
    setup() {
        const nombre = ref('')
    }
}
</script> -->

<script setup>
import { ref } from 'vue';
import TwoComponent from './TwoComponent.vue';
const nombre = ref('Vengo desde el uno ')
</script>

<template>
    <div class="bg-red-500 p-8">
        <p class="text-2xl">Hola desde el compoenente Uno</p>

        <TwoComponent :nombre="nombre" />

    </div>
</template>