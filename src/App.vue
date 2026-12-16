<script setup>
import { ref, computed, onMounted } from 'vue'

// URL del backend Spring Boot
const API_URL = "https://autoserviciosupercharco-backend-production.up.railway.app/productos";

// Lista de productos
const productos = ref([])

// Buscador y filtro
const busqueda = ref('')
const categoriaSeleccionada = ref('Todas')

// Mensajes
const mensaje = ref('')
const error = ref('')
const cargando = ref(false)

// Estado del formulario
const editando = ref(false)
const idEditando = ref(null)

// Formulario de producto
const formulario = ref({
  nombre: '',
  categoria: '',
  precio: '',
  stock: ''
})

// Categorías disponibles
const categorias = computed(() => {
  const lista = productos.value.map(producto => producto.categoria)
  return ['Todas', ...new Set(lista.filter(categoria => categoria))]
})

// Productos filtrados
const productosFiltrados = computed(() => {
  const texto = busqueda.value.toLowerCase().trim()

  return productos.value.filter(producto => {
    const coincideBusqueda =
      String(producto.nombre || '').toLowerCase().includes(texto) ||
      String(producto.categoria || '').toLowerCase().includes(texto)

    const coincideCategoria =
      categoriaSeleccionada.value === 'Todas' ||
      producto.categoria === categoriaSeleccionada.value

    return coincideBusqueda && coincideCategoria
  })
})

// Cargar productos desde Spring Boot
async function cargarProductos() {
  cargando.value = true
  error.value = ''

  try {
    const respuesta = await fetch(API_URL)

    if (!respuesta.ok) {
      throw new Error('No se pudieron cargar los productos')
    }

    productos.value = await respuesta.json()
  } catch (e) {
    error.value = 'No se pudo conectar con Spring Boot.'
    console.error(e)
  } finally {
    cargando.value = false
  }
}

// Limpiar formulario
function limpiarFormulario() {
  formulario.value = {
    nombre: '',
    categoria: '',
    precio: '',
    stock: ''
  }

  editando.value = false
  idEditando.value = null
}

// Mostrar mensaje
function mostrarMensaje(texto) {
  mensaje.value = texto

  setTimeout(() => {
    mensaje.value = ''
  }, 3000)
}

// Registrar o actualizar producto
async function guardarProducto() {
  error.value = ''

  if (
    !formulario.value.nombre.trim() ||
    !formulario.value.categoria.trim() ||
    formulario.value.precio === '' ||
    formulario.value.stock === ''
  ) {
    error.value = 'Completa todos los campos del formulario.'
    return
  }

  const precio = Number(formulario.value.precio)
  const stock = Number(formulario.value.stock)

  if (
    !Number.isFinite(precio) ||
    precio < 0 ||
    !Number.isInteger(stock) ||
    stock < 0
  ) {
    error.value = 'El precio y el stock deben tener valores válidos.'
    return
  }

  const producto = {
    nombre: formulario.value.nombre.trim(),
    categoria: formulario.value.categoria.trim(),
    precio: precio,
    stock: stock
  }

  try {
    let respuesta

    if (editando.value) {
      respuesta = await fetch(`${API_URL}/${idEditando.value}`, {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          idproducto: idEditando.value,
          ...producto
        })
      })
    } else {
      respuesta = await fetch(API_URL, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(producto)
      })
    }

    if (!respuesta.ok) {
      throw new Error('No se pudo guardar el producto')
    }

    mostrarMensaje(
      editando.value
        ? 'Producto actualizado correctamente.'
        : 'Producto registrado correctamente.'
    )

    limpiarFormulario()
    await cargarProductos()
  } catch (e) {
    error.value = 'No se pudo guardar el producto.'
    console.error(e)
  }
}

// Preparar producto para editar
function editarProducto(producto) {
  editando.value = true
  idEditando.value = producto.idproducto

  formulario.value = {
    nombre: producto.nombre || '',
    categoria: producto.categoria || '',
    precio: producto.precio ?? '',
    stock: producto.stock ?? ''
  }

  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  })
}

// Eliminar producto
async function eliminarProducto(id) {
  const confirmar = window.confirm(
    '¿Estás segura de que deseas eliminar este producto?'
  )

  if (!confirmar) return

  error.value = ''

  try {
    const respuesta = await fetch(`${API_URL}/${id}`, {
      method: 'DELETE'
    })

    if (!respuesta.ok) {
      throw new Error('No se pudo eliminar el producto')
    }

    mostrarMensaje('Producto eliminado correctamente.')

    if (idEditando.value === id) {
      limpiarFormulario()
    }

    await cargarProductos()
  } catch (e) {
    error.value = 'No se pudo eliminar el producto.'
    console.error(e)
  }
}

// Formatear precio en pesos colombianos
function formatearPrecio(precio) {
  return new Intl.NumberFormat('es-CO', {
    style: 'currency',
    currency: 'COP',
    maximumFractionDigits: 0
  }).format(precio || 0)
}

// Cargar productos al iniciar la página
onMounted(() => {
  cargarProductos()
})
</script>

<template>
  <div class="app">

    <!-- ENCABEZADO -->
    <header class="encabezado">
      <div class="logo">
        🛒
        <div>
          <h1>Autoservicio Súper Charco</h1>
          <p>Gestión de productos</p>
        </div>
      </div>

      <div class="estado">
        <span class="punto"></span>
        Sistema de productos
      </div>
    </header>

    <main class="contenedor">

      <!-- FORMULARIO -->
      <section class="panel formulario-panel">

        <div class="titulo-seccion">
          <div>
            <h2>
              {{ editando ? 'Editar producto' : 'Registrar producto' }}
            </h2>

            <p>
              {{
                editando
                  ? 'Modifica los datos del producto seleccionado.'
                  : 'Agrega un nuevo producto al autoservicio.'
              }}
            </p>
          </div>

          <span class="icono-formulario">📦</span>
        </div>

        <form @submit.prevent="guardarProducto">

          <div class="campos">

            <div class="campo">
              <label for="nombre">Nombre del producto</label>

              <input
                id="nombre"
                v-model="formulario.nombre"
                type="text"
                placeholder="Ej: Arroz"
                required
              />
            </div>

            <div class="campo">
              <label for="categoria">Categoría</label>

              <input
                id="categoria"
                v-model="formulario.categoria"
                type="text"
                placeholder="Ej: Granos"
                required
              />
            </div>

            <div class="campo">
              <label for="precio">Precio</label>

              <input
                id="precio"
                v-model="formulario.precio"
                type="number"
                min="0"
                step="0.01"
                placeholder="Ej: 25000"
                required
              />
            </div>

            <div class="campo">
              <label for="stock">Stock</label>

              <input
                id="stock"
                v-model="formulario.stock"
                type="number"
                min="0"
                step="1"
                placeholder="Ej: 40"
                required
              />
            </div>

          </div>

          <div class="acciones-formulario">

            <button
              type="submit"
              class="btn btn-principal"
            >
              {{ editando ? 'Actualizar producto' : 'Registrar producto' }}
            </button>

            <button
              v-if="editando"
              type="button"
              class="btn btn-secundario"
              @click="limpiarFormulario"
            >
              Cancelar
            </button>

          </div>

        </form>

      </section>

      <!-- MENSAJES -->
      <div v-if="mensaje" class="mensaje exito">
        ✅ {{ mensaje }}
      </div>

      <div v-if="error" class="mensaje error">
        ⚠️ {{ error }}
      </div>

      <!-- TABLA -->
      <section class="panel tabla-panel">

        <div class="titulo-tabla">

          <div>
            <h2>Lista de productos</h2>

            <p>
              Productos registrados en el sistema
            </p>
          </div>

          <div class="contador">
            {{ productosFiltrados.length }} productos
          </div>

        </div>

        <!-- BUSCADOR Y FILTRO -->
        <div class="filtros">

          <div class="buscador">
            <span>🔍</span>

            <input
              v-model="busqueda"
              type="text"
              placeholder="Buscar por nombre o categoría..."
            />
          </div>

          <select v-model="categoriaSeleccionada">
            <option
              v-for="categoria in categorias"
              :key="categoria"
              :value="categoria"
            >
              {{ categoria }}
            </option>
          </select>

          <button
            class="btn btn-recargar"
            type="button"
            @click="cargarProductos"
          >
            🔄 Recargar
          </button>

        </div>

        <!-- CARGANDO -->
        <div v-if="cargando" class="estado-tabla">
          Cargando productos...
        </div>

        <!-- TABLA DE DATOS -->
        <div v-else class="tabla-contenedor">

          <table>

            <thead>
              <tr>
                <th>ID</th>
                <th>Nombre</th>
                <th>Categoría</th>
                <th>Precio</th>
                <th>Stock</th>
                <th>Acciones</th>
              </tr>
            </thead>

            <tbody>

              <tr
                v-for="producto in productosFiltrados"
                :key="producto.idproducto"
              >

                <td>
                  <span class="id-producto">
                    {{ producto.idproducto }}
                  </span>
                </td>

                <td class="nombre-producto">
                  {{ producto.nombre }}
                </td>

                <td>
                  <span class="categoria">
                    {{ producto.categoria }}
                  </span>
                </td>

                <td class="precio">
                  {{ formatearPrecio(producto.precio) }}
                </td>

                <td>
                  <span
                    :class="[
                      'stock',
                      producto.stock === 0
                        ? 'sin-stock'
                        : producto.stock <= 5
                          ? 'stock-bajo'
                          : ''
                    ]"
                  >
                    {{ producto.stock }}
                  </span>
                </td>

                <td>
                  <div class="acciones-tabla">

                    <button
                      class="btn-editar"
                      type="button"
                      @click="editarProducto(producto)"
                    >
                      ✏️ Editar
                    </button>

                    <button
                      class="btn-eliminar"
                      type="button"
                      @click="eliminarProducto(producto.idproducto)"
                    >
                      🗑️ Eliminar
                    </button>

                  </div>
                </td>

              </tr>

              <tr v-if="productosFiltrados.length === 0">
                <td colspan="6" class="sin-resultados">
                  No se encontraron productos.
                </td>
              </tr>

            </tbody>

          </table>

        </div>

      </section>

    </main>

    <footer class="pie-pagina">
      <p>
        Autoservicio Súper Charco · Proyecto formativo SENA
      </p>
    </footer>

  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.app {
  min-height: 100vh;
  background: #f4f7f5;
  color: #26332b;
  font-family: Arial, Helvetica, sans-serif;
}

/* ENCABEZADO */

.encabezado {
  background: #176b45;
  color: white;
  padding: 22px 6%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
}

.logo {
  display: flex;
  align-items: center;
  gap: 14px;
}

.logo > :first-child {
  font-size: 42px;
}

.logo h1 {
  margin: 0;
  font-size: 25px;
}

.logo p {
  margin: 5px 0 0;
  opacity: 0.85;
}

.estado {
  background: rgba(255, 255, 255, 0.15);
  border-radius: 20px;
  padding: 10px 15px;
  font-size: 13px;
}

.punto {
  display: inline-block;
  width: 9px;
  height: 9px;
  background: #8df0ae;
  border-radius: 50%;
  margin-right: 7px;
}

/* CONTENEDOR */

.contenedor {
  width: 92%;
  max-width: 1400px;
  margin: 30px auto;
}

/* PANELES */

.panel {
  background: white;
  border-radius: 14px;
  padding: 26px;
  margin-bottom: 24px;
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.05);
}

.titulo-seccion,
.titulo-tabla {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  margin-bottom: 22px;
}

.titulo-seccion h2,
.titulo-tabla h2 {
  margin: 0;
  color: #176b45;
  font-size: 22px;
}

.titulo-seccion p,
.titulo-tabla p {
  margin: 7px 0 0;
  color: #748078;
  font-size: 14px;
}

.icono-formulario {
  font-size: 34px;
}

/* FORMULARIO */

.campos {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 18px;
}

.campo {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.campo label {
  font-weight: bold;
  font-size: 14px;
}

.campo input,
.buscador input,
.filtros select {
  width: 100%;
  padding: 12px;
  border: 1px solid #d9e2dc;
  border-radius: 8px;
  font-size: 14px;
  outline: none;
  background: white;
}

.campo input:focus,
.buscador input:focus,
.filtros select:focus {
  border-color: #176b45;
  box-shadow: 0 0 0 2px rgba(23, 107, 69, 0.1);
}

.acciones-formulario {
  display: flex;
  gap: 12px;
  margin-top: 22px;
}

/* BOTONES */

.btn {
  border: none;
  border-radius: 8px;
  padding: 12px 20px;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.2s;
}

.btn:hover {
  opacity: 0.85;
}

.btn-principal {
  background: #176b45;
  color: white;
}

.btn-secundario {
  background: #e8eeeb;
  color: #33463b;
}

.btn-recargar {
  background: #e8eeeb;
  color: #176b45;
  white-space: nowrap;
}

/* MENSAJES */

.mensaje {
  padding: 14px 18px;
  border-radius: 8px;
  margin-bottom: 20px;
  font-size: 14px;
  font-weight: bold;
}

.exito {
  background: #e4f7e9;
  color: #176b45;
  border: 1px solid #b7e7c5;
}

.error {
  background: #fff0f0;
  color: #b42318;
  border: 1px solid #f5c2c0;
}

/* TABLA */

.contador {
  background: #e4f2e9;
  color: #176b45;
  border-radius: 20px;
  padding: 8px 14px;
  font-size: 13px;
  font-weight: bold;
  white-space: nowrap;
}

.filtros {
  display: flex;
  gap: 12px;
  align-items: center;
  margin-bottom: 20px;
}

.buscador {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1;
  border: 1px solid #d9e2dc;
  border-radius: 8px;
  padding-left: 12px;
  background: white;
}

.buscador input {
  border: none;
  box-shadow: none;
}

.filtros select {
  max-width: 180px;
}

.tabla-contenedor {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  min-width: 760px;
}

thead {
  background: #176b45;
  color: white;
}

th {
  text-align: left;
  padding: 15px 12px;
  font-size: 13px;
  white-space: nowrap;
}

td {
  padding: 15px 12px;
  border-bottom: 1px solid #edf1ee;
  font-size: 14px;
}

tbody tr:hover {
  background: #f7fbf8;
}

.id-producto {
  background: #e8f3ec;
  color: #176b45;
  border-radius: 6px;
  padding: 5px 9px;
  font-weight: bold;
}

.nombre-producto {
  font-weight: bold;
  color: #34463b;
}

.categoria {
  color: #5e7165;
}

.precio {
  font-weight: bold;
  color: #176b45;
}

.stock {
  background: #e8f3ec;
  color: #176b45;
  border-radius: 15px;
  padding: 5px 10px;
  font-weight: bold;
}

.stock-bajo {
  background: #fff1d6;
  color: #996500;
}

.sin-stock {
  background: #ffe4e4;
  color: #b42318;
}

.acciones-tabla {
  display: flex;
  gap: 7px;
  flex-wrap: wrap;
}

.btn-editar,
.btn-eliminar {
  border: none;
  border-radius: 6px;
  padding: 8px 10px;
  cursor: pointer;
  font-size: 12px;
  font-weight: bold;
}

.btn-editar {
  background: #e8f3ec;
  color: #176b45;
}

.btn-eliminar {
  background: #fff0f0;
  color: #b42318;
}

.btn-editar:hover,
.btn-eliminar:hover {
  opacity: 0.75;
}

.estado-tabla,
.sin-resultados {
  text-align: center;
  padding: 35px;
  color: #748078;
}

.sin-resultados {
  font-style: italic;
}

/* PIE DE PAGINA */

.pie-pagina {
  text-align: center;
  padding: 25px;
  color: #748078;
  font-size: 13px;
}

/* DISEÑO RESPONSIVO */

@media (max-width: 1000px) {
  .campos {
    grid-template-columns: repeat(2, 1fr);
  }

  .filtros {
    flex-wrap: wrap;
  }

  .buscador {
    min-width: 200px;
  }
}

@media (max-width: 600px) {
  .encabezado {
    padding: 20px;
  }

  .logo h1 {
    font-size: 20px;
  }

  .contenedor {
    width: 94%;
    margin: 20px auto;
  }

  .panel {
    padding: 18px;
  }

  .campos {
    grid-template-columns: 1fr;
  }

  .titulo-seccion,
  .titulo-tabla {
    align-items: flex-start;
    flex-direction: column;
  }

  .filtros {
    flex-direction: column;
    align-items: stretch;
  }

  .buscador {
    width: 100%;
  }

  .filtros select {
    max-width: none;
  }

  .btn-recargar {
    width: 100%;
  }

  .acciones-formulario {
    flex-direction: column;
  }

  .acciones-formulario .btn {
    width: 100%;
  }
}
</style>