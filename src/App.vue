<!-- archivos de logica  es opcional -->
<script setup>

import { computed, reactive, ref } from 'vue';
import Eventos from './Eventos.vue';
import AlertComponent from './AlertComponent.vue';
import OneComponent from './OneComponent.vue';


//  const msg = 'hola mundo';
const msg = "<h1>hola desde en vue</h1>";
const clase = "bg-blue";

// let count = 0;
// const count = ref(0)

const count = reactive({
  name: 'jesus',
  apellido: 'Lopez',
  edad: 26

})


const state = computed(
  () => {
    return count.edad >= 18 ? 'Eres Mayor de Edad' : 'eres menor de edad';
  }
);

function incremnt() {
  // // a un objeto
  count.edad++;
  console.log("valor de count", count);

}


function decrement() {
  //modificar ek vaklor atra vez de value
  count.value--;

  console.log("valor de count", count);

}

// pintar
const pinta = ref(false);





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

<!-- <template>
   atributos de ENLACE
  <p v-bind:class="clase">Hola mundo</p>

   O

  <p :class="clase">Hola mundo</p>
</template> -->

<!-- estyles  es opcional -->
<!-- <style scoped>
.bg-blue {
  background-color: red;
}
</style> -->

<!-- archivos de logica  es opcional -->
<!-- <script setup></script> -->

<!-- cuerpo donde va el contenido  y donde se muestran los compoinentes  -->

<!-- 
<template>
  <h1>Hola Mundo en vue</h1>
</template> -->

<!-- estyles  es opcional -->
<!-- <style scoped></style> -->

<!-- * vReaCTIVIDAD Y CALCULADASB  -->

<!-- <template>

  <button @click="decrement">
    -
  </button>

  <span>{{ count.edad }}</span>

  <p>
    {{ state }}
  </p>


  <button @click="incremnt">
    +
  </button>

</template> -->


<!-- *Vinculacion de estilos y  -->

<!-- <template>

  <button @click="pinta = !pinta">
    Pintar
  </button>

  <p :class="{
    'bg-red': pinta
  }">Hola jesus desde Vue</p>


</template>


<style scoped>
.bg-red {
  background: tomato;
}
</style> -->


<template>
  <!-- <Eventos /> -->

  <OneComponent />

  <!-- <AlertComponent type="info" >
    nota  el slot principal va hacer todo aquello que coloquemos entre la etiqueta de apertuara
    y no cobnnsidera los slots con nombres ya que son secundario 
    y l OTRA aintaCCIOS ES #nobreslot
   
    <template v-slot:title>
      Info alert *w*
    </template>
Hola desde una alerta
</AlertComponent> -->



</template>
