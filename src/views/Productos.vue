<template>
  <div class="q-pa-md">
    <q-table title="Treats" :rows="rows" :columns="columns" row-key="name">
      <template v-slot:body-cell-estado="props">
        <q-td :props="props">
            <span style="background-color: green; padding: 5px; color: white;" v-if="props.row.estado==1">Activo</span>
            <span v-else style="background-color: red; padding: 5px; color: white;">Inactivo</span>
        </q-td>
      </template>
      <template v-slot:body-cell-opciones="props">
        <q-td :props="props" style="display: flex;">
            <div>
                <q-btn>📝</q-btn>
            </div>
            <div v-if="props.row.estado==0" @click="activar(props.row._id)">
                <q-btn>✅</q-btn>
            </div>
  <div v-else @click="desactivar(props.row._id)">
                <q-btn>❌</q-btn>
            </div>
        </q-td>
      </template>

    </q-table>
  </div>
</template>

<script setup>
import { onBeforeMount, ref } from "vue";
import { postData, getData, putData } from "../services/apiClient.js";

onBeforeMount(() => {
  listarproductos();
});

const columns = ref([
  {
    name: "nombre",
    label: "Nombre del producto",
    align: "left",
    field: "nombre",
  },
  {
    name: "descripcion",
    label: "Descripcion",
    align: "left",
    field: "descripcion",
  },
  {
    name: "categoria",
    label: "Categoria",
    align: "left",
    field: "categoría",
  },
  {
    name: "precio",
    label: "Precio (COP)",
    align: "left",
    field: "precio",
  },
  {
    name: "stock",
    label: "Cantidad",
    align: "left",
    field: "stock",
  },

  {
    name: "estado",
    label: "Estado",
    align: "left",
    field: "estado",
  },
  {
    name: "opciones",
    label: "Opciones",
    align: "left",
  },

]);

const rows = ref([]);

async function listarproductos() {
  try {
    let r = await getData("/productos/listar_producto");
    console.log(r);
    rows.value = r.buscar;
  } catch (error) {
    console.log(error);
  }
}

async function activar(id){
    console.log(id);
    try {
        let r = await putData(`/productos/activarProducto/${id}`)
        console.log(r);
        listarproductos()
    } catch (error) {
        console.log(error);
        
    }
}

async function desactivar(id){
    try {
        let r = await putData(`/productos/desactivarProducto/${id}`)
        console.log(r);
        listarproductos()
    } catch (error) {
        console.log(error);
        
    }
}
</script>
