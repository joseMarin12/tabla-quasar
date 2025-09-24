<template>
  <div class="q-pa-md">
    <q-table
      title="Treats"
      :rows="rows"
      :columns="columns"
      row-key="name"
    />
  </div>
</template>

<script setup>
import { onBeforeMount, ref } from 'vue';
import { postData, getData } from "../services/apiClient.js";



const columns = ref([
  {
    name: 'nombre',
    label: 'Nombre del cliente',
    align: 'left',
    field: "nombre",
  },
  {
    name: 'documento',
    label: 'documento',
    align: 'left',
    field: "documento",
  },
    {
    name: 'dirección',
    label: 'dirección',
    align: 'left',
    field: "dirección",
  },
      {
    name: 'telefono',
    label: 'Numero Telefonico',
    align: 'left',
    field: "telefono",
  },
  
])

const rows = ref([])

async function listarclientes(){
    try {
        let r = await getData("clientes/listar_cliente")
        console.log(r);
        rows.value = r.buscar
    } catch (error) {
        console.log(error);
        
    }
}
onBeforeMount(()=>{
    listarclientes()
})

</script>
