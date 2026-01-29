<script setup>
import { ref, onMounted, watch } from "vue";
import { db } from "./data/guitarras.js";
import Guitarra from "./components/Guitarra.vue";
import Header from "./components/Header.vue";
import Footer from "./components/Footer.vue";

const guitarras = ref([]);
const carrito = ref([]);
watch(
  carrito,
  () => {
    guardarLocalStore();
  },
  {
    depp: true,
  },
);
onMounted(() => {
  guitarras.value = db;

  const carritoStorage = localStorage.getItem("carrito");
  if (carritoStorage) {
    carrito.value = JSON.parse(carritoStorage);
  }
});

const guardarLocalStore = () => {
  localStorage.setItem("carrito", JSON.stringify(carrito.value));
};

const agregarCarrtio = (guitarra) => {
  const index = carrito.value.findIndex(
    (producto) => producto.id === guitarra.id,
  );
  if (index !== -1) {
    if (carrito.value[index].cantidad < 6) {
      carrito.value[index].cantidad++;
    }
  } else {
    guitarra.cantidad = 1;
    carrito.value.push(guitarra);
  }
};

const disminuir = (producto) => {
  const index = carrito.value.findIndex(
    (carrito) => carrito.id === producto.id,
  );
  if (index !== -1) {
    if (carrito.value[index].cantidad > 1) {
      carrito.value[index].cantidad--;
    } else {
      carrito.value.splice(index, 1);
    }
  }
};
const aumentar = (producto) => {
  const index = carrito.value.findIndex(
    (carrito) => carrito.id === producto.id,
  );
  if (index !== -1) {
    if (carrito.value[index].cantidad < 6) {
      carrito.value[index].cantidad++;
    }
  }
};
const eliminar = (producto) => {
  carrito.value.filter((carrito) => carrito.id !== producto.id);
};
const vaciar = () => {
  carrito.value = [];
};
</script>

<template>
  <Header
    :carrito="carrito"
    @dismunir-carrito="disminuir"
    @aumentar-carrito="aumentar"
    @eliminar-carrito="eliminar"
    @vaciar-carrito="vaciar"
  />
  <main class="contaisner-xl mt-5">
    <h2 class="text-center">Nuestra Colección</h2>

    <div class="row mt-5">
      <Guitarra
        v-for="guitarra in guitarras"
        :key="guitarra.id"
        :guitarra="guitarra"
        @agregar-carrito="agregarCarrtio"
      />
    </div>
  </main>

  <Footer />
</template>
