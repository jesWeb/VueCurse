<script setup>
import { inject } from 'vue';

const nombre = inject('name')

</script>



<template>
    <div class="bg-yellow-500 p-8">
        <p class="text-2xl">compoenente 3</p>
        <p>{{ nombre }}</p>
    </div>
</template>


<style lang="scss" scoped></style>
