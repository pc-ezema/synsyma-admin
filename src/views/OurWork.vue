<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'
import { AlertCircle, Image as ImageIcon, Loader2, Pencil, Plus, Trash2 } from 'lucide-vue-next'
import { api } from '@/lib/api'
import { parseError } from '@/lib/errors'
import { confirm } from '@/composables/useConfirm'
import { toast } from '@/composables/useToast'
import { useAuthStore } from '@/stores/auth'
import Modal from '@/components/ui/Modal.vue'
import ImagePicker from '@/components/ui/ImagePicker.vue'
import type { OurWork, PageMeta, ServiceItem } from '@/types'

type Side = 'before' | 'after'
const sides: { key: Side; label: string }[] = [{ key: 'before', label: 'Before photo' }, { key: 'after', label: 'After photo' }]

const auth = useAuthStore()
// Uses the banner permissions, so no new permissions are needed.
const canCreate = computed(() => auth.can('banners.create'))
const canUpdate = computed(() => auth.can('banners.update'))
const canDelete = computed(() => auth.can('banners.delete'))

const rows = ref<OurWork[]>([])
const services = ref<ServiceItem[]>([])
const loading = ref(true)
const error = ref('')
const busyId = ref<string | null>(null)

async function load() {
  loading.value = true; error.value = ''
  try { rows.value = (await api.get<{ data: OurWork[] }>('/admin/our-work')).data.data }
  catch (e) { error.value = parseError(e, "Couldn't load the photos.").message } finally { loading.value = false }
}
async function loadServices() {
  try { services.value = (await api.get<{ data: ServiceItem[]; meta: PageMeta }>('/admin/services', { params: { is_active: 1, per_page: 100 } })).data.data } catch { /* the picker stays empty */ }
}
onMounted(() => { load(); loadServices() })

const serviceName = (s: ServiceItem) => (s.tier ? `${s.name} (${s.tier})` : s.name)
function linkText(row: OurWork) {
  if (!row.service_id) return 'Nothing'
  const s = services.value.find((x) => x.id === row.service_id)
  return s ? `Opens ${serviceName(s)}` : 'Opens a service'
}

// ---- add / edit ----
const blank = () => ({
  id: null as string | null, title: '', service_id: '', sort_order: '', is_active: true,
  files: { before: null, after: null } as Record<Side, File | null>,
  urls: { before: null, after: null } as Record<Side, string | null>,
  errors: {} as Record<string, string>, error: '',
})
const form = reactive({ open: false, saving: false, ...blank() })
function openAdd() { Object.assign(form, { open: true, saving: false, ...blank() }) }
function openEdit(row: OurWork) {
  Object.assign(form, {
    ...blank(), open: true, saving: false, id: row.id, title: row.title, service_id: row.service_id ?? '',
    sort_order: String(row.sort_order), is_active: row.is_active, urls: { before: row.before_url, after: row.after_url },
  })
}
function pick(side: Side, file: File | null) { form.files[side] = file; form.errors[side] = '' }
// A pair always needs both photos, so clearing one only drops the new choice or asks for a replacement.
function clear(side: Side) { form.files[side] = null; form.urls[side] = null }

