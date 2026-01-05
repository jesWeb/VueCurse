import { default } from './App.vue';
<script setup>
//funciona para cualquier atributto id,eventos 
const props = defineProps({
    type: {
        type: String,
        default: 'info'
    }
})

const alertColor = {
    info: ' text-blue-800 bg-blue-50',
    danger: 'text-danger-800 bg-danger-50',
    success: 'text-green-800 bg-green-50'
}[props.type] || 'text-blue-800 bg-blue-50'
</script>


<template>
    <div :class="alertColor" class="p-4 mb-4 text-sm  rounded-base" role="alert">
        <span class="font-medium" v-if="$slots.title">
            <slot name="title">
               info Alert !!
            </slot>
        </span>
        <!-- indicamos que la info que se pasa se pondra aqui  -->
        <slot>
            <!-- infomracionde respaldo -->
            informacion de respaldo de un slot
        </slot>
    </div>
</template>
