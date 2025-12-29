<!-- archivos de logica  es opcional -->
<script setup>
//  const msg = 'hola mundo';
const msg = "<h1>hola desde en vue</h1>";
const clase = "bg-blue";
//forma no rercomendadad
// export  default{
//   setup(){
//     const msg = 'hola mundo'
//     retturn{
//       msg
//     }
//   }
// }
</script>

<!-- cuerpo donde va el contenido  y donde se muestran los compoinentes  -->
<!-- 
<template>
  <!-- <h1>{{msg}} en vue</h1> -->
<!-- conserva ek elemento htm,l -->
<!-- <div v-html="msg"> </div>
</template> -->

<!-- estyles  es opcional -->
<!-- <style scoped>
  h1{
    color:red;
  }
</style> -->

<template>
  <!-- atributos de ENLACE -->
  <p v-bind:class="clase">Hola mundo</p>

  <!-- O -->

  <p :class="clase">Hola mundo</p>
</template>

<!-- estyles  es opcional -->
<style scoped>
.bg-blue {
  background-color: red;
}
</style>

<!-- archivos de logica  es opcional -->
<!-- <script setup></script> -->

<!-- cuerpo donde va el contenido  y donde se muestran los compoinentes  -->

<!-- 
<template>
  <h1>Hola Mundo en vue</h1>
</template> -->

<!-- estyles  es opcional -->
<!-- <style scoped></style> -->
