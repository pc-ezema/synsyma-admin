<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue'
import { AlertCircle, ExternalLink, Loader2, Pencil, Plus, PlayCircle, Trash2 } from 'lucide-vue-next'
import { api } from '@/lib/api'
import { parseError } from '@/lib/errors'
import { confirm } from '@/composables/useConfirm'
import { toast } from '@/composables/useToast'
import { useAuthStore } from '@/stores/auth'
import Modal from '@/components/ui/Modal.vue'

interface Training { id: string; title: string; description: string | null; youtube_url: string; youtube_id: string; thumbnail: string; sort_order: number; is_active: boolean }

const auth = useAuthStore()
const canManage = computed(() => auth.can('trainings.manage'))
const rows = ref<Training[]>([])
const loading = ref(true)
const error = ref('')

async function load() {
  loading.value = true; error.value = ''
  try { rows.value = (await api.get<{ data: Training[] }>('/admin/trainings')).data.data }
  catch (e) { error.value = parseError(e, "Couldn't load the trainings.").message } finally { loading.value = false }
}
onMounted(load)

/** Same rule as the server: a normal YouTube video link, and nothing else. */
function youtubeId(raw: string): string | null {
  let u: URL
  try { u = new URL(raw.trim()) } catch { return null }
  if (!/^https?:$/.test(u.protocol)) return null
  const host = u.hostname.toLowerCase()
  if (!['youtube.com', 'www.youtube.com', 'm.youtube.com', 'music.youtube.com', 'youtu.be', 'www.youtu.be', 'youtube-nocookie.com', 'www.youtube-nocookie.com'].includes(host)) return null
  let id: string | null = null
  if (host.endsWith('youtu.be')) id = u.pathname.replace(/^\/|\/$/g, '')
  else {
    const m = u.pathname.match(/^\/(embed|shorts|live|v)\/([^/?]+)/)
    if (m) id = m[2] ?? null
    else if (u.pathname === '/watch') id = u.searchParams.get('v')
  }
  return id && /^[A-Za-z0-9_-]{11}$/.test(id) ? id : null
}

// ---- add / edit ----
const form = reactive({ open: false, id: '' as string, title: '', description: '', url: '', active: true, saving: false, errors: {} as Record<string, string>, error: '' })
const previewId = computed(() => youtubeId(form.url))

function openForm(t?: Training) {
  Object.assign(form, { open: true, id: t?.id ?? '', title: t?.title ?? '', description: t?.description ?? '', url: t?.youtube_url ?? '', active: t?.is_active ?? true, saving: false, errors: {}, error: '' })
}

async function save() {
  form.errors = {}; form.error = ''
  if (form.title.trim().length < 2) form.errors.title = 'Enter a title.'
  if (!youtubeId(form.url)) form.errors.youtube_url = 'Paste a YouTube video link, like https://www.youtube.com/watch?v=...'
  if (Object.keys(form.errors).length) return
  const body = { title: form.title.trim(), description: form.description.trim() || null, youtube_url: form.url.trim(), is_active: form.active }
  form.saving = true
  try {
    if (form.id) await api.patch(`/admin/trainings/${form.id}`, body)
    else await api.post('/admin/trainings', body)
    toast.success(form.id ? 'Training updated.' : 'Training added.')
    form.open = false
    await load()
  } catch (e) {
    const err = parseError(e)
    form.errors = err.fields
    if (!Object.keys(err.fields).length) form.error = err.message
  } finally { form.saving = false }
}

async function toggle(t: Training) {
  const next = !t.is_active
  t.is_active = next
  try { await api.patch(`/admin/trainings/${t.id}`, { is_active: next }) }
  catch (e) { t.is_active = !next; toast.error(parseError(e).message) }
}

async function move(t: Training, dir: -1 | 1) {
  const i = rows.value.findIndex((r) => r.id === t.id)
  const other = rows.value[i + dir]
  if (!other) return
  try {
    // swap their positions
    await Promise.all([
      api.patch(`/admin/trainings/${t.id}`, { sort_order: other.sort_order === t.sort_order ? other.sort_order + dir : other.sort_order }),
      api.patch(`/admin/trainings/${other.id}`, { sort_order: t.sort_order }),
    ])
    await load()
  } catch (e) { toast.error(parseError(e).message) }
}

async function remove(t: Training) {
  const yes = await confirm({ title: 'Remove this training?', message: `"${t.title}" will disappear from the website. This cannot be undone.`, confirmText: 'Remove training', tone: 'danger' })
  if (!yes) return
  try { await api.delete(`/admin/trainings/${t.id}`); toast.success('Training removed.'); await load() }
  catch (e) { toast.error(parseError(e).message) }
}
</script>

