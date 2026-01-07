<script setup>
import ThreeCompoent from "./ThreeCompoent.vue";

const props = defineProps(['nombre'])

</script>


<template>
    <div class="bg-blue-500 p-8">
        <p class="text-2xl">Hola desde el compoenente 2</p>

        <three-compoent :nombre="nombre" />

    </div>
</template>
