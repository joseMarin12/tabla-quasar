<template>
  <div class="q-pa-md">
    <q-btn
      label="Agregar Producto"
      color="primary"
      @click="openAddForm"
      class="q-mb-md"
    />
    <q-table title="Productos" :rows="rows" :columns="columns" row-key="_id">
      <template v-slot:body-cell-estado="props">
        <q-td :props="props">
          <span
            style="background-color: green; padding: 5px; color: white"
            v-if="props.row.estado == 1"
            >Activo</span
          >
          <span v-else style="background-color: red; padding: 5px; color: white"
            >Inactivo</span
          >
        </q-td>
      </template>
      <template v-slot:body-cell-opciones="props">
        <q-td :props="props" style="display: flex">
          <q-btn flat dense icon="📝" @click="openEditForm(props.row)" />
          <q-btn
            v-if="props.row.estado == 0"
            flat
            dense
            icon="✅"
            @click="activar(props.row._id)"
          />
          <q-btn
            v-else
            flat
            dense
            icon="❌"
            @click="desactivar(props.row._id)"
          />
        </q-td>
      </template>
    </q-table>
    <q-dialog v-model="showForm">
      <q-card style="width: 700px; max-width: 80vw">
        <q-card-section>
          <div class="text-h6">
            {{ isEditing ? 'Editar Producto' : 'Agregar Nuevo Producto' }}
          </div>
        </q-card-section>
        <q-card-section class="q-pt-none">
          <q-form @submit="saveProduct" ref="productForm">
            <div class="q-col-gutter-y-md">
              <q-input
                filled
                v-model="newProduct.nombre"
                label="Nombre del producto *"
                lazy-rules
                :rules="[
                  (val) => (val && val.length > 0) || 'El nombre es requerido',
                  (val) => (val && val.trim() !== '') || 'El nombre no puede ser solo espacios',
                ]"
              />
              <q-input
                filled
                v-model="newProduct.descripcion"
                label="Descripción *"
                lazy-rules
                :rules="[
                  (val) => (val && val.length > 0) || 'La descripción es requerida',
                  (val) => (val && val.trim() !== '') || 'La descripción no puede ser solo espacios',
                ]"
              />
              <q-input
                filled
                v-model="newProduct.categoria"
                label="Categoría *"
                lazy-rules
                :rules="[
                  (val) => (val && val.length > 0) || 'La categoría es requerida',
                  (val) => (val && val.trim() !== '') || 'La categoría no puede ser solo espacios',
                ]"
              />
              <q-input
                filled
                v-model.number="newProduct.precio"
                label="Precio (COP) *"
                type="number"
                lazy-rules
                :rules="[
                  (val) => (val !== null && val !== '') || 'El precio es requerido',
                  (val) => val > 0 || 'El precio debe ser mayor a 0',
                ]"
              />
              <q-input
                filled
                v-model.number="newProduct.stock"
                label="Cantidad (Stock) *"
                type="number"
                lazy-rules
                :rules="[
                  (val) => (val !== null && val !== '') || 'La cantidad es requerida',
                  (val) => val >= 0 || 'La cantidad no puede ser negativa',
                ]"
              />
              <q-select
                filled
                v-model="newProduct.estado"
                label="Estado *"
                :options="estadoOptions"
                emit-value
                map-options
                lazy-rules
                :rules="[(val) => val !== null || 'El estado es requerido']"
              />
            </div>

            <div class="row q-mt-md justify-end">
              <q-btn flat label="Cancelar" v-close-popup class="q-mr-sm" />
              <q-btn :label="isEditing ? 'Guardar Cambios' : 'Guardar'" type="submit" color="primary" />
            </div>
          </q-form>
        </q-card-section>
      </q-card>
    </q-dialog>
  </div>
</template>

<script setup>
import { onBeforeMount, ref } from "vue";
import { postData, getData, putData } from "../services/apiClient.js";

// Referencia al formulario para controlar la validación
const productForm = ref(null);

onBeforeMount(() => {
  listarproductos();
});

const columns = ref([
  { name: "nombre", label: "Nombre del producto", align: "left", field: "nombre" },
  { name: "descripcion", label: "Descripcion", align: "left", field: "descripcion" },
  { name: "categoria", label: "Categoria", align: "left", field: "categoria" }, // Campo corregido
  { name: "precio", label: "Precio (COP)", align: "left", field: "precio" },
  { name: "stock", label: "Cantidad", align: "left", field: "stock" },
  { name: "estado", label: "Estado", align: "left", field: "estado" },
  { name: "opciones", label: "Opciones", align: "left" },
]);

const rows = ref([]);
const showForm = ref(false);
const newProduct = ref({
  nombre: "",
  descripcion: "",
  categoria: "",
  precio: 0,
  stock: 0,
  estado: null,
});
const isEditing = ref(false);
const productToEdit = ref(null);

const estadoOptions = [
  { label: "Activo", value: 1 },
  { label: "Inactivo", value: 0 },
];

function resetForm() {
  newProduct.value = {
    nombre: "",
    descripcion: "",
    categoria: "",
    precio: 0,
    stock: 0,
    estado: null,
  };
  productToEdit.value = null;
  // Llamar al método de reseteo de la validación del formulario
  if (productForm.value) {
    productForm.value.resetValidation();
  }
}

function openAddForm() {
  isEditing.value = false;
  resetForm();
  showForm.value = true;
}

function openEditForm(product) {
  isEditing.value = true;
  productToEdit.value = { ...product };
  newProduct.value = { ...product };
  showForm.value = true;
  // Reiniciar la validación al abrir el formulario de edición
  if (productForm.value) {
    productForm.value.resetValidation();
  }
}

async function saveProduct() {
  // Asegurarse de que el formulario es válido antes de enviar
  const isValid = await productForm.value.validate();
  if (!isValid) return;

  if (isEditing.value) {
    updateProduct();
  } else {
    createProduct();
  }
}

async function createProduct() {
  try {
    const response = await postData("/productos/crear_producto", newProduct.value);
    console.log("Producto agregado:", response);

    if (response && response.crear) {
      rows.value.unshift(response.crear);
    } else {
      listarproductos();
    }
    showForm.value = false;
    resetForm();
  } catch (error) {
    console.log(error);
  }
}

async function updateProduct() {
  try {
    const response = await putData(`/productos/actualizarProducto/${productToEdit.value._id}`, newProduct.value);
    console.log("Producto actualizado:", response);
    
    const index = rows.value.findIndex(p => p._id === productToEdit.value._id);
    if (index !== -1 && response && response.actualizar) {
      rows.value.splice(index, 1, response.actualizar);
    } else {
      listarproductos();
    }

    showForm.value = false;
    resetForm();
  } catch (error) {
    console.log(error);
  }
}

async function listarproductos() {
  try {
    const r = await getData("/productos/listar_producto");
    console.log(r);
    rows.value = r.buscar;
  } catch (error) {
    console.log(error);
  }
}

async function activar(id) {
  try {
    const r = await putData(`/productos/activarProducto/${id}`);
    console.log(r);
    listarproductos();
  } catch (error) {
    console.log(error);
  }
}

async function desactivar(id) {
  try {
    const r = await putData(`/productos/desactivarProducto/${id}`);
    console.log(r);
    listarproductos();
  } catch (error) {
    console.log(error);
  }
}
</script>