<template>
  <div>
    <div class="page-head">
      <div><h1>Trainings</h1><p>Training videos for contractors. Add a YouTube link and it shows on the website's Training section.</p></div>
      <button v-if="canManage" type="button" class="btn btn-primary" @click="openForm()"><Plus :size="16" /> Add training</button>
    </div>

    <div class="card">
      <div v-if="loading && !rows.length" class="pad"><span v-for="i in 3" :key="i" class="skeleton" style="height: 72px; margin-bottom: 10px" /></div>
      <div v-else-if="error" class="empty"><AlertCircle :size="28" /><p>{{ error }}</p><button type="button" class="btn btn-ghost" @click="load">Try again</button></div>
      <div v-else-if="!rows.length" class="empty"><PlayCircle :size="30" /><p>No trainings yet. Add a YouTube link to get started.</p></div>

      <ul v-else class="list">
        <li v-for="(t, i) in rows" :key="t.id" :class="{ off: !t.is_active }">
          <img :src="t.thumbnail" alt="" class="thumb" loading="lazy" />
          <div class="info">
            <strong>{{ t.title }} <span v-if="!t.is_active" class="pill grey">Hidden</span></strong>
            <small v-if="t.description">{{ t.description }}</small>
            <a :href="t.youtube_url" target="_blank" rel="noopener noreferrer" class="link"><ExternalLink :size="13" /> Open on YouTube</a>
          </div>
          <div v-if="canManage" class="acts">
            <button type="button" class="icon-btn" aria-label="Move up" :disabled="i === 0" @click="move(t, -1)">↑</button>
            <button type="button" class="icon-btn" aria-label="Move down" :disabled="i === rows.length - 1" @click="move(t, 1)">↓</button>
            <label class="sw" :title="t.is_active ? 'Shown on the website' : 'Hidden from the website'"><input type="checkbox" :checked="t.is_active" @change="toggle(t)" /><span>{{ t.is_active ? 'Shown' : 'Hidden' }}</span></label>
            <button type="button" class="icon-btn" :aria-label="`Edit ${t.title}`" @click="openForm(t)"><Pencil :size="16" /></button>
            <button type="button" class="icon-btn danger" :aria-label="`Remove ${t.title}`" @click="remove(t)"><Trash2 :size="16" /></button>
          </div>
        </li>
      </ul>
    </div>

    <Modal :open="form.open" :title="form.id ? 'Edit training' : 'Add training'" :width="560" @close="form.open = false">
      <form id="training-form" novalidate class="form" @submit.prevent="save">
        <p v-if="form.error" class="alert" role="alert"><AlertCircle :size="16" /> {{ form.error }}</p>
        <div>
          <label class="label" for="tr-title">Title</label>
          <input id="tr-title" v-model="form.title" class="input" :class="{ invalid: form.errors.title }" maxlength="160" />
          <p v-if="form.errors.title" class="err-text">{{ form.errors.title }}</p>
        </div>
        <div>
          <label class="label" for="tr-url">YouTube link</label>
          <input id="tr-url" v-model="form.url" class="input" :class="{ invalid: form.errors.youtube_url }" placeholder="https://www.youtube.com/watch?v=..." maxlength="300" inputmode="url" autocomplete="off" />
          <p v-if="form.errors.youtube_url" class="err-text">{{ form.errors.youtube_url }}</p>
          <p v-else class="hint">Only YouTube links are accepted (watch, youtu.be, shorts or embed).</p>
          <img v-if="previewId" :src="`https://i.ytimg.com/vi/${previewId}/hqdefault.jpg`" alt="Video preview" class="preview" />
        </div>
        <div>
          <label class="label" for="tr-desc">Short description <span class="opt">(optional)</span></label>
          <textarea id="tr-desc" v-model="form.description" class="input ta" rows="3" maxlength="1000" />
        </div>
        <label class="check"><input v-model="form.active" type="checkbox" /> Show on the website</label>
      </form>
      <template #footer>
        <button type="button" class="btn btn-ghost" @click="form.open = false">Cancel</button>
        <button type="submit" form="training-form" class="btn btn-primary" :disabled="form.saving"><Loader2 v-if="form.saving" :size="16" class="spin" /> {{ form.id ? 'Save changes' : 'Add training' }}</button>
      </template>
    </Modal>
  </div>
</template>

<style scoped>
.pad { padding: 16px; }
.list { list-style: none; margin: 0; padding: 0; }
.list li { display: flex; align-items: center; gap: 16px; padding: 14px 18px; border-bottom: 1px solid var(--line); flex-wrap: wrap; }
.list li:last-child { border-bottom: 0; }
.list li.off { opacity: 0.65; }
.thumb { width: 128px; aspect-ratio: 16 / 9; object-fit: cover; border-radius: 10px; background: #e6edf8; flex: none; }
.info { flex: 1 1 240px; min-width: 0; display: grid; gap: 4px; }
.info strong { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.info small { color: var(--text-mute); display: -webkit-box; -webkit-line-clamp: 2; line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.link { display: inline-flex; align-items: center; gap: 5px; font-size: 13px; font-weight: 600; color: var(--blue-ink); text-decoration: none; }
.link:hover { text-decoration: underline; }
.acts { display: flex; align-items: center; gap: 6px; margin-left: auto; }
.sw { display: inline-flex; align-items: center; gap: 6px; font-size: 13.5px; font-weight: 600; color: var(--text-dim); cursor: pointer; margin: 0 6px; }
.danger { color: var(--danger); }
.form { display: grid; gap: 16px; }
.preview { display: block; width: 220px; aspect-ratio: 16 / 9; object-fit: cover; margin-top: 10px; border-radius: 12px; border: 1px solid var(--line); }
.check { display: flex; align-items: center; gap: 8px; font-weight: 600; }
.opt { font-weight: 500; color: var(--text-mute); }
.ta { height: auto; padding: 12px 14px; resize: vertical; line-height: 1.5; }
.alert { display: flex; gap: 8px; padding: 10px 12px; font-size: 14px; color: #9f1239; background: rgba(217, 45, 74, 0.08); border: 1px solid rgba(217, 45, 74, 0.3); border-radius: 12px; }
.spin { animation: spin 0.9s linear infinite; } @keyframes spin { to { transform: rotate(360deg); } }
@media (max-width: 640px) { .acts { margin-left: 0; width: 100%; } }
</style>