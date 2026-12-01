<template>
  <v-container fluid class="pa-6">
    <div class="d-flex align-center flex-wrap ga-3 mb-4">
      <v-btn icon="mdi-arrow-left" variant="text" :to="{ name: 'bodega' }" />
      <div>
        <h1 class="text-h5 font-weight-bold mb-0">Entregas a personal</h1>
        <p class="text-caption text-medium-emphasis mb-0">
          Cada entrega genera una boleta. Ese número es la guía de lo que tiene el personal y de lo que debe devolver al salir.
        </p>
      </div>
      <v-spacer />
      <v-btn
        v-if="canManage"
        color="primary"
        variant="elevated"
        @click="abrirDialog('kit')"
      >
        <v-icon start>mdi-tshirt-crew</v-icon>
        Armar kit
      </v-btn>
      <v-btn
        v-if="canManage"
        color="warning"
        variant="tonal"
        @click="abrirDialog('reposicion')"
      >
        <v-icon start>mdi-restore</v-icon>
        Reposición
      </v-btn>
      <v-btn
        v-if="canManage"
        color="secondary"
        variant="tonal"
        @click="abrirDialog('simple')"
      >
        <v-icon start>mdi-package-variant-closed</v-icon>
        Entrega simple
      </v-btn>
      <v-btn
        v-if="canManage"
        color="primary"
        variant="tonal"
        @click="abrirDevolucionUniforme"
      >
        <v-icon start>mdi-package-down</v-icon>
        Devolución
      </v-btn>
    </div>

    <v-tabs v-model="pestana" class="mb-4" color="primary">
      <v-tab value="entregas">Entregas</v-tab>
      <v-tab value="devoluciones">Devoluciones</v-tab>
    </v-tabs>

    <v-text-field
      v-model="buscarEntrega"
      class="mb-4"
      clearable
      density="comfortable"
      hide-details
      :label="pestana === 'entregas' ? 'Buscar persona o número de boleta' : 'Buscar persona'"
      :placeholder="pestana === 'entregas' ? 'Nombre o 000030' : 'Nombre de quien devolvió'"
      prepend-inner-icon="mdi-magnify"
      variant="outlined"
      @click:clear="buscarEntrega = ''; buscarLista()"
      @keyup.enter="buscarLista"
    />

    <v-card v-show="pestana === 'entregas'" elevation="2" rounded="xl">
      <v-data-table-server
        v-model:items-per-page="porPagina"
        v-model:page="pagina"
        :headers="headers"
        :items="items"
        :items-length="totalEntregas"
        :loading="loading"
        @update:options="onOpcionesEntregas"
      >
        <template #item.fecha_entrega="{ item }">
          {{ formatDate(item.fecha_entrega) }}
        </template>
        <template #item.tipo="{ item }">
          <v-chip :color="tipoColor(item.tipo)" size="small" variant="flat">
            {{ tipoLabel(item.tipo) }}
          </v-chip>
        </template>
        <template #item.personal="{ item }">
          <div>{{ item.personal?.nombres }} {{ item.personal?.apellidos }}</div>
          <div v-if="item.personal_operaciones" class="text-caption text-medium-emphasis">
            Entregado por: {{ item.personal_operaciones.nombres }} {{ item.personal_operaciones.apellidos }}
          </div>
        </template>
        <template #item.items="{ item }">
          {{ item.items?.length || 0 }} ítem(s)
          <div class="text-caption text-medium-emphasis">
            {{ resumenItems(item) }}
          </div>
        </template>
        <template #item.monto_total="{ item }">
          <span v-if="item.cobrar">Q{{ formatMoney(item.monto_total) }}</span>
          <span v-else class="text-medium-emphasis">Sin cobro</span>
          <div v-if="item.cuotas_totales" class="text-caption text-medium-emphasis">
            {{ item.cuotas_totales }} cuota(s)
            <span v-if="item.monto_cuota"> · Q{{ formatMoney(item.monto_cuota) }}</span>
          </div>
        </template>
        <template #item.estado="{ item }">
          <v-chip :color="item.devuelta_at || !item.pendiente_devolucion ? 'success' : 'warning'" size="small" variant="tonal">
            {{ estadoEntrega(item) }}
          </v-chip>
        </template>
        <template #item.acciones="{ item }">
          <v-btn
            color="secondary"
            size="small"
            variant="tonal"
            @click="abrirVistaPreviaBoleta(item)"
          >
            <v-icon start>mdi-printer</v-icon>
            Boleta
          </v-btn>
          <v-btn
            v-if="canManage && item.pendiente_devolucion !== false && !item.devuelta_at"
            class="ml-1"
            color="primary"
            size="small"
            variant="tonal"
            @click="abrirDevolucion(item)"
          >
            <v-icon start>mdi-package-down</v-icon>
            Devolver
          </v-btn>
          <v-btn
            v-if="item.cobrar && !item.grupo_uniforme"
            class="ml-1"
            color="info"
            size="small"
            variant="tonal"
            :to="linkDescuento(item)"
          >
            Armar cuotas
          </v-btn>
          <v-chip
            v-else-if="item.grupo_uniforme"
            class="ml-1"
            color="success"
            size="small"
            variant="tonal"
          >
            Descuento creado
          </v-chip>
        </template>
      </v-data-table-server>
    </v-card>

    <v-card v-show="pestana === 'devoluciones'" elevation="2" rounded="xl">
      <v-data-table-server
        v-model:items-per-page="porPaginaDev"
        v-model:page="paginaDev"
        :headers="headersDevolucion"
        :items="devoluciones"
        :items-length="totalDevoluciones"
        :loading="loadingDevoluciones"
        @update:options="onOpcionesDevoluciones"
      >
        <template #item.fecha="{ item }">
          {{ formatDate(item.fecha) }}
        </template>
        <template #item.persona="{ item }">
          {{ item.nombre_persona }}
        </template>
        <template #item.prendas="{ item }">
          {{ resumenPrendas(item) }}
        </template>
        <template #item.acciones="{ item }">
          <v-btn color="secondary" size="small" variant="tonal" @click="abrirBoletaDevolucionUniforme(item)">
            <v-icon start>mdi-printer</v-icon>
            Boleta
          </v-btn>
        </template>
      </v-data-table-server>
    </v-card>

    <!-- ========== KIT ========== -->
    <v-dialog v-model="dialogKit" max-width="820" persistent scrollable>
      <v-card rounded="xl">
        <v-card-title class="bg-primary pa-4 text-white">
          Armar kit / uniforme
        </v-card-title>
        <v-card-text class="pa-6">
          <v-alert class="mb-4" density="compact" type="info" variant="tonal">
            Puedes cargar un combo, marcar las prendas frecuentes o armar prenda por prenda. El monto total va en la boleta y, si dejas las cuotas activas, se registra en planilla al entregar (también si es aspirante: al contratarlo ya está el descuento).
          </v-alert>

          <v-select
            v-model="kitId"
            class="mb-4"
            clearable
            item-title="nombre"
            item-value="id"
            :items="kits"
            label="Cargar combo prearmado"
            no-data-text="No hay combos. Créalos en Bodega → Combos."
            variant="outlined"
            @update:model-value="aplicarCombo"
          />

          <v-autocomplete
            v-model="form.personal_id"
            class="mb-2"
            clearable
            :custom-filter="() => true"
            item-title="nombre_completo"
            item-value="id"
            :items="personalOpts"
            :loading="loadingPersonal"
            label="Usuario final (agente) *"
            no-data-text="No está de alta. Usa Aspirante para crear la ficha y entregar el uniforme."
            placeholder="Buscar agente, administrativo o aspirante..."
            variant="outlined"
            @update:search="buscarPersonal"
          />
          <div class="d-flex justify-end mb-2">
            <v-btn color="info" size="small" variant="tonal" @click="abrirAspirante">
              <v-icon start>mdi-account-plus</v-icon>
              Aspirante
            </v-btn>
          </div>
          <v-alert v-if="tallasPersona" class="mb-3" density="compact" type="info" variant="tonal">
            Tallas en su ficha: {{ tallasPersona }}. Bodega las ve aquí; la entrega usa la talla del producto.
          </v-alert>
          <v-switch
            v-model="form.via_operaciones"
            class="mb-2"
            color="primary"
            density="compact"
            hide-details
            label="Lo entrega un administrativo (el agente ya está en el punto)"
          />
          <v-autocomplete
            v-if="form.via_operaciones"
            v-model="form.personal_operaciones_id"
            class="mb-2"
            clearable
            :custom-filter="() => true"
            item-title="nombre_completo"
            item-value="id"
            :items="adminOpts"
            :loading="loadingAdmin"
            label="Entregado por (administrativo) *"
            no-data-text="No aparece. Debe estar activo y marcado como administrativo, o su puesto o departamento debe decir gerencia, jefatura o administración."
            placeholder="Buscar administrativo o gerencia..."
            variant="outlined"
            @update:search="buscarEntregadoPor"
          />
          <v-sheet class="pa-4 mb-4 rounded-lg" border>
            <div class="text-subtitle-2 font-weight-bold mb-3">Control de uniformes</div>
            <v-row dense>
              <v-col cols="12" md="6">
                <v-text-field
                  v-model="form.precio_boleta"
                  density="compact"
                  :disabled="!form.a_cuotas"
                  hint="Este monto va en la boleta y se divide en las cuotas de planilla."
                  label="Monto total del uniforme *"
                  persistent-hint
                  prefix="Q"
                  min="0"
                  step="0.01"
                  type="number"
                  variant="outlined"
                />
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field
                  v-model.number="form.cuotas_totales"
                  density="compact"
                  :disabled="!form.a_cuotas"
                  label="Número de cuotas *"
                  max="60"
                  min="1"
                  type="number"
                  variant="outlined"
                />
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field
                  density="compact"
                  hint="Calculado automáticamente"
                  label="Monto por cuota"
                  persistent-hint
                  prefix="Q"
                  readonly
                  :model-value="formatMoney(montoPorCuota)"
                  variant="outlined"
                />
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field
                  v-model="form.fecha_entrega"
                  density="compact"
                  label="Fecha de entrega del uniforme"
                  type="date"
                  variant="outlined"
                />
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field
                  v-model="form.fecha_inicio_descuento"
                  density="compact"
                  :disabled="!form.a_cuotas"
                  label="Fecha del primer pago"
                  type="date"
                  variant="outlined"
                />
              </v-col>
              <v-col cols="12" md="6">
                <v-text-field
                  v-model="form.descripcion_descuento"
                  density="compact"
                  :disabled="!form.a_cuotas"
                  label="Concepto"
                  placeholder="Kit uniforme agente..."
                  variant="outlined"
                />
              </v-col>
            </v-row>
            <v-switch
              v-model="form.a_cuotas"
              class="mt-1"
              color="primary"
              density="compact"
              hide-details
              label="Registrar cuotas en planilla"
            />
          </v-sheet>

          <div class="text-subtitle-2 font-weight-bold mb-1">Prendas frecuentes</div>
          <div class="d-flex flex-wrap ga-x-4 mb-3">
            <v-checkbox
              v-for="prenda in prendasRapidas"
              :key="prenda.key"
              density="compact"
              hide-details
              :label="prenda.label"
              :model-value="prendasMarcadas.includes(prenda.key)"
              @update:model-value="(marcado) => togglePrenda(prenda, marcado)"
            />
          </div>

          <div class="text-subtitle-2 font-weight-bold mb-2">Ítems del conjunto</div>
          <v-row dense class="mb-2">
            <v-col cols="12" md="5">
              <v-autocomplete
                v-model="draft.producto_id"
                clearable
                density="compact"
                :custom-filter="() => true"
                :item-title="productoLabel"
                item-value="id"
                :items="productosOpts"
                :loading="loadingProductos"
                label="Producto de uniforme"
                no-data-text="Sin ítems de uniforme"
                placeholder="Buscar camisa, pantalón, chaleco..."
                variant="outlined"
                @click:clear="limpiarBusquedaProducto"
                @update:model-value="onDraftProducto"
                @update:search="buscarProducto"
              />
            </v-col>
            <v-col cols="12" md="3">
              <v-select
                v-model="draft.variante_id"
                density="compact"
                :disabled="!draft.producto_id"
                item-title="etiqueta"
                item-value="id"
                :items="draftVariantes"
                label="Variante / talla"
                variant="outlined"
              />
            </v-col>
            <v-col cols="6" md="2">
              <v-text-field v-model.number="draft.cantidad" density="compact" label="Cant." min="1" type="number" variant="outlined" />
            </v-col>
            <v-col cols="6" md="2">
              <v-text-field v-model.number="draft.precio_unitario" density="compact" label="Precio Q" min="0" step="0.01" type="number" variant="outlined" />
            </v-col>
          </v-row>
          <div class="d-flex mb-3">
            <v-spacer />
            <v-btn color="secondary" variant="tonal" @click="agregarItemKit">
              <v-icon start>mdi-plus</v-icon>
              Agregar al kit
            </v-btn>
          </div>

          <v-alert v-if="itemError" class="mb-3" density="compact" type="warning" variant="tonal">{{ itemError }}</v-alert>

          <v-table v-if="form.items.length" class="mb-4" density="compact">
            <thead>
              <tr>
                <th>Producto</th>
                <th>Cant.</th>
                <th>Precio</th>
                <th>Subtotal</th>
                <th />
              </tr>
            </thead>
            <tbody>
              <tr v-for="(it, idx) in form.items" :key="idx">
                <td>
                  {{ it.nombre }}
                  <v-select
                    v-if="it.variantes?.length"
                    v-model="it.variante_id"
                    class="mt-1"
                    density="compact"
                    hide-details
                    item-title="etiqueta"
                    item-value="id"
                    :items="it.variantes"
                    label="Talla / condición"
                    variant="outlined"
                    @update:model-value="onItemVariante(it)"
                  />
                  <div v-else class="text-caption">{{ it.etiqueta }} · stock {{ it.existencia }}</div>
                </td>
                <td>{{ it.cantidad }}</td>
                <td>
                  <v-text-field
                    v-model.number="it.precio_unitario"
                    density="compact"
                    hide-details
                    min="0"
                    prefix="Q"
                    step="0.01"
                    style="max-width: 110px"
                    type="number"
                    variant="outlined"
                  />
                </td>
                <td>Q{{ formatMoney(it.cantidad * (it.precio_unitario || 0)) }}</td>
                <td>
                  <v-btn color="error" icon="mdi-delete" size="small" variant="text" @click="quitarItem(idx)" />
                </td>
              </tr>
            </tbody>
          </v-table>
          <v-alert v-else class="mb-4" density="compact" type="info" variant="tonal">
            Agrega camisa, pantalón, gorra, etc. para armar el conjunto. El monto total se calcula con esas prendas.
          </v-alert>

          <v-textarea v-model="form.observaciones" class="mt-3" label="Observaciones" rows="2" variant="outlined" />
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialogKit = false">Cancelar</v-btn>
          <v-btn color="primary" :disabled="!puedeGuardarKit" :loading="saving" variant="elevated" @click="guardar">
            {{ form.a_cuotas ? 'Registrar kit y descuento' : 'Registrar kit' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- ========== REPOSICIÓN ========== -->
    <v-dialog v-model="dialogReposicion" max-width="560" persistent>
      <v-card rounded="xl">
        <v-card-title class="bg-warning pa-4 text-white">
          Reposición de equipo
        </v-card-title>
        <v-card-text class="pa-6">
          <v-alert class="mb-4" density="compact" type="warning" variant="tonal">
            Para cuando pierden o dañan algo (gorra, radio, etc.). Puedes agregar varios productos. Tú decides si se cobra o no.
          </v-alert>

          <v-autocomplete
            v-model="form.personal_id"
            class="mb-2"
            clearable
            :custom-filter="() => true"
            item-title="nombre_completo"
            item-value="id"
            :items="personalOpts"
            :loading="loadingPersonal"
            label="Usuario final (agente) *"
            no-data-text="No está de alta. Usa Aspirante para crear la ficha y entregar el uniforme."
            placeholder="Buscar agente, administrativo o aspirante..."
            variant="outlined"
            @update:search="buscarPersonal"
          />
          <div class="d-flex justify-end mb-2">
            <v-btn color="info" size="small" variant="tonal" @click="abrirAspirante">
              <v-icon start>mdi-account-plus</v-icon>
              Aspirante
            </v-btn>
          </div>
          <v-alert v-if="tallasPersona" class="mb-3" density="compact" type="info" variant="tonal">
            Tallas en su ficha: {{ tallasPersona }}. Bodega las ve aquí; la entrega usa la talla del producto.
          </v-alert>
          <v-switch
            v-model="form.via_operaciones"
            class="mb-2"
            color="primary"
            density="compact"
            hide-details
            label="Lo entrega un administrativo (el agente ya está en el punto)"
          />
          <v-autocomplete
            v-if="form.via_operaciones"
            v-model="form.personal_operaciones_id"
            class="mb-2"
            clearable
            :custom-filter="() => true"
            item-title="nombre_completo"
            item-value="id"
            :items="adminOpts"
            :loading="loadingAdmin"
            label="Entregado por (administrativo) *"
            no-data-text="No aparece. Debe estar activo y marcado como administrativo, o su puesto o departamento debe decir gerencia, jefatura o administración."
            placeholder="Buscar administrativo o gerencia..."
            variant="outlined"
            @update:search="buscarEntregadoPor"
          />
          <v-select
            v-model="form.motivo_reposicion"
            class="mb-2"
            :items="motivosReposicion"
            label="Motivo *"
            variant="outlined"
          />
          <v-switch
            v-model="form.cambio_por_dano"
            class="mb-2"
            color="warning"
            density="compact"
            hide-details
            label="Cambio por daño: entra la prenda dañada (no vuelve a stock bueno) y sale la nueva"
          />
          <v-text-field v-model="form.fecha_entrega" class="mb-2" label="Fecha" type="date" variant="outlined" />

          <v-autocomplete
            v-model="draft.producto_id"
            class="mb-2"
            clearable
            :custom-filter="() => true"
            :item-title="productoLabel"
            item-value="id"
            :items="productosOpts"
            :loading="loadingProductos"
            label="Qué se repone *"
            placeholder="Buscar producto..."
            variant="outlined"
            @update:model-value="onDraftProducto"
            @update:search="buscarProducto"
          />
          <v-select
            v-model="draft.variante_id"
            class="mb-2"
            :disabled="!draft.producto_id"
            item-title="etiqueta"
            item-value="id"
            :items="draftVariantes"
            label="Variante / talla *"
            variant="outlined"
          />
          <v-text-field v-model.number="draft.cantidad" class="mb-3" label="Cantidad *" min="1" type="number" variant="outlined" />
          <div class="d-flex mb-3">
            <v-spacer />
            <v-btn color="warning" variant="tonal" @click="agregarItemReposicion">
              <v-icon start>mdi-plus</v-icon>
              Agregar producto
            </v-btn>
          </div>
          <v-table v-if="form.items.length" class="mb-3" density="compact">
            <thead>
              <tr>
                <th>Producto</th>
                <th>Cant.</th>
                <th v-if="form.cobrar">Precio</th>
                <th />
              </tr>
            </thead>
            <tbody>
              <tr v-for="(it, idx) in form.items" :key="idx">
                <td>{{ it.nombre }} <span class="text-caption">{{ it.etiqueta }}</span></td>
                <td>{{ it.cantidad }}</td>
                <td v-if="form.cobrar">Q{{ formatMoney(it.precio_unitario) }}</td>
                <td>
                  <v-btn color="error" icon="mdi-delete" size="small" variant="text" @click="quitarItem(idx)" />
                </td>
              </tr>
            </tbody>
          </v-table>

          <v-card border class="pa-4 mb-3" rounded="lg" variant="outlined">
            <div class="text-subtitle-2 font-weight-bold mb-2">¿Se cobra al trabajador?</div>
            <v-radio-group v-model="form.cobrar" class="mt-0" color="warning" hide-details inline>
              <v-radio :value="false" label="No cobrar (solo reponer)" />
              <v-radio :value="true" label="Sí cobrar" />
            </v-radio-group>
            <template v-if="form.cobrar">
              <v-text-field
                v-model.number="draft.precio_unitario"
                class="mt-3"
                label="Monto a descontar *"
                min="0.01"
                prefix="Q"
                step="0.01"
                type="number"
                variant="outlined"
              />
              <v-row dense>
                <v-col cols="6">
                  <v-text-field v-model.number="form.cuotas_totales" label="Cuotas" max="60" min="1" type="number" variant="outlined" />
                </v-col>
                <v-col cols="6">
                  <v-text-field v-model="form.fecha_inicio_descuento" label="Inicio 1ª cuota" type="date" variant="outlined" />
                </v-col>
              </v-row>
            </template>
          </v-card>

          <v-text-field
            v-model="form.precio_boleta"
            class="mb-3"
            clearable
            hint="Vacío para anotarlo a mano. Si lo escribes, ese es el total de la boleta."
            label="Precio total en la boleta"
            persistent-hint
            prefix="Q"
            type="number"
            min="0"
            step="0.01"
            variant="outlined"
          />
          <v-alert v-if="itemError" class="mb-3" density="compact" type="warning" variant="tonal">{{ itemError }}</v-alert>
          <v-textarea v-model="form.observaciones" label="Observaciones" rows="2" variant="outlined" />
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialogReposicion = false">Cancelar</v-btn>
          <v-btn color="warning" :disabled="!puedeGuardarReposicion" :loading="saving" variant="elevated" @click="guardar">
            {{ form.cobrar ? 'Reponer y cobrar' : 'Reponer sin cobro' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- ========== SIMPLE ========== -->
    <v-dialog v-model="dialogSimple" max-width="520" persistent>
      <v-card rounded="xl">
        <v-card-title class="bg-secondary pa-4 text-white">
          Entrega simple
        </v-card-title>
        <v-card-text class="pa-6">
          <v-alert class="mb-4" density="compact" type="info" variant="tonal">
            Entrega de uno o varios productos. Baja stock y queda registrado a quién se le dio. Si es para un administrativo, búscalo en usuario final.
          </v-alert>

          <v-autocomplete
            v-model="form.personal_id"
            class="mb-2"
            clearable
            :custom-filter="() => true"
            item-title="nombre_completo"
            item-value="id"
            :items="personalOpts"
            :loading="loadingPersonal"
            label="Usuario final (agente) *"
            no-data-text="No está de alta. Usa Aspirante para crear la ficha y entregar el uniforme."
            placeholder="Buscar agente, administrativo o aspirante..."
            variant="outlined"
            @update:search="buscarPersonal"
          />
          <div class="d-flex justify-end mb-2">
            <v-btn color="info" size="small" variant="tonal" @click="abrirAspirante">
              <v-icon start>mdi-account-plus</v-icon>
              Aspirante
            </v-btn>
          </div>
          <v-alert v-if="tallasPersona" class="mb-3" density="compact" type="info" variant="tonal">
            Tallas en su ficha: {{ tallasPersona }}. Bodega las ve aquí; la entrega usa la talla del producto.
          </v-alert>
          <v-switch
            v-model="form.via_operaciones"
            class="mb-2"
            color="primary"
            density="compact"
            hide-details
            label="Lo entrega un administrativo (el agente ya está en el punto)"
          />
          <v-autocomplete
            v-if="form.via_operaciones"
            v-model="form.personal_operaciones_id"
            class="mb-2"
            clearable
            :custom-filter="() => true"
            item-title="nombre_completo"
            item-value="id"
            :items="adminOpts"
            :loading="loadingAdmin"
            label="Entregado por (administrativo) *"
            no-data-text="No aparece. Debe estar activo y marcado como administrativo, o su puesto o departamento debe decir gerencia, jefatura o administración."
            placeholder="Buscar administrativo o gerencia..."
            variant="outlined"
            @update:search="buscarEntregadoPor"
          />
          <v-text-field v-model="form.fecha_entrega" class="mb-2" label="Fecha" type="date" variant="outlined" />
          <v-autocomplete
            v-model="draft.producto_id"
            class="mb-2"
            clearable
            :custom-filter="() => true"
            :item-title="productoLabel"
            item-value="id"
            :items="productosOpts"
            :loading="loadingProductos"
            label="Producto *"
            placeholder="Buscar producto..."
            variant="outlined"
            @update:model-value="onDraftProducto"
            @update:search="buscarProducto"
          />
          <v-select
            v-model="draft.variante_id"
            class="mb-2"
            :disabled="!draft.producto_id"
            item-title="etiqueta"
            item-value="id"
            :items="draftVariantes"
            label="Variante *"
            variant="outlined"
          />
          <v-text-field v-model.number="draft.cantidad" class="mb-2" label="Cantidad *" min="1" type="number" variant="outlined" />
          <div class="d-flex mb-3">
            <v-spacer />
            <v-btn color="secondary" variant="tonal" @click="agregarItemSimple">
              <v-icon start>mdi-plus</v-icon>
              Agregar producto
            </v-btn>
          </div>
          <v-table v-if="form.items.length" class="mb-3" density="compact">
            <thead>
              <tr>
                <th>Producto</th>
                <th>Cant.</th>
                <th />
              </tr>
            </thead>
            <tbody>
              <tr v-for="(it, idx) in form.items" :key="idx">
                <td>{{ it.nombre }} <span class="text-caption">{{ it.etiqueta }}</span></td>
                <td>{{ it.cantidad }}</td>
                <td>
                  <v-btn color="error" icon="mdi-delete" size="small" variant="text" @click="quitarItem(idx)" />
                </td>
              </tr>
            </tbody>
          </v-table>
          <v-text-field
            v-model="form.precio_boleta"
            class="mb-2"
            clearable
            hint="Vacío para anotarlo a mano. Si lo escribes, ese es el total de la boleta."
            label="Precio total en la boleta"
            persistent-hint
            prefix="Q"
            type="number"
            min="0"
            step="0.01"
            variant="outlined"
          />
          <v-textarea v-model="form.observaciones" label="Observaciones" rows="2" variant="outlined" />
          <v-alert v-if="itemError" class="mt-3" density="compact" type="warning" variant="tonal">{{ itemError }}</v-alert>
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialogSimple = false">Cancelar</v-btn>
          <v-btn color="secondary" :disabled="!puedeGuardarSimple" :loading="saving" variant="elevated" @click="guardar">
            Entregar
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogAspirante" max-width="520" persistent>
      <v-card rounded="xl">
        <v-card-title class="bg-info pa-4 text-white">
          Aspirante
        </v-card-title>
        <v-card-text class="pa-6">
          <p class="text-body-2 text-medium-emphasis mb-4">
            Aún no es alta. Se crea una pre-alta para entregarle el uniforme. Luego marca gorgorito, playera negra, gafete y botas, escribe el monto total y las cuotas: la boleta sale sola y el descuento queda en planilla para cuando lo contraten.
          </p>
          <v-text-field v-model="aspirante.nombres" class="mb-2" label="Nombres *" variant="outlined" />
          <v-text-field v-model="aspirante.apellidos" class="mb-2" label="Apellidos *" variant="outlined" />
          <v-text-field v-model="aspirante.dpi" class="mb-2" label="DPI (13 dígitos) *" maxlength="13" variant="outlined" />
          <v-text-field v-model="aspirante.telefono" class="mb-3" label="Teléfono" variant="outlined" />
          <div class="text-caption text-medium-emphasis mb-2">Tallas</div>
          <v-row dense>
            <v-col cols="6">
              <v-text-field v-model="aspirante.tallas.talla_camisa" density="compact" label="Camisa" variant="outlined" />
            </v-col>
            <v-col cols="6">
              <v-text-field v-model="aspirante.tallas.talla_pantalon" density="compact" label="Pantalón" variant="outlined" />
            </v-col>
            <v-col cols="6">
              <v-text-field v-model="aspirante.tallas.talla_zapato" density="compact" label="Calzado" variant="outlined" />
            </v-col>
            <v-col cols="6">
              <v-text-field v-model="aspirante.tallas.talla_chaleco" density="compact" label="Chaleco" variant="outlined" />
            </v-col>
            <v-col cols="6">
              <v-text-field v-model="aspirante.tallas.talla_gorra" density="compact" label="Gorra" variant="outlined" />
            </v-col>
          </v-row>
          <v-alert v-if="aspiranteError" class="mt-2" density="compact" type="warning" variant="tonal">
            {{ aspiranteError }}
          </v-alert>
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialogAspirante = false">Cancelar</v-btn>
          <v-btn color="info" :loading="guardandoAspirante" variant="elevated" @click="guardarAspirante">
            Guardar y usar en la entrega
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-dialog v-model="dialogBoleta" max-width="960" scrollable @update:model-value="onCerrarVistaPrevia">
      <v-card rounded="xl">
        <v-card-title class="d-flex align-center pa-4">
          <v-icon class="mr-2" color="secondary">mdi-file-eye-outline</v-icon>
          Vista previa · Boleta {{ previewNumero }}
          <v-spacer />
          <v-btn icon="mdi-close" variant="text" @click="cerrarVistaPrevia" />
        </v-card-title>
        <v-card-text class="pa-0">
          <div v-if="loadingBoleta" class="text-center pa-12">
            <v-progress-circular color="primary" indeterminate size="40" />
            <div class="text-body-2 mt-3">Generando boleta…</div>
          </div>
          <iframe
            v-else-if="previewUrl"
            class="boleta-preview"
            :src="previewUrl"
            title="Vista previa de boleta"
          />
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-btn
            color="secondary"
            :disabled="!previewUrl"
            variant="tonal"
            @click="descargarBoletaPreview"
          >
            <v-icon start>mdi-download</v-icon>
            Descargar
          </v-btn>
          <v-btn
            color="primary"
            :disabled="!previewUrl"
            variant="tonal"
            @click="imprimirBoletaPreview"
          >
            <v-icon start>mdi-printer</v-icon>
            Imprimir
          </v-btn>
          <v-spacer />
          <v-btn variant="text" @click="cerrarVistaPrevia">Cerrar</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <DevolucionBoletaDialog
      v-model="dialogDevolucion"
      :entrega="entregaDevolucion"
      @done="onDevolucionOk"
      @error="onDevolucionError"
    />

    <v-dialog v-model="dialogDevolucionLibre" max-width="640" persistent>
      <v-card rounded="xl">
        <v-card-title class="pa-4 text-h6">Devolución de uniforme</v-card-title>
        <v-card-text>
          <p class="text-body-2 text-medium-emphasis mb-3">
            Para quien no tiene boleta de entrega (por antigüedad). Escribe el nombre o búscalo, y marca qué prendas devuelve.
          </p>
          <v-combobox
            v-model="devolucionLibre.persona"
            class="mb-2"
            clearable
            item-title="nombre_completo"
            :items="devolucionPersonalOpts"
            label="Nombre de la persona *"
            :loading="loadingDevolucionPersonal"
            placeholder="Nombre, aunque no esté en el sistema"
            variant="outlined"
            @update:search="buscarPersonaDevolucion"
          />
          <v-text-field v-model="devolucionLibre.fecha" class="mb-4" label="Fecha" type="date" variant="outlined" />
          <div v-for="prenda in devolucionLibre.prendas" :key="prenda.clave" class="d-flex align-center ga-3 mb-2">
            <v-checkbox
              v-model="prenda.devuelve"
              class="flex-grow-1"
              density="compact"
              hide-details
              :label="prenda.nombre"
            />
            <v-text-field
              v-if="prenda.usaTalla"
              v-model="prenda.talla"
              density="compact"
              hide-details
              label="Talla"
              style="max-width: 120px"
              variant="outlined"
            />
          </div>
          <v-textarea v-model="devolucionLibre.observaciones" class="mt-3" label="Observaciones" rows="2" variant="outlined" />
        </v-card-text>
        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialogDevolucionLibre = false">Cancelar</v-btn>
          <v-btn color="primary" :loading="guardandoDevolucionLibre" variant="elevated" @click="guardarDevolucionUniforme">
            Registrar devolución
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-snackbar v-model="snackbar.show" :color="snackbar.color" timeout="4000">
      {{ snackbar.text }}
    </v-snackbar>
  </v-container>
</template>

<script setup>
  import { computed, onUnmounted, reactive, ref, watch } from 'vue'
  import { useRoute } from 'vue-router'
  import { format } from 'date-fns'
  import { es } from 'date-fns/locale'
  import bodegaService from '@/services/bodegaService'
  import personalService from '@/services/personalService'
  import { useAuthStore } from '@/stores/auth'
  import DevolucionBoletaDialog from '@/components/bodega/DevolucionBoletaDialog.vue'

  const authStore = useAuthStore()
  const route = useRoute()
  const buscarEntrega = ref(typeof route.query.buscar === 'string' ? route.query.buscar : '')
  const canManage = computed(() => authStore.hasPermission('manage-bodega'))

  const loading = ref(false)
  const saving = ref(false)
  const loadingPersonal = ref(false)
  const loadingAdmin = ref(false)
  const loadingProductos = ref(false)
  const items = ref([])
  const pagina = ref(1)
  const porPagina = ref(20)
  const totalEntregas = ref(0)
  const pestana = ref('entregas')
  const devoluciones = ref([])
  const paginaDev = ref(1)
  const porPaginaDev = ref(20)
  const totalDevoluciones = ref(0)
  const loadingDevoluciones = ref(false)
  const dialogKit = ref(false)
  const dialogAspirante = ref(false)
  const guardandoAspirante = ref(false)
  const aspiranteError = ref('')
  const aspirante = reactive({
    nombres: '',
    apellidos: '',
    dpi: '',
    telefono: '',
    tallas: {
      talla_camisa: '',
      talla_pantalon: '',
      talla_zapato: '',
      talla_chaleco: '',
      talla_gorra: '',
    },
  })
  const dialogReposicion = ref(false)
  const dialogSimple = ref(false)
  const personalOpts = ref([])
  const adminOpts = ref([])
  const productosOpts = ref([])
  const kits = ref([])
  const kitId = ref(null)
  const draftVariantes = ref([])
  const itemError = ref('')
  const prendasMarcadas = ref([])
  const prendasRapidas = [
    { key: 'gorgorito', label: 'Gorgorito', buscar: 'gorgor' },
    { key: 'playera', label: 'Playera negra', buscar: 'playera', prefer: /negr/i },
    { key: 'gafete', label: 'Gafete', buscar: 'gafete' },
    { key: 'botas', label: 'Botas militares', buscar: 'bota', prefer: /militar/i },
  ]
  const dialogBoleta = ref(false)
  const dialogDevolucion = ref(false)
  const dialogDevolucionLibre = ref(false)
  const guardandoDevolucionLibre = ref(false)
  const loadingDevolucionPersonal = ref(false)
  const devolucionPersonalOpts = ref([])
  const prendasDevolucionBase = () => ([
    { clave: 'camisa', nombre: 'Camisa', usaTalla: true, devuelve: false, talla: '' },
    { clave: 'pantalon', nombre: 'Pantalón', usaTalla: true, devuelve: false, talla: '' },
    { clave: 'chaleco', nombre: 'Chaleco', usaTalla: true, devuelve: false, talla: '' },
    { clave: 'gorra', nombre: 'Gorra', usaTalla: true, devuelve: false, talla: '' },
    { clave: 'gorgorito', nombre: 'Gorgorito', usaTalla: false, devuelve: false, talla: '' },
    { clave: 'gafete', nombre: 'Gafete', usaTalla: false, devuelve: false, talla: '' },
    { clave: 'botas', nombre: 'Botas', usaTalla: true, devuelve: false, talla: '' },
  ])
  const devolucionLibre = reactive({
    persona: null,
    fecha: localDate(),
    observaciones: '',
    prendas: prendasDevolucionBase(),
  })
  const entregaDevolucion = ref(null)
  const loadingBoleta = ref(false)
  const previewUrl = ref('')
  const previewNumero = ref('')
  const snackbar = reactive({ show: false, text: '', color: 'success' })

  const form = reactive({
    tipo: 'kit',
    personal_id: null,
    personal_operaciones_id: null,
    via_operaciones: false,
    cambio_por_dano: false,
    fecha_entrega: localDate(),
    motivo_reposicion: null,
    cobrar: true,
    a_cuotas: true,
    observaciones: '',
    precio_boleta: '',
    items: [],
    cuotas_totales: 10,
    fecha_inicio_descuento: localDate(),
    descripcion_descuento: '',
  })

  const draft = reactive({
    producto_id: null,
    variante_id: null,
    cantidad: 1,
    precio_unitario: 0,
    nombre: '',
  })

  const motivosReposicion = ['Pérdida', 'Daño', 'Desgaste', 'Cambio de talla', 'Otro']

  const headers = [
    { title: 'Fecha', key: 'fecha_entrega' },
    { title: 'Tipo', key: 'tipo' },
    { title: 'Personal', key: 'personal' },
    { title: 'Ítems', key: 'items', sortable: false },
    { title: 'Boleta', key: 'numero_boleta' },
    { title: 'Monto', key: 'monto_total' },
    { title: 'Estado', key: 'estado', sortable: false },
    { title: '', key: 'acciones', sortable: false, width: '320px' },
  ]

  const headersDevolucion = [
    { title: 'Fecha', key: 'fecha' },
    { title: 'Persona', key: 'persona', sortable: false },
    { title: 'Prendas', key: 'prendas', sortable: false },
    { title: 'Observaciones', key: 'observaciones', sortable: false },
    { title: '', key: 'acciones', sortable: false, width: '140px' },
  ]

  const montoTotal = computed(() =>
    form.items.reduce((sum, it) => sum + (Number(it.cantidad) || 0) * (Number(it.precio_unitario) || 0), 0)
  )

  const montoCobro = computed(() => {
    const manual = Number(form.precio_boleta)
    if (manual > 0) return manual
    return montoTotal.value
  })

  const montoPorCuota = computed(() => {
    const n = Number(form.cuotas_totales || 0)
    if (!n || montoCobro.value <= 0) return 0
    return Math.round((montoCobro.value / n) * 100) / 100
  })

  const puedeGuardarKit = computed(() => {
    if (!form.personal_id || !form.items.length) return false
    if (form.via_operaciones && !form.personal_operaciones_id) return false
    if (form.items.some(it => !it.variante_id)) return false
    if (form.a_cuotas) {
      if (montoCobro.value <= 0) return false
      if (!form.cuotas_totales || form.cuotas_totales < 1) return false
      if (!(Number(form.precio_boleta) > 0) && form.items.some(it => Number(it.precio_unitario) <= 0)) return false
    }
    return true
  })

  const puedeGuardarReposicion = computed(() => {
    if (!form.personal_id || !form.motivo_reposicion) return false
    if (form.via_operaciones && !form.personal_operaciones_id) return false
    if (!form.items.length && !draft.variante_id) return false
    if (form.cobrar) {
      const lineas = draft.variante_id ? [...form.items, draft] : form.items
      if (lineas.some(it => Number(it.precio_unitario) <= 0)) return false
      if (!form.cuotas_totales || form.cuotas_totales < 1) return false
    }
    return true
  })

  const puedeGuardarSimple = computed(() =>
    !!(form.personal_id && (form.items.length || draft.variante_id)
      && (!form.via_operaciones || form.personal_operaciones_id))
  )

  const tallasPersona = computed(() => {
    const persona = personalOpts.value.find(p => p.id === form.personal_id)
    const tallas = persona?.tallas
    if (!tallas) return ''
    return [
      tallas.talla_camisa && `Camisa ${tallas.talla_camisa}`,
      tallas.talla_pantalon && `Pantalón ${tallas.talla_pantalon}`,
      tallas.talla_zapato && `Calzado ${tallas.talla_zapato}`,
      tallas.talla_chaleco && `Chaleco ${tallas.talla_chaleco}`,
      tallas.talla_gorra && `Gorra ${tallas.talla_gorra}`,
    ].filter(Boolean).join(' · ')
  })

  function localDate () {
    const d = new Date()
    return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`
  }

  function formatDate (date) {
    if (!date) return '—'
    const d = String(date).includes('T') ? new Date(date) : new Date(date + 'T12:00:00')
    if (Number.isNaN(d.getTime())) return date
    return format(d, 'dd/MM/yyyy', { locale: es })
  }

  function formatMoney (n) {
    return Number(n || 0).toLocaleString('es-GT', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
  }

  function productoLabel (p) {
    return [p.codigo, p.nombre].filter(Boolean).join(' · ')
  }

  function precioSugerido (variante) {
    return Number(variante?.precio_sugerido || 0)
  }

  function tipoLabel (tipo) {
    return ({ kit: 'Kit', reposicion: 'Reposición', simple: 'Simple' })[tipo] || tipo
  }

  function tipoColor (tipo) {
    return ({ kit: 'primary', reposicion: 'warning', simple: 'secondary' })[tipo] || 'grey'
  }

  function resumenItems (entrega) {
    const list = entrega.items || []
    return list.slice(0, 3).map(i => i.variante?.producto?.nombre).filter(Boolean).join(', ')
      + (list.length > 3 ? '…' : '')
  }

  function linkDescuento (entrega) {
    return {
      name: 'personal-detalle',
      params: { id: entrega.personal_id },
      query: {
        tab: 'transacciones',
        tipo: 'uniforme',
        monto: String(entrega.monto_total ?? 0),
        desc: entrega.tipo === 'reposicion'
          ? `Reposición${entrega.motivo_reposicion ? ' - ' + entrega.motivo_reposicion : ''}`
          : 'Kit / uniforme entregado',
      },
    }
  }

  function mapEntregadores (list) {
    return mapPersonal(list).map(p => ({
      ...p,
      nombre_completo: p.puesto ? `${p.nombre_completo} — ${p.puesto}` : p.nombre_completo,
    }))
  }

  function mapPersonal (list) {
    return (list || []).map(p => ({
      ...p,
      nombre_completo: `${p.nombre_completo || `${p.nombres || ''} ${p.apellidos || ''}`.trim()}${p.estado === 'pre_alta' ? ' — Aspirante' : ''}`,
    }))
  }

  function abrirAspirante () {
    aspiranteError.value = ''
    aspirante.nombres = ''
    aspirante.apellidos = ''
    aspirante.dpi = ''
    aspirante.telefono = ''
    aspirante.tallas.talla_camisa = ''
    aspirante.tallas.talla_pantalon = ''
    aspirante.tallas.talla_zapato = ''
    aspirante.tallas.talla_chaleco = ''
    aspirante.tallas.talla_gorra = ''
    dialogAspirante.value = true
  }

  async function guardarAspirante () {
    aspiranteError.value = ''
    const dpi = String(aspirante.dpi || '').replace(/\D/g, '')
    if (!aspirante.nombres.trim() || !aspirante.apellidos.trim()) {
      aspiranteError.value = 'Escribe nombres y apellidos.'
      return
    }
    if (dpi.length !== 13) {
      aspiranteError.value = 'El DPI debe tener 13 dígitos.'
      return
    }

    guardandoAspirante.value = true
    try {
      const res = await personalService.preAlta({
        nombres: aspirante.nombres.trim(),
        apellidos: aspirante.apellidos.trim(),
        dpi,
        telefono: aspirante.telefono.trim(),
        tallas: { ...aspirante.tallas },
      })
      const creado = res?.data || res
      const opcion = mapPersonal([{ ...creado, estado: 'pre_alta' }])[0]
      personalOpts.value = [opcion, ...personalOpts.value.filter(p => p.id !== opcion.id)]
      form.personal_id = opcion.id
      dialogAspirante.value = false
      snackbar.color = 'success'
      snackbar.text = 'Aspirante creado. Ya quedó como usuario final para la entrega.'
      snackbar.show = true
    } catch (error) {
      const errores = error.response?.data?.errors
      const dpiMsg = errores?.dpi?.[0]
      aspiranteError.value = dpiMsg
        ? 'Ese DPI ya está registrado. Búscalo en usuario final; si es pre-alta, sale como Aspirante.'
        : (error.response?.data?.message || 'No se pudo crear el aspirante.')
    } finally {
      guardandoAspirante.value = false
    }
  }

  function resumenPrendas (registro) {
    return (registro.prendas || []).map(prenda => {
      const nombre = prenda.nombre || prenda.clave
      const talla = prenda.talla ? ` ${prenda.talla}` : ''
      return prenda.devuelve ? `${nombre}${talla}` : `No devuelve ${nombre}`
    }).join(', ')
  }

  function onOpcionesEntregas ({ page, itemsPerPage }) {
    pagina.value = page
    porPagina.value = itemsPerPage
    cargar()
  }

  function onOpcionesDevoluciones ({ page, itemsPerPage }) {
    paginaDev.value = page
    porPaginaDev.value = itemsPerPage
    cargarDevoluciones()
  }

  function buscarLista () {
    if (pestana.value === 'devoluciones') {
      if (paginaDev.value === 1) cargarDevoluciones()
      else paginaDev.value = 1
      return
    }
    if (pagina.value === 1) cargar()
    else pagina.value = 1
  }

  async function cargar () {
    loading.value = true
    try {
      const params = { per_page: porPagina.value, page: pagina.value }
      const term = buscarEntrega.value.trim()
      if (term) params.buscar = term
      const res = await bodegaService.getEntregas(params)
      const paginaDatos = res.data || {}
      items.value = paginaDatos.data || []
      totalEntregas.value = paginaDatos.total || items.value.length
    } finally {
      loading.value = false
    }
  }

  async function cargarDevoluciones () {
    loadingDevoluciones.value = true
    try {
      const params = { per_page: porPaginaDev.value, page: paginaDev.value }
      const term = buscarEntrega.value.trim()
      if (term) params.buscar = term
      const res = await bodegaService.getDevolucionesUniforme(params)
      const paginaDatos = res.data || {}
      devoluciones.value = paginaDatos.data || []
      totalDevoluciones.value = paginaDatos.total || devoluciones.value.length
    } finally {
      loadingDevoluciones.value = false
    }
  }

  let searchPersonalTimer = null
  function buscarPersonal (q) {
    clearTimeout(searchPersonalTimer)
    searchPersonalTimer = setTimeout(async () => {
      const term = (q || '').trim()
      if (term.length > 0 && term.length < 2) return
      loadingPersonal.value = true
      try {
        const params = {
          per_page: 25,
          sort_by: 'apellidos',
          sort_order: 'asc',
          directorio: 1,
          incluye_pre_alta: 1,
        }
        if (term) params.buscar = term
        const res = await personalService.getAll(params)
        personalOpts.value = mapPersonal(res?.data || [])
      } finally {
        loadingPersonal.value = false
      }
    }, 300)
  }

  let searchAdminTimer = null
  function buscarEntregadoPor (q) {
    clearTimeout(searchAdminTimer)
    searchAdminTimer = setTimeout(async () => {
      const term = (q || '').trim()
      if (term.length > 0 && term.length < 2) return
      loadingAdmin.value = true
      try {
        const params = {
          per_page: 200,
          estado: 'activo',
          sort_by: 'apellidos',
          sort_order: 'asc',
          directorio: 1,
          entregado_por: 1,
        }
        if (term) params.buscar = term
        const res = await personalService.getAll(params)
        adminOpts.value = mapEntregadores(res?.data || [])
      } finally {
        loadingAdmin.value = false
      }
    }, 300)
  }

  function paramsProductos (search = '') {
    const params = { per_page: 80 }
    if (search) params.search = search
    if (form.tipo === 'kit') params.para_kit = 1
    return params
  }

  function listaDeProductos (res) {
    const payload = res?.data
    if (Array.isArray(payload)) return payload
    if (Array.isArray(payload?.data)) return payload.data
    return []
  }

  async function cargarProductosOpts (search = '') {
    loadingProductos.value = true
    try {
      const res = await bodegaService.getProductos(paramsProductos(search))
      let lista = listaDeProductos(res)
      if (draft.producto_id && !lista.some(p => p.id === draft.producto_id)) {
        const actual = productosOpts.value.find(p => p.id === draft.producto_id)
        if (actual) lista = [actual, ...lista]
      }
      productosOpts.value = lista
    } finally {
      loadingProductos.value = false
    }
  }

  let searchProductoTimer = null
  function buscarProducto (q) {
    const term = (q || '').trim()
    if (draft.producto_id) {
      const selected = productosOpts.value.find(p => p.id === draft.producto_id)
      const label = selected ? productoLabel(selected) : ''
      if (!term || term === label || term === (selected?.nombre || '')) return
    }
    clearTimeout(searchProductoTimer)
    searchProductoTimer = setTimeout(() => {
      cargarProductosOpts(term)
    }, 300)
  }

  function limpiarBusquedaProducto () {
    draft.producto_id = null
    draft.variante_id = null
    draft.nombre = ''
    draftVariantes.value = []
    cargarProductosOpts('')
  }

  async function onDraftProducto (id) {
    draft.variante_id = null
    draftVariantes.value = []
    draft.nombre = ''
    if (!id) return
    const prod = productosOpts.value.find(p => p.id === id)
    draft.nombre = prod?.nombre || ''
    const res = await bodegaService.getProducto(id)
    const full = res.data?.producto || res.data
    draft.nombre = full?.nombre || draft.nombre
    draftVariantes.value = (full?.variantes || []).map(v => ({
      ...v,
      etiqueta: `${v.etiqueta} (stock ${v.existencia})`,
    }))
    if (draftVariantes.value.length === 1) {
      draft.variante_id = draftVariantes.value[0].id
    }
  }

  watch(() => draft.variante_id, id => {
    if (!id) return
    const variante = draftVariantes.value.find(v => v.id === id)
    if (variante) {
      draft.precio_unitario = precioSugerido(variante)
    }
  })

  function onItemVariante (row) {
    const variante = (row.variantes || []).find(v => v.id === row.variante_id)
    if (!variante) return
    row.etiqueta = variante.etiqueta?.replace(/\s*\(stock.*\)$/, '') || variante.etiqueta
    row.existencia = variante.existencia
    row.precio_unitario = precioSugerido(variante)
  }

  async function aplicarCombo (id) {
    if (!id) return
    let kit = kits.value.find(k => k.id === id)
    if (!kit?.items?.length) {
      const res = await bodegaService.getKit(id)
      kit = res.data
    }
    form.items = []
    for (const item of kit.items || []) {
      const prod = item.producto
      if (!prod) continue
      const variantes = (prod.variantes || []).map(v => ({
        ...v,
        etiqueta: `${v.etiqueta} (stock ${v.existencia})`,
      }))
      const unica = variantes.length === 1 ? variantes[0] : null
      const precioItem = Number(item.precio)
      const precioLinea = precioItem > 0
        ? precioItem
        : (unica ? precioSugerido(unica) : Number(prod.precio_venta || 0))
      form.items.push({
        producto_id: prod.id,
        variante_id: unica?.id || null,
        cantidad: item.cantidad || 1,
        precio_unitario: precioLinea,
        nombre: productoLabel(prod),
        etiqueta: unica ? unica.etiqueta : 'Elegir talla / condición',
        existencia: unica?.existencia || 0,
        variantes,
        fromCombo: true,
      })
    }
  }

  function buildItemFromDraft (requirePrice) {
    itemError.value = ''
    const variante = draftVariantes.value.find(v => v.id === draft.variante_id)
    if (!draft.variante_id || !variante) {
      itemError.value = 'Selecciona producto y variante.'
      return null
    }
    const cantidad = Number(draft.cantidad) || 0
    if (cantidad < 1) {
      itemError.value = 'La cantidad debe ser al menos 1.'
      return null
    }
    if (cantidad > Number(variante.existencia || 0)) {
      itemError.value = `Stock insuficiente. Disponible: ${variante.existencia}.`
      return null
    }
    if (requirePrice && Number(draft.precio_unitario) <= 0) {
      itemError.value = 'Indica el monto a cobrar.'
      return null
    }
    return {
      variante_id: draft.variante_id,
      cantidad,
      precio_unitario: requirePrice ? Number(draft.precio_unitario) : 0,
      nombre: draft.nombre || 'Producto',
      etiqueta: variante.etiqueta?.replace(/\s*\(stock.*\)$/, '') || variante.etiqueta,
      existencia: variante.existencia,
    }
  }

  async function togglePrenda (prenda, marcado) {
    if (!marcado) {
      prendasMarcadas.value = prendasMarcadas.value.filter(k => k !== prenda.key)
      form.items = form.items.filter(i => i.prendaKey !== prenda.key)
      return
    }
    if (prendasMarcadas.value.includes(prenda.key)) return
    try {
      let res = await bodegaService.getProductos({ search: prenda.buscar, para_kit: 1, per_page: 20 })
      let lista = listaDeProductos(res)
      if (!lista.length) {
        res = await bodegaService.getProductos({ search: prenda.buscar, per_page: 20 })
        lista = listaDeProductos(res)
      }
      const conStock = (p) => (p.variantes || []).some(v => Number(v.existencia) > 0)
      const prod = (prenda.prefer && lista.find(p => prenda.prefer.test(p.nombre || '') && conStock(p)))
        || lista.find(conStock)
        || lista[0]
      if (!prod) {
        snackbar.color = 'warning'
        snackbar.text = `No hay "${prenda.label}" en el catálogo. Búscalo abajo o dalo de alta en productos.`
        snackbar.show = true
        return
      }
      const fullRes = await bodegaService.getProducto(prod.id)
      const full = fullRes.data?.producto || fullRes.data
      const variantes = (full?.variantes || prod.variantes || []).map(v => ({
        ...v,
        etiqueta: `${v.etiqueta} (stock ${v.existencia})`,
      }))
      const variante = variantes.find(v => Number(v.existencia) > 0)
      if (!variante) {
        snackbar.color = 'warning'
        snackbar.text = `${prenda.label} no tiene stock.`
        snackbar.show = true
        return
      }
      form.items.push({
        prendaKey: prenda.key,
        producto_id: prod.id,
        variante_id: variante.id,
        cantidad: 1,
        precio_unitario: Number(form.precio_boleta) > 0 ? 0 : precioSugerido(variante),
        nombre: full?.nombre || prod.nombre,
        etiqueta: String(variante.etiqueta || '').replace(/\s*\(stock.*\)$/, ''),
        existencia: variante.existencia,
        variantes,
      })
      prendasMarcadas.value = [...prendasMarcadas.value, prenda.key]
    } catch {
      snackbar.color = 'error'
      snackbar.text = 'No se pudo agregar la prenda.'
      snackbar.show = true
    }
  }

  function agregarItemReposicion () {
    const item = buildItemFromDraft(!!form.cobrar)
    if (!item) return
    const ya = form.items.findIndex(i => i.variante_id === item.variante_id)
    if (ya >= 0) {
      const nuevaCant = form.items[ya].cantidad + item.cantidad
      if (nuevaCant > item.existencia) {
        itemError.value = `Stock insuficiente al acumular. Disponible: ${item.existencia}.`
        return
      }
      form.items[ya].cantidad = nuevaCant
      if (form.cobrar) form.items[ya].precio_unitario = item.precio_unitario
    } else {
      form.items.push(item)
    }
    limpiarBusquedaProducto()
    draft.cantidad = 1
    draft.precio_unitario = 0
  }

  function agregarItemSimple () {
    const item = buildItemFromDraft(false)
    if (!item) return
    const ya = form.items.findIndex(i => i.variante_id === item.variante_id)
    if (ya >= 0) {
      const nuevaCant = form.items[ya].cantidad + item.cantidad
      if (nuevaCant > item.existencia) {
        itemError.value = `Stock insuficiente al acumular. Disponible: ${item.existencia}.`
        return
      }
      form.items[ya].cantidad = nuevaCant
    } else {
      form.items.push(item)
    }
    limpiarBusquedaProducto()
    draft.cantidad = 1
  }

  function agregarItemKit () {
    const exigePrecio = !!form.a_cuotas && !(Number(form.precio_boleta) > 0)
    const item = buildItemFromDraft(exigePrecio)
    if (!item) return
    const ya = form.items.findIndex(i => i.variante_id === item.variante_id)
    if (ya >= 0) {
      const nuevaCant = form.items[ya].cantidad + item.cantidad
      if (nuevaCant > item.existencia) {
        itemError.value = `Stock insuficiente al acumular. Disponible: ${item.existencia}.`
        return
      }
      form.items[ya].cantidad = nuevaCant
    } else {
      form.items.push(item)
    }
    limpiarBusquedaProducto()
    draft.cantidad = 1
    draft.precio_unitario = 0
  }

  function quitarItem (idx) {
    const quitado = form.items[idx]
    form.items.splice(idx, 1)
    if (quitado?.prendaKey) {
      prendasMarcadas.value = prendasMarcadas.value.filter(k => k !== quitado.prendaKey)
    }
  }

  async function abrirDialog (tipo) {
    form.tipo = tipo
    form.personal_id = null
    form.personal_operaciones_id = null
    form.via_operaciones = false
    form.cambio_por_dano = false
    form.fecha_entrega = localDate()
    form.motivo_reposicion = null
    form.cobrar = tipo === 'kit'
    form.a_cuotas = true
    form.observaciones = ''
    form.precio_boleta = ''
    form.items = []
    form.cuotas_totales = tipo === 'reposicion' ? 2 : 10
    form.fecha_inicio_descuento = localDate()
    form.descripcion_descuento = ''
    draft.producto_id = null
    draft.variante_id = null
    draft.cantidad = 1
    draft.precio_unitario = 0
    draft.nombre = ''
    draftVariantes.value = []
    kitId.value = null
    prendasMarcadas.value = []
    itemError.value = ''

    dialogKit.value = tipo === 'kit'
    dialogReposicion.value = tipo === 'reposicion'
    dialogSimple.value = tipo === 'simple'

    loadingPersonal.value = true
    loadingAdmin.value = true
    try {
      const [pers, admins, kitsRes] = await Promise.all([
        personalService.getAll({
          per_page: 30,
          sort_by: 'apellidos',
          sort_order: 'asc',
          directorio: 1,
          incluye_pre_alta: 1,
        }),
        personalService.getAll({
          per_page: 200,
          estado: 'activo',
          sort_by: 'apellidos',
          sort_order: 'asc',
          directorio: 1,
          entregado_por: 1,
        }),
        bodegaService.getKits(),
        cargarProductosOpts(),
      ])
      personalOpts.value = mapPersonal(pers?.data || [])
      adminOpts.value = mapEntregadores(admins?.data || [])
      kits.value = kitsRes?.data || []
    } finally {
      loadingPersonal.value = false
      loadingAdmin.value = false
    }
  }

  async function guardar () {
    itemError.value = ''

    if (form.tipo === 'kit') {
      if (!puedeGuardarKit.value) return
      form.cobrar = !!form.a_cuotas
    } else if (form.tipo === 'reposicion') {
      if (!puedeGuardarReposicion.value) return
      if (draft.variante_id) {
        const item = buildItemFromDraft(!!form.cobrar)
        if (!item) return
        const ya = form.items.findIndex(i => i.variante_id === item.variante_id)
        if (ya >= 0) form.items[ya].cantidad += item.cantidad
        else form.items.push(item)
      }
      if (!form.items.length) return
    } else {
      if (!puedeGuardarSimple.value) return
      form.cobrar = false
      if (draft.variante_id) {
        const item = buildItemFromDraft(false)
        if (!item) return
        const ya = form.items.findIndex(i => i.variante_id === item.variante_id)
        if (ya >= 0) form.items[ya].cantidad += item.cantidad
        else form.items.push(item)
      }
      if (!form.items.length) return
    }

    for (const it of form.items) {
      if (it.cantidad > it.existencia) {
        snackbar.text = `Stock insuficiente en ${it.nombre}. Disponible: ${it.existencia}.`
        snackbar.color = 'error'
        snackbar.show = true
        return
      }
    }

    saving.value = true
    try {
      const payload = {
        personal_id: form.personal_id,
        personal_operaciones_id: form.via_operaciones ? form.personal_operaciones_id : null,
        tipo: form.tipo,
        cobrar: form.cobrar,
        motivo_reposicion: form.tipo === 'reposicion' ? form.motivo_reposicion : null,
        cambio_por_dano: form.tipo === 'reposicion' && form.cambio_por_dano,
        variante_entrada_dano_id: form.tipo === 'reposicion' && form.cambio_por_dano
          ? (form.items[0]?.variante_id || null)
          : null,
        cantidad_entrada_dano: 1,
        observaciones: form.observaciones || null,
        precio_boleta: (() => {
          const manual = form.precio_boleta === '' || form.precio_boleta === null ? null : Number(form.precio_boleta)
          if (manual > 0) return manual
          if (form.tipo === 'kit' && montoTotal.value > 0) return montoTotal.value
          return null
        })(),
        fecha_entrega: form.fecha_entrega,
        items: form.items.map(it => ({
          variante_id: it.variante_id,
          cantidad: it.cantidad,
          precio_unitario: form.cobrar ? Number(it.precio_unitario) : 0,
        })),
      }
      if (form.cobrar && (form.tipo !== 'kit' || form.a_cuotas)) {
        payload.descuento = {
          cuotas_totales: Number(form.cuotas_totales),
          fecha_inicio: form.fecha_inicio_descuento || form.fecha_entrega,
          descripcion: form.descripcion_descuento || undefined,
        }
      }

      const res = await bodegaService.crearEntrega(payload)
      dialogKit.value = false
      dialogReposicion.value = false
      dialogSimple.value = false
      await cargar()
      const boleta = res.data?.numero_boleta
      snackbar.color = 'success'
      snackbar.text = form.cobrar && res.grupo_uniforme
        ? `Registrado. Boleta ${boleta || ''}. Descuento en ${form.cuotas_totales} cuotas creado.`
        : form.tipo === 'kit' && !form.a_cuotas
          ? `Kit registrado${boleta ? ' · boleta ' + boleta : ''} sin descuento en planilla.`
          : `Entrega registrada${boleta ? ' · boleta ' + boleta : ''}.`
      snackbar.show = true
      if (res.data?.id) {
        abrirVistaPreviaBoleta(res.data)
      }
    } catch (e) {
      snackbar.color = 'error'
      snackbar.text = e.apiMessage || 'No se pudo registrar la entrega'
      snackbar.show = true
    } finally {
      saving.value = false
    }
  }

  function revocarPreview () {
    if (previewUrl.value) {
      URL.revokeObjectURL(previewUrl.value)
      previewUrl.value = ''
    }
  }

  function cerrarVistaPrevia () {
    dialogBoleta.value = false
    revocarPreview()
  }

  function onCerrarVistaPrevia (abierto) {
    if (!abierto) revocarPreview()
  }

  async function abrirVistaPreviaBoleta (item) {
    if (!item?.id) return
    previewNumero.value = item.numero_boleta || String(item.id)
    dialogBoleta.value = true
    loadingBoleta.value = true
    revocarPreview()
    try {
      const control = item.devuelta_at ? 'entrada' : 'salida'
      const response = await bodegaService.downloadBoleta(item.id, { control })
      const blob = new Blob([response.data], { type: 'application/pdf' })
      previewUrl.value = URL.createObjectURL(blob)
    } catch (e) {
      dialogBoleta.value = false
      snackbar.color = 'error'
      snackbar.text = e.apiMessage || 'No se pudo generar la boleta'
      snackbar.show = true
    } finally {
      loadingBoleta.value = false
    }
  }

  function descargarBoletaPreview () {
    if (!previewUrl.value) return
    const link = document.createElement('a')
    link.href = previewUrl.value
    link.download = `BOLETA-BODEGA-${previewNumero.value}.pdf`
    link.click()
  }

  function imprimirBoletaPreview () {
    if (!previewUrl.value) return
    window.open(previewUrl.value, '_blank', 'noopener')
  }

  function estadoEntrega (item) {
    if (item.grupo_descuento_faltante) return 'Cerrado · descuento'
    return item.devuelta_at || !item.pendiente_devolucion ? 'Devuelto' : 'En poder'
  }

  function abrirDevolucion (item) {
    entregaDevolucion.value = item
    dialogDevolucion.value = true
  }

  async function onDevolucionOk (res) {
    snackbar.color = 'success'
    snackbar.text = res?.message || 'Devolución registrada.'
    snackbar.show = true
    await cargar()
    const entrega = res?.data
    if (entrega?.id) await abrirVistaPreviaBoleta(entrega)
  }

  function onDevolucionError (msg) {
    snackbar.color = 'error'
    snackbar.text = msg
    snackbar.show = true
  }

  let searchDevolucionTimer = null
  function buscarPersonaDevolucion (q) {
    clearTimeout(searchDevolucionTimer)
    searchDevolucionTimer = setTimeout(async () => {
      const term = (q || '').trim()
      if (term.length > 0 && term.length < 2) return
      loadingDevolucionPersonal.value = true
      try {
        const params = {
          per_page: 25,
          sort_by: 'apellidos',
          sort_order: 'asc',
          directorio: 1,
          incluye_pre_alta: 1,
        }
        if (term) params.buscar = term
        const res = await personalService.getAll(params)
        devolucionPersonalOpts.value = mapPersonal(res?.data || [])
      } finally {
        loadingDevolucionPersonal.value = false
      }
    }, 300)
  }

  async function abrirBoletaDevolucionUniforme (registro) {
    if (!registro?.id) return
    previewNumero.value = 'D' + String(registro.id).padStart(6, '0')
    dialogBoleta.value = true
    loadingBoleta.value = true
    revocarPreview()
    try {
      const response = await bodegaService.downloadBoletaDevolucionUniforme(registro.id)
      const blob = new Blob([response.data], { type: 'application/pdf' })
      previewUrl.value = URL.createObjectURL(blob)
    } catch (e) {
      dialogBoleta.value = false
      snackbar.color = 'error'
      snackbar.text = e.apiMessage || 'No se pudo generar la boleta'
      snackbar.show = true
    } finally {
      loadingBoleta.value = false
    }
  }

  function abrirDevolucionUniforme () {
    devolucionLibre.persona = null
    devolucionLibre.fecha = localDate()
    devolucionLibre.observaciones = ''
    devolucionLibre.prendas = prendasDevolucionBase()
    dialogDevolucionLibre.value = true
    buscarPersonaDevolucion('')
  }

  async function guardarDevolucionUniforme () {
    const persona = devolucionLibre.persona
    const nombre = typeof persona === 'string'
      ? persona.trim()
      : (persona?.nombre_completo || '').replace(/ — Aspirante$/, '').trim()
    if (!nombre) {
      snackbar.color = 'warning'
      snackbar.text = 'Escribe el nombre de quien devuelve.'
      snackbar.show = true
      return
    }
    if (!devolucionLibre.prendas.some(p => p.devuelve)) {
      snackbar.color = 'warning'
      snackbar.text = 'Marca al menos una prenda que sí devuelve.'
      snackbar.show = true
      return
    }
    guardandoDevolucionLibre.value = true
    try {
      const res = await bodegaService.registrarDevolucionUniforme({
        personal_id: typeof persona === 'object' ? persona?.id || null : null,
        nombre,
        fecha: devolucionLibre.fecha,
        observaciones: devolucionLibre.observaciones || null,
        prendas: devolucionLibre.prendas.map(p => ({
          clave: p.clave,
          nombre: p.nombre,
          devuelve: !!p.devuelve,
          talla: p.usaTalla ? (p.talla || null) : null,
        })),
      })
      dialogDevolucionLibre.value = false
      pestana.value = 'devoluciones'
      if (paginaDev.value === 1) await cargarDevoluciones()
      else paginaDev.value = 1
      snackbar.color = 'success'
      snackbar.text = 'Devolución registrada. Se abre la boleta.'
      snackbar.show = true
      const registro = res?.data
      if (registro?.id) await abrirBoletaDevolucionUniforme(registro)
    } catch (error) {
      snackbar.color = 'error'
      snackbar.text = error.apiMessage || error.response?.data?.message || 'No se pudo registrar la devolución'
      snackbar.show = true
    } finally {
      guardandoDevolucionLibre.value = false
    }
  }

  onUnmounted(revocarPreview)
</script>

<style scoped>
.boleta-preview {
  width: 100%;
  height: min(78vh, 820px);
  border: 0;
  background: #fff;
}
</style>