async function save() {
  form.errors = {}; form.error = ''
  const e = form.errors
  if (form.title.trim().length < 2) e.title = 'Enter a title of at least 2 characters.'
  for (const s of sides) if (!form.files[s.key] && !form.urls[s.key]) e[s.key] = 'Choose a photo.'
  if (form.sort_order !== '' && !/^\d{1,5}$/.test(form.sort_order.trim())) e.sort_order = 'Use a whole number.'
  if (Object.keys(e).length) return

  form.saving = true
  const isNew = !form.id
  let id = form.id
  try {
    const body: Record<string, unknown> = { title: form.title.trim(), service_id: form.service_id || null, is_active: form.is_active }
    if (form.sort_order !== '') body.sort_order = Number(form.sort_order)
    if (id) await api.patch(`/admin/our-work/${id}`, body)
    else id = (await api.post<{ data: OurWork }>('/admin/our-work', body)).data.data.id
  } catch (err) {
    const pe = parseError(err); form.errors = pe.fields
    if (!Object.keys(pe.fields).length) form.error = pe.message
    form.saving = false; return
  }
  // Photos go up after the entry is saved. If one fails, keep the form open so it can be retried.
  form.id = id
  for (const s of sides) {
    const file = form.files[s.key]
    if (!file) continue
    try {
      const fd = new FormData(); fd.append('image', file)
      await api.post(`/admin/our-work/${id}/${s.key}`, fd)
    } catch (err) {
      form.error = `The details were saved, but the ${s.key} photo failed: ${parseError(err).message}`
      form.saving = false; await load(); return
    }
  }
  toast.success(isNew ? 'Photos added.' : 'Photos saved.'); form.open = false; form.saving = false; await load()
}

async function setActive(row: OurWork, active: boolean) {
  const yes = await confirm({
    title: active ? 'Show these photos?' : 'Hide these photos?',
    message: active ? 'They will appear on the app home screen.' : 'Customers will no longer see them.',
    confirmText: active ? 'Show' : 'Hide', tone: active ? 'primary' : 'danger',
  })
  if (!yes) return
  busyId.value = row.id
  try { await api.patch(`/admin/our-work/${row.id}`, { is_active: active }); row.is_active = active; toast.success(active ? 'Photos are live.' : 'Photos hidden.') }
  catch (err) { toast.error(parseError(err).message) } finally { busyId.value = null }
}
async function remove(row: OurWork) {
  const yes = await confirm({ title: `Remove “${row.title}”?`, message: 'Both photos are removed. This cannot be undone.', confirmText: 'Remove', tone: 'danger' })
  if (!yes) return
  busyId.value = row.id
  try { await api.delete(`/admin/our-work/${row.id}`); toast.success('Photos removed.'); await load() }
  catch (err) { toast.error(parseError(err).message) } finally { busyId.value = null }
}
</script>

