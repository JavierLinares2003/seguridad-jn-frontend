<template>
  <v-container fluid class="pa-6">
    <div class="d-flex align-center flex-wrap ga-3 mb-4">
      <v-btn icon="mdi-arrow-left" variant="text" :to="{ name: 'bodega' }" />
      <div>
        <h1 class="text-h5 font-weight-bold mb-0">Requerimientos del proyecto</h1>
        <p class="text-caption text-medium-emphasis mb-0">
          Marca el equipo, las cantidades y las tallas. Gerencia puede agregar o quitar casillas.
        </p>
      </div>
      <v-spacer />
      <v-btn v-if="canManage" color="primary" variant="tonal" @click="abrirCasilla">
        <v-icon start>mdi-plus</v-icon>
        Agregar casilla
      </v-btn>
    </div>

    <v-card elevation="2" rounded="xl">
      <v-card-text class="pa-6">
        <v-autocomplete
          v-model="proyectoId"
          class="mb-4"
          clearable
          density="comfortable"
          item-title="etiqueta"
          item-value="id"
          :items="proyectos"
          label="Proyecto *"
          :loading="loading"
          no-data-text="No hay proyectos activos"
          variant="outlined"
          @update:model-value="cargarItems"
        />

        <template v-if="proyectoId">
          <v-row>
            <v-col cols="12" md="6">
              <div v-for="item in izquierda" :key="item.clave" class="d-flex align-center ga-2 mb-2">
                <v-checkbox
                  v-model="item.requerido"
                  class="flex-grow-1"
                  density="compact"
                  hide-details
                  :label="item.nombre"
                  @update:model-value="(valor) => alMarcar(item, valor)"
                />
                <v-text-field
                  v-model.number="item.cantidad"
                  density="compact"
                  hide-details
                  label="Cant."
                  max="999"
                  min="0"
                  style="max-width: 90px"
                  type="number"
                  variant="outlined"
                  @update:model-value="(valor) => alCantidad(item, valor)"
                />
                <v-btn
                  v-if="canManage && item.activo !== false"
                  color="error"
                  icon="mdi-close"
                  size="x-small"
                  variant="text"
                  @click="pedirQuitar(item)"
                />
              </div>
            </v-col>
            <v-col cols="12" md="6">
              <div v-for="item in derecha" :key="item.clave" class="d-flex align-center ga-2 mb-2">
                <v-checkbox
                  v-model="item.requerido"
                  class="flex-grow-1"
                  density="compact"
                  hide-details
                  :label="item.nombre"
                  @update:model-value="(valor) => alMarcar(item, valor)"
                />
                <v-text-field
                  v-model.number="item.cantidad"
                  density="compact"
                  hide-details
                  label="Cant."
                  max="999"
                  min="0"
                  style="max-width: 90px"
                  type="number"
                  variant="outlined"
                  @update:model-value="(valor) => alCantidad(item, valor)"
                />
                <v-btn
                  v-if="canManage && item.activo !== false"
                  color="error"
                  icon="mdi-close"
                  size="x-small"
                  variant="text"
                  @click="pedirQuitar(item)"
                />
              </div>
            </v-col>
          </v-row>

          <div v-for="item in conTallas" :key="item.clave" class="mt-4">
            <div class="d-flex align-center">
              <v-checkbox
                v-model="item.requerido"
                density="compact"
                hide-details
                :label="item.nombre"
                @update:model-value="(valor) => alMarcar(item, valor)"
              />
              <v-btn
                v-if="canManage && item.activo !== false"
                color="error"
                icon="mdi-close"
                size="x-small"
                variant="text"
                @click="pedirQuitar(item)"
              />
            </div>
            <div class="d-flex flex-wrap ga-2 pl-2">
              <v-text-field
                v-for="(_, indice) in item.tallas"
                :key="`${item.clave}-${indice}`"
                v-model="item.tallas[indice]"
                density="compact"
                hide-details
                :label="`Par ${indice + 1}`"
                placeholder="Talla"
                style="max-width: 110px"
                variant="outlined"
                @update:model-value="() => alTalla(item)"
              />
            </div>
          </div>
        </template>
        <v-alert v-else density="compact" type="info" variant="tonal">
          Elige el proyecto para ver su equipo, las entregas y las devoluciones.
        </v-alert>
      </v-card-text>
      <v-card-actions v-if="proyectoId" class="pa-4 flex-wrap ga-2">
        <v-spacer />
        <v-btn color="primary" :disabled="!canManage" :loading="saving" variant="elevated" @click="guardar">
          Guardar requerimientos
        </v-btn>
        <v-btn color="success" :disabled="!canManage" variant="tonal" @click="abrirEntrega">
          Registrar entrega
        </v-btn>
        <v-btn color="secondary" :disabled="!canManage" variant="tonal" @click="abrirDevolucion">
          Devolución / entrada
        </v-btn>
      </v-card-actions>
    </v-card>

    <v-card v-if="proyectoId" class="mt-4" elevation="2" rounded="xl">
      <v-card-title class="text-subtitle-1">Entregas y devoluciones</v-card-title>
      <v-card-text>
        <v-table v-if="resumen.length" density="compact">
          <thead>
            <tr>
              <th>Casilla</th>
              <th>Pedido</th>
              <th>Entregado</th>
              <th>Devuelto</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="fila in resumen" :key="fila.nombre">
              <td>{{ fila.nombre }}</td>
              <td>{{ fila.pedido }}</td>
              <td>{{ fila.entregado }}</td>
              <td>{{ fila.devuelto }}</td>
            </tr>
          </tbody>
        </v-table>
        <p v-if="!movimientos.length" class="text-body-2 text-medium-emphasis mt-3 mb-0">
          Todavía no hay entregas ni devoluciones registradas en este proyecto.
        </p>
        <v-list v-else class="mt-2" density="compact">
          <v-list-item v-for="mov in movimientos" :key="mov.id">
            <v-list-item-title>
              {{ mov.tipo === 'entrega' ? 'Entrega' : 'Devolución' }} · {{ String(mov.fecha || '').slice(0, 10) }}
            </v-list-item-title>
            <v-list-item-subtitle>{{ mov.nombres }} — {{ textoMovimiento(mov) }}</v-list-item-subtitle>
          </v-list-item>
        </v-list>
      </v-card-text>
    </v-card>

    <v-dialog v-model="dialogMovimiento" max-width="760" persistent>
      <v-card rounded="xl">
        <v-card-title class="pa-4 text-h6">
          {{ movimiento.tipo === 'entrega' ? 'Registrar entrega' : 'Devolución / entrada' }}
        </v-card-title>
        <v-card-text>
          <p class="text-body-2 text-medium-emphasis mb-3">
            {{ movimiento.tipo === 'entrega'
              ? 'Anota qué se entregó y quién lo recibe.'
              : 'Marca qué sí regresó. Abajo escribe quién lo entrega.' }}
          </p>
          <v-text-field v-model="movimiento.fecha" class="mb-2" label="Fecha" type="date" variant="outlined" />
          <v-textarea
            v-model="movimiento.nombres"
            class="mb-4"
            :label="movimiento.tipo === 'entrega' ? 'Quién recibe *' : 'Nombres de agentes o extreros *'"
            rows="2"
            variant="outlined"
          />
          <div v-for="item in movimiento.items" :key="item.clave" class="mb-3">
            <div class="text-body-2 font-weight-medium mb-1">{{ item.nombre }}</div>
            <div v-if="item.tipo === 'tallas' && movimiento.tipo === 'entrega'" class="text-body-2">
              Tallas: {{ item.tallas.map(talla => talla.talla).join(', ') }}
            </div>
            <div v-else-if="item.tipo === 'tallas'" class="d-flex flex-wrap ga-3">
              <v-switch
                v-for="talla in item.tallas"
                :key="`${item.clave}-${talla.talla}`"
                v-model="talla.devuelto"
                color="primary"
                density="compact"
                hide-details
                :label="`${talla.talla}: ${talla.devuelto ? 'sí se devuelve' : 'no se devuelve'}`"
              />
            </div>
            <div v-else class="d-flex align-center ga-3">
              <v-text-field
                v-if="movimiento.tipo === 'entrega'"
                v-model.number="item.cantidad"
                density="compact"
                hide-details
                label="Cantidad"
                min="0"
                style="max-width: 120px"
                type="number"
                variant="outlined"
              />
              <v-switch
                v-else
                v-model="item.devuelto"
                color="primary"
                density="compact"
                hide-details
                :label="item.devuelto ? `Sí se devuelve · pedido ${item.pedido}` : `No se devuelve · pedido ${item.pedido}`"
              />
            </div>
          </div>
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialogMovimiento = false">Cancelar</v-btn>
          <v-btn color="primary" :loading="guardandoMovimiento" variant="elevated" @click="guardarMovimiento">
            {{ movimiento.tipo === 'entrega' ? 'Registrar entrega' : 'Registrar devolución' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogCasilla" max-width="480" persistent>
      <v-card rounded="xl">
        <v-card-title class="pa-4 text-h6">Nueva casilla</v-card-title>
        <v-card-text>
          <v-text-field v-model="casilla.nombre" class="mb-2" label="Nombre *" variant="outlined" />
          <v-select
            v-model="casilla.tipo"
            :items="[{ title: 'Cantidad', value: 'cantidad' }, { title: 'Tallas (pares)', value: 'tallas' }]"
            label="Tipo"
            variant="outlined"
          />
          <v-text-field
            v-if="casilla.tipo === 'tallas'"
            v-model.number="casilla.cupos_talla"
            label="Cuántos pares de talla"
            max="8"
            min="1"
            type="number"
            variant="outlined"
          />
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialogCasilla = false">Cancelar</v-btn>
          <v-btn color="primary" :loading="guardandoCasilla" variant="elevated" @click="guardarCasilla">
            Crear casilla
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogQuitar" max-width="420">
      <v-card rounded="xl">
        <v-card-title class="pa-4 text-h6">Quitar casilla</v-card-title>
        <v-card-text>
          {{ casillaQuitar?.nombre }} deja de aparecer en los proyectos. El historial de entregas y devoluciones se conserva.
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialogQuitar = false">Cancelar</v-btn>
          <v-btn color="error" :loading="quitando" variant="elevated" @click="quitarCasilla">Quitar</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-snackbar v-model="snackbar.show" :color="snackbar.color" timeout="4000">
      {{ snackbar.text }}
    </v-snackbar>
  </v-container>
</template>

<script setup>
  import { computed, onMounted, reactive, ref } from 'vue'
  import bodegaService from '@/services/bodegaService'
  import { useAuthStore } from '@/stores/auth'

  const authStore = useAuthStore()
  const canManage = computed(() => authStore.hasPermission('manage-bodega'))

  const loading = ref(false)
  const saving = ref(false)
  const proyectoId = ref(null)
  const proyectos = ref([])
  const items = ref([])
  const movimientos = ref([])
  const dialogMovimiento = ref(false)
  const guardandoMovimiento = ref(false)
  const movimiento = reactive({ tipo: 'entrega', fecha: hoy(), nombres: '', items: [] })
  const dialogCasilla = ref(false)
  const guardandoCasilla = ref(false)
  const casilla = reactive({ nombre: '', tipo: 'cantidad', cupos_talla: 4 })
  const dialogQuitar = ref(false)
  const quitando = ref(false)
  const casillaQuitar = ref(null)
  const snackbar = reactive({ show: false, text: '', color: 'success' })

  const izquierda = computed(() => items.value.filter(item => item.tipo !== 'tallas' && item.columna !== 'der'))
  const derecha = computed(() => items.value.filter(item => item.tipo !== 'tallas' && item.columna === 'der'))
  const conTallas = computed(() => items.value.filter(item => item.tipo === 'tallas'))
  const resumen = computed(() => items.value
    .filter(item => item.requerido || movimientosDe(item.clave).length)
    .map(item => ({
      nombre: item.nombre,
      pedido: textoPedido(item),
      entregado: textoAcumulado(item, 'entrega'),
      devuelto: textoAcumulado(item, 'devolucion'),
    })))

  function hoy () {
    const d = new Date()
    return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`
  }

  function preparar (item) {
    const cupos = Number(item.cupos_talla) || (item.tipo === 'tallas' ? 4 : 1)
    const tallas = Array.isArray(item.tallas) ? item.tallas.map(talla => String(talla || '')) : []
    while (tallas.length < cupos) tallas.push('')
    return { ...item, cupos_talla: cupos, tallas: tallas.slice(0, cupos) }
  }

  function aplicar (res) {
    if (res?.data?.items) items.value = res.data.items.map(preparar)
    const lista = res?.data?.movimientos || res?.data?.devoluciones
    if (lista) movimientos.value = lista
  }

  function avisar (color, text) {
    snackbar.color = color
    snackbar.text = text
    snackbar.show = true
  }

  function alMarcar (item, valor) {
    item.requerido = !!valor
    if (item.tipo === 'tallas') {
      if (!item.requerido) item.tallas = item.tallas.map(() => '')
      alTalla(item)
      return
    }
    if (item.requerido && Number(item.cantidad) < 1) item.cantidad = 1
    if (!item.requerido) item.cantidad = 0
  }

  function alCantidad (item, valor) {
    const cantidad = Number(valor) || 0
    item.cantidad = cantidad
    item.requerido = cantidad > 0
  }

  function alTalla (item) {
    const llenas = item.tallas.filter(talla => String(talla).trim())
    item.cantidad = llenas.length
    item.requerido = llenas.length > 0
  }

  function pedidos () {
    return items.value.filter(item => item.requerido || Number(item.cantidad) > 0)
  }

  function abrirEntrega () {
    const base = pedidos()
    if (!base.length) {
      avisar('warning', 'Primero marca y guarda lo que pide el proyecto.')
      return
    }
    movimiento.tipo = 'entrega'
    movimiento.fecha = hoy()
    movimiento.nombres = ''
    movimiento.items = base.map(lineaMovimiento)
    dialogMovimiento.value = true
  }

  function abrirDevolucion () {
    const base = pedidos()
    if (!base.length) {
      avisar('warning', 'No hay requerimientos marcados para devolver.')
      return
    }
    movimiento.tipo = 'devolucion'
    movimiento.fecha = hoy()
    movimiento.nombres = ''
    movimiento.items = base.map(lineaMovimiento)
    dialogMovimiento.value = true
  }

  function lineaMovimiento (item) {
    if (item.tipo === 'tallas') {
      return {
        clave: item.clave,
        nombre: item.nombre,
        tipo: 'tallas',
        tallas: item.tallas.filter(talla => String(talla).trim()).map(talla => ({ talla: String(talla).trim(), devuelto: true })),
      }
    }
    return {
      clave: item.clave,
      nombre: item.nombre,
      tipo: 'cantidad',
      pedido: item.cantidad,
      cantidad: item.cantidad,
      devuelto: true,
    }
  }

  function payloadItems () {
    return movimiento.items.map(item => {
      if (item.tipo === 'tallas') {
        const tallas = movimiento.tipo === 'entrega'
          ? item.tallas.filter(talla => talla.devuelto)
          : item.tallas
        return { clave: item.clave, tallas }
      }
      return {
        clave: item.clave,
        cantidad: movimiento.tipo === 'entrega' ? Number(item.cantidad) || 0 : Number(item.pedido) || 0,
        devuelto: !!item.devuelto,
      }
    })
  }

  async function guardarMovimiento () {
    if (!movimiento.nombres.trim()) {
      avisar('warning', 'Escribe el nombre de quien entrega o recibe.')
      return
    }
    guardandoMovimiento.value = true
    try {
      const payload = {
        proyecto_id: proyectoId.value,
        fecha: movimiento.fecha,
        nombres: movimiento.nombres.trim(),
        items: payloadItems(),
      }
      const res = movimiento.tipo === 'entrega'
        ? await bodegaService.registrarEntregaRequerimientos(payload)
        : await bodegaService.registrarDevolucionRequerimientos(payload)
      dialogMovimiento.value = false
      await cargarItems()
      avisar('success', res.message || 'Registro guardado.')
    } catch (error) {
      avisar('error', error.apiMessage || error.response?.data?.message || 'No se pudo registrar')
    } finally {
      guardandoMovimiento.value = false
    }
  }

  async function cargarItems () {
    if (!proyectoId.value) {
      items.value = []
      movimientos.value = []
      return
    }
    loading.value = true
    try {
      const res = await bodegaService.getRequerimientosProyecto(proyectoId.value)
      aplicar(res)
    } catch (error) {
      avisar('error', error.apiMessage || 'No se pudieron cargar los requerimientos')
    } finally {
      loading.value = false
    }
  }

  async function guardar () {
    if (!canManage.value || !proyectoId.value) return
    saving.value = true
    try {
      const res = await bodegaService.guardarRequerimientosProyecto({
        proyecto_id: proyectoId.value,
        items: items.value.map(item => ({
          clave: item.clave,
          cantidad: Number(item.cantidad) || 0,
          requerido: !!item.requerido,
          tallas: item.tipo === 'tallas' ? item.tallas : [],
        })),
      })
      aplicar(res)
      avisar('success', 'Requerimientos guardados en el proyecto.')
    } catch (error) {
      avisar('error', error.apiMessage || error.response?.data?.message || 'No se pudo guardar')
    } finally {
      saving.value = false
    }
  }

  function abrirCasilla () {
    casilla.nombre = ''
    casilla.tipo = 'cantidad'
    casilla.cupos_talla = 4
    dialogCasilla.value = true
  }

  async function guardarCasilla () {
    if (!casilla.nombre.trim()) {
      avisar('warning', 'Escribe el nombre de la casilla.')
      return
    }
    guardandoCasilla.value = true
    try {
      const res = await bodegaService.crearCasillaRequerimiento({
        nombre: casilla.nombre.trim(),
        tipo: casilla.tipo,
        cupos_talla: casilla.cupos_talla,
        proyecto_id: proyectoId.value,
      })
      dialogCasilla.value = false
      aplicar(res)
      avisar('success', 'Casilla agregada.')
    } catch (error) {
      avisar('error', error.apiMessage || error.response?.data?.message || 'No se pudo crear la casilla')
    } finally {
      guardandoCasilla.value = false
    }
  }

  function pedirQuitar (item) {
    casillaQuitar.value = item
    dialogQuitar.value = true
  }

  async function quitarCasilla () {
    if (!casillaQuitar.value) return
    quitando.value = true
    try {
      const res = await bodegaService.quitarCasillaRequerimiento(casillaQuitar.value.id, proyectoId.value)
      dialogQuitar.value = false
      aplicar(res)
      avisar('success', 'Casilla quitada.')
    } catch (error) {
      avisar('error', error.apiMessage || 'No se pudo quitar la casilla')
    } finally {
      quitando.value = false
    }
  }

  function movimientosDe (clave) {
    return movimientos.value.filter(mov => (mov.items || []).some(item => item.clave === clave))
  }

  function textoPedido (item) {
    if (item.tipo === 'tallas') {
      const tallas = item.tallas.filter(talla => String(talla).trim())
      return tallas.length ? tallas.join(', ') : '—'
    }
    return item.requerido ? String(item.cantidad || 0) : '—'
  }

  function textoAcumulado (item, tipo) {
    const lineas = movimientos.value
      .filter(mov => (mov.tipo || 'devolucion') === tipo)
      .flatMap(mov => mov.items || [])
      .filter(linea => linea.clave === item.clave)
    if (!lineas.length) return '—'
    if (item.tipo === 'tallas') {
      const tallas = lineas.flatMap(linea => (linea.tallas || [])
        .filter(talla => tipo === 'entrega' || talla.devuelto)
        .map(talla => talla.talla))
      return tallas.length ? tallas.join(', ') : '—'
    }
    const total = lineas.reduce((suma, linea) => suma + Number(linea.cantidad || (linea.devuelto ? 1 : 0)), 0)
    return total > 0 ? String(total) : '—'
  }

  function textoMovimiento (mov) {
    return (mov.items || []).map(item => {
      if (item.tallas?.length) {
        if ((mov.tipo || 'devolucion') === 'devolucion') {
          return `${item.nombre}: ${item.tallas.map(talla => `${talla.talla} ${talla.devuelto ? 'devuelta' : 'no'}`).join(', ')}`
        }
        return `${item.nombre}: ${item.tallas.map(talla => talla.talla).join(', ')}`
      }
      if ((mov.tipo || 'devolucion') === 'entrega') return `${item.nombre} × ${item.cantidad || 0}`
      return `${item.nombre}: ${item.devuelto ? 'sí' : 'no'}`
    }).join(' · ')
  }

  onMounted(async () => {
    loading.value = true
    try {
      const res = await bodegaService.getRequerimientosProyecto()
      proyectos.value = (res.data?.proyectos || []).map(p => ({
        ...p,
        etiqueta: [p.nombre_proyecto, p.correlativo, p.estado_proyecto].filter(Boolean).join(' · '),
      }))
    } catch (error) {
      avisar('error', error.apiMessage || 'No se pudieron cargar los proyectos')
    } finally {
      loading.value = false
    }
  })
</script>
