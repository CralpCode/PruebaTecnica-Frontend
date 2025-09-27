<template>
  <v-app>
    <v-main>
      <v-container class="mt-5">
        <v-row justify="center">
          <v-col cols="12" md="6">
            <v-card class="pa-4" elevation="4">
              <v-select
                v-model="seleccionCategoria"
                :items="categorias"
                item-text="nombre"
                item-value="id"
                label="Categoría"
                outlined
                dense
              />

              <v-select
                v-model="seleccionAnio"
                :items="anios"
                label="Año"
                outlined
                dense
                class="mt-4"
              />

              <v-btn
                color="primary"
                class="mt-6"
                block
                @click="productosVentasFiltradas"
              >
                Filtrar
              </v-btn>

              <div v-if="cargar" class="mt-4 text-center">
                <v-progress-circular indeterminate color="primary" />
              </div>

              <div v-if="resultados.length > 0" class="mt-4">
                <v-list two-line>
                  <v-list-item v-for="(item, index) in resultados" :key="index">
                    <v-list-item-content>
                      <v-list-item-title>{{ item }}</v-list-item-title>
                    </v-list-item-content>
                  </v-list-item>
                </v-list>
              </div>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script>
import axios from 'axios'

export default {
  data() {
    return {
      seleccionCategoria: null,
      seleccionAnio: null,
      categorias: [],
      anios: [],
      resultados: [],
      cargar: false,
    }
  },
  methods: {
    async obtenerCategorias() {
      try {
        const respuesta = await axios.get('http://localhost:3000/categoria')
        this.categorias = respuesta.data
      } catch (error) {
        console.error('Error cargando categorías:', error)
      }
    },
    async obtenerAnios() {
      try {
        const respuesta = await axios.get('http://localhost:3000/venta/anio')
        this.anios = respuesta.data
        if (this.anios.includes(2019)) {
            this.seleccionAnio = 2019
        }
      } catch (error) {
        console.error('Error cargando años:', error)
      }
    },
    async productosVentasFiltradas() {
      if (!this.seleccionCategoria || !this.seleccionAnio) {
        alert('Selecciona una categoría y un año.')
        return
      }

      this.cargar = true
      this.resultados = []

      try {
        const respuesta = await axios.post('http://localhost:3000/producto/categoria-anio', {
          categoria: this.seleccionCategoria,
          anio: this.seleccionAnio
        })

        this.resultados = respuesta.data
      } catch (error) {
        console.error('Error al filtrar:', error)
      } finally {
        this.cargar = false
      }
    }
  },
  mounted() {
    this.obtenerCategorias()
    this.obtenerAnios()
  }
}
</script>