<template>
  <div>
    <div class="page-head">
      <div><h1>Our Work</h1><p>Before and after photos of finished jobs, shown on the app home screen. Lower order numbers show first.</p></div>
      <button v-if="canCreate" type="button" class="btn btn-primary" @click="openAdd"><Plus :size="18" /> New pair</button>
    </div>

    <div class="card">
      <div v-if="loading && !rows.length" class="pad"><span v-for="i in 3" :key="i" class="skeleton" style="height: 64px; margin-bottom: 10px" /></div>
      <div v-else-if="error" class="empty"><AlertCircle :size="28" /><p>{{ error }}</p><button type="button" class="btn btn-ghost" @click="load">Try again</button></div>
      <div v-else-if="!rows.length" class="empty"><ImageIcon :size="30" /><p>No photos yet.</p><button v-if="canCreate" type="button" class="btn btn-primary" @click="openAdd"><Plus :size="18" /> New pair</button></div>
      <div v-else class="table-wrap">
        <table class="tbl">
          <thead><tr><th>Job</th><th>Tap does</th><th>Order</th><th>Live</th><th><span class="sr-only">Actions</span></th></tr></thead>
          <tbody>
            <tr v-for="row in rows" :key="row.id">
              <td>
                <div class="cell">
                  <span v-for="s in sides" :key="s.key" class="thumb">
                    <img v-if="row[`${s.key}_url`]" :src="row[`${s.key}_url`] || undefined" :alt="s.label" class="mini" />
                    <span v-else class="mini ph" aria-hidden="true" />
                  </span>
                  <strong>{{ row.title }}</strong>
                </div>
              </td>
              <td>{{ linkText(row) }}</td>
              <td class="muted">{{ row.sort_order }}</td>
              <td><button type="button" class="switch" role="switch" :aria-checked="row.is_active" :aria-label="`${row.is_active ? 'Hide' : 'Show'} ${row.title}`" :disabled="!canUpdate || busyId === row.id" @click="setActive(row, !row.is_active)" /></td>
              <td>
                <div class="acts">
                  <button v-if="canUpdate" type="button" class="icon-btn" :aria-label="`Edit ${row.title}`" @click="openEdit(row)"><Pencil :size="16" /></button>
                  <button v-if="canDelete" type="button" class="icon-btn danger" :aria-label="`Remove ${row.title}`" :disabled="busyId === row.id" @click="remove(row)"><Loader2 v-if="busyId === row.id" :size="16" class="spin" /><Trash2 v-else :size="16" /></button>
                </div>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <Modal :open="form.open" :title="form.id ? 'Edit pair' : 'New pair'" :width="540" @close="form.open = false">
      <form id="ba-form" class="form" novalidate @submit.prevent="save">
        <p v-if="form.error" class="alert" role="alert"><AlertCircle :size="16" /> {{ form.error }}</p>
        <div class="grid2">
          <div v-for="s in sides" :key="s.key">
            <span class="label">{{ s.label }}</span>
            <ImagePicker :current="form.urls[s.key]" :file="form.files[s.key]" :removed="false" :error="form.errors[s.key]" @pick="(f) => pick(s.key, f)" @clear="() => clear(s.key)" @invalid="(m) => (form.errors[s.key] = m)" />
          </div>
        </div>
        <div><label class="label" for="ba-title">Title</label><input id="ba-title" v-model="form.title" class="input" :class="{ invalid: form.errors.title }" maxlength="80" placeholder="Kitchen deep clean" autocomplete="off" /><p v-if="form.errors.title" class="err-text">{{ form.errors.title }}</p></div>
        <div><label class="label" for="ba-service">Service to open <span class="opt-note">(optional)</span></label><select id="ba-service" v-model="form.service_id" class="input sel"><option value="">Nothing</option><option v-for="s in services" :key="s.id" :value="s.id">{{ serviceName(s) }}</option></select></div>
        <div v-if="form.id"><label class="label" for="ba-order">Display order</label><input id="ba-order" v-model="form.sort_order" class="input" :class="{ invalid: form.errors.sort_order }" inputmode="numeric" /><p v-if="form.errors.sort_order" class="err-text">{{ form.errors.sort_order }}</p></div>
        <label class="row"><button type="button" class="switch" role="switch" :aria-checked="form.is_active" aria-label="Show in the app" @click="form.is_active = !form.is_active" /><span>Show in the app</span></label>
      </form>
      <template #footer>
        <button type="button" class="btn btn-ghost" @click="form.open = false">Cancel</button>
        <button type="submit" form="ba-form" class="btn btn-primary" :disabled="form.saving"><Loader2 v-if="form.saving" :size="16" class="spin" /> {{ form.id ? 'Save changes' : 'Add pair' }}</button>
      </template>
    </Modal>
  </div>
</template>

<style scoped>
.pad { padding: 16px; }
.cell { display: flex; align-items: center; gap: 8px; }
.thumb { display: contents; }
.mini { width: 56px; height: 44px; border-radius: 8px; object-fit: cover; flex: none; background: var(--surface-2, #eef2f9); }
.mini.ph { display: inline-block; }
.muted { color: var(--text-mute); font-size: 14px; }
.acts { display: flex; align-items: center; justify-content: flex-end; gap: 8px; } .danger { color: var(--danger); }
.form { display: grid; gap: 16px; } .opt-note { font-weight: 500; color: var(--text-mute); }
.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; } @media (max-width: 520px) { .grid2 { grid-template-columns: 1fr; } }
.sel { width: 100%; }
.row { display: flex; align-items: center; gap: 12px; cursor: pointer; font-weight: 600; }
.alert { display: flex; gap: 8px; padding: 10px 12px; font-size: 14px; color: #9f1239; background: rgba(217, 45, 74, 0.08); border: 1px solid rgba(217, 45, 74, 0.3); border-radius: 12px; }
.spin { animation: spin 0.9s linear infinite; } @keyframes spin { to { transform: rotate(360deg); } }
</style>