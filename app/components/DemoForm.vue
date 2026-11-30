<script setup lang="ts">
import { PhCheckCircle, PhCircleNotch, PhPaperPlaneTilt, PhWarningCircle } from '@phosphor-icons/vue'
import { bySlug, company, services } from '~/data/site'

const FORM_NAME = 'demo-request'
const TIMEOUT_MS = 15000
const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/

type Field = 'name' | 'email' | 'company' | 'phone' | 'topic' | 'message'

const route = useRoute()
const runtimeConfig = useRuntimeConfig()
const endpoint = computed(() => String(runtimeConfig.public.leadsEndpoint || '').trim())
const formKey = computed(() => String(runtimeConfig.public.leadsFormKey || '').trim())
const pick = () => {
  const t = String(route.query.topic ?? '')
  return bySlug[t] ? t : 'full-package'
}

const form = reactive<Record<Field, string>>({
  name: '',
  email: '',
  company: '',
  phone: '',
  topic: pick(),
  message: '',
})
const honeypot = ref('')
const errors = reactive<Partial<Record<Field, string>>>({})
const status = ref<'idle' | 'sending' | 'sent' | 'error'>('idle')
const note = ref('')
const submitted = ref<{ name: string; email: string; topic: string } | null>(null)
const doneHeading = useTemplateRef<HTMLHeadingElement>('doneHeading')

onMounted(() => (form.topic = pick()))
watch(() => route.query.topic, () => (form.topic = pick()))

const clearFields = () => {
  form.name = ''
  form.email = ''
  form.company = ''
  form.phone = ''
  form.topic = pick()
  form.message = ''
  honeypot.value = ''
  for (const k of Object.keys(errors) as Field[]) errors[k] = undefined
}

const resetForm = () => {
  clearFields()
  submitted.value = null
  note.value = ''
  status.value = 'idle'
}

const validate = () => {
  const name = form.name.trim()
  const msg = form.message.trim()
  errors.name = name.length < 2 ? 'Enter your full name.' : name.length > 100 ? 'Use 100 characters or fewer.' : undefined
  errors.email = EMAIL_RE.test(form.email.trim()) ? undefined : 'Enter a valid email address.'
  errors.company = form.company.trim().length > 120 ? 'Use 120 characters or fewer.' : undefined
  errors.phone = form.phone && !/^\+?[\d\s()-]{6,20}$/.test(form.phone.trim()) ? 'Enter a valid phone number.' : undefined
  errors.message = msg.length < 10 ? 'Tell us a little more (10 characters minimum).' : msg.length > 2000 ? 'Use 2000 characters or fewer.' : undefined
  return !Object.values(errors).some(Boolean)
}

const submit = async () => {
  if (status.value === 'sending') return
  note.value = ''
  if (!validate()) {
    const first = (['name', 'email', 'company', 'phone', 'message'] as Field[]).find((k) => errors[k])
    if (first) document.getElementById(`f-${first}`)?.focus()
    return
  }

  const senderName = form.name.trim()
  const senderEmail = form.email.trim()
  const topic = form.topic === 'full-package' ? 'Full package' : bySlug[form.topic]?.label ?? 'General'

  if (honeypot.value.trim()) {
    submitted.value = { name: senderName, email: senderEmail, topic }
    clearFields()
    status.value = 'sent'
    await nextTick()
    doneHeading.value?.focus()
    return
  }
  if (!endpoint.value || !formKey.value) {
    status.value = 'error'
    note.value = `The form is not available right now. Email us at ${company.email}.`
    return
  }
  status.value = 'sending'
  try {
    const payload: Record<string, string> = {
      _form_name: FORM_NAME,
      name: senderName,
      email: senderEmail,
      topic,
      subject: `Demo request: ${topic}`,
      message: form.message.trim(),
    }
    if (form.company.trim()) payload.company = form.company.trim()
    if (form.phone.trim()) payload.phone = form.phone.trim()

    const res = await fetch(endpoint.value, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Accept: 'application/json',
        'X-Form-Key': formKey.value,
      },
      body: JSON.stringify(payload),
      signal: AbortSignal.timeout(TIMEOUT_MS),
    })
    const data = (await res.json().catch(() => null)) as { ok?: boolean; error?: string; message?: string } | null
    if (!res.ok || data?.ok === false) {
      throw new Error(data?.error || data?.message || `HTTP ${res.status}`)
    }
    submitted.value = { name: senderName, email: senderEmail, topic }
    clearFields()
    status.value = 'sent'
    await nextTick()
    doneHeading.value?.focus()
  } catch (err) {
    status.value = 'error'
    const isTimeout = err instanceof DOMException && err.name === 'TimeoutError'
    note.value = isTimeout
      ? `The request timed out. Try again, or email us at ${company.email}.`
      : `We could not send your request. Try again, or email us at ${company.email}.`
  }
}

const field = 'h-12 w-full rounded-xl border border-white/15 bg-ink-950/78 px-4 text-ink-50 placeholder:text-ink-500 transition-[border-color,box-shadow,background-color] duration-200 focus:border-accent focus:bg-ink-950/92 focus:shadow-[0_0_0_3px_rgb(214_251_97/.18)] focus:outline-none aria-[invalid=true]:border-[oklch(0.7_0.17_20)]'
</script>

<template>
  <div class="panel p-6 md:p-9">
    <div v-if="status === 'sent' && submitted" class="flex min-h-96 flex-col items-start justify-center py-4" role="status">
      <span class="grid size-12 place-items-center rounded-2xl border border-accent/35 bg-accent/12 text-accent">
        <PhCheckCircle :size="26" weight="duotone" aria-hidden="true" />
      </span>
      <h2 ref="doneHeading" tabindex="-1" class="mt-5 scroll-mt-32 text-2xl font-medium text-ink-50 outline-none sm:text-3xl">
        Request received
      </h2>
      <p class="mt-3 max-w-[48ch] leading-relaxed text-ink-300">
        Thank you, <strong class="font-medium text-ink-50">{{ submitted.name }}</strong>. Our team received your
        <strong class="font-medium text-ink-50">{{ submitted.topic }}</strong> request and will reply to
        <span class="font-mono text-ink-50">{{ submitted.email }}</span> within one business day.
      </p>
      <dl class="mt-6 grid w-full gap-4 rounded-xl border border-white/10 bg-ink-950/60 p-4 text-sm sm:grid-cols-2">
        <div>
          <dt class="text-xs text-ink-500">Service</dt>
          <dd class="mt-1 font-medium text-ink-50">{{ submitted.topic }}</dd>
        </div>
        <div>
          <dt class="text-xs text-ink-500">Reply to</dt>
          <dd class="mt-1 break-all font-mono text-ink-50">{{ submitted.email }}</dd>
        </div>
      </dl>
      <button type="button" class="btn btn-ghost mt-7" @click="resetForm">
        Send another request
      </button>
    </div>

    <form v-else :action="endpoint || undefined" method="POST" novalidate class="grid gap-5 sm:grid-cols-2" @submit.prevent="submit">
      <input type="hidden" name="_form_key" :value="formKey" />
      <input type="hidden" name="_form_name" :value="FORM_NAME" />

      <div class="flex flex-col gap-2">
        <label for="f-name" class="text-sm font-medium text-ink-100">Full name</label>
        <input id="f-name" v-model="form.name" name="name" :class="field" autocomplete="name" maxlength="100" required :aria-invalid="!!errors.name" :aria-describedby="errors.name ? 'e-name' : undefined" />
        <p v-if="errors.name" id="e-name" class="text-sm text-[oklch(0.78_0.14_20)]">{{ errors.name }}</p>
      </div>

      <div class="flex flex-col gap-2">
        <label for="f-email" class="text-sm font-medium text-ink-100">Work email</label>
        <input id="f-email" v-model="form.email" name="email" type="email" :class="field" autocomplete="email" maxlength="160" required :aria-invalid="!!errors.email" :aria-describedby="errors.email ? 'e-email' : undefined" />
        <p v-if="errors.email" id="e-email" class="text-sm text-[oklch(0.78_0.14_20)]">{{ errors.email }}</p>
      </div>

      <div class="flex flex-col gap-2">
        <label for="f-company" class="text-sm font-medium text-ink-100">Company <span class="font-normal text-ink-500">(optional)</span></label>
        <input id="f-company" v-model="form.company" name="company" :class="field" autocomplete="organization" maxlength="120" :aria-invalid="!!errors.company" :aria-describedby="errors.company ? 'e-company' : undefined" />
        <p v-if="errors.company" id="e-company" class="text-sm text-[oklch(0.78_0.14_20)]">{{ errors.company }}</p>
      </div>

      <div class="flex flex-col gap-2">
        <label for="f-phone" class="text-sm font-medium text-ink-100">Phone <span class="font-normal text-ink-500">(optional)</span></label>
        <input id="f-phone" v-model="form.phone" name="phone" type="tel" :class="field" autocomplete="tel" maxlength="20" :aria-invalid="!!errors.phone" :aria-describedby="errors.phone ? 'e-phone' : undefined" />
        <p v-if="errors.phone" id="e-phone" class="text-sm text-[oklch(0.78_0.14_20)]">{{ errors.phone }}</p>
      </div>

      <div class="flex flex-col gap-2 sm:col-span-2">
        <label for="f-topic" class="text-sm font-medium text-ink-100">I am interested in</label>
        <select id="f-topic" v-model="form.topic" name="topic" :class="field" class="appearance-none bg-[url('data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%2212%22 height=%2212%22 viewBox=%220 0 256 256%22><path fill=%22%23a7b6cb%22 d=%22M213.66 101.66l-80 80a8 8 0 0 1-11.32 0l-80-80a8 8 0 0 1 11.32-11.32L128 164.69l74.34-74.35a8 8 0 0 1 11.32 11.32Z%22/></svg>')] bg-[position:right_1rem_center] bg-no-repeat pr-10">
          <option value="full-package">Full package</option>
          <option v-for="s in services" :key="s.slug" :value="s.slug">{{ s.label }}</option>
        </select>
      </div>

      <div class="flex flex-col gap-2 sm:col-span-2">
        <label for="f-message" class="text-sm font-medium text-ink-100">Your project</label>
        <textarea id="f-message" v-model="form.message" name="message" rows="5" :class="field" class="h-auto resize-y py-3 [field-sizing:content] min-h-32" maxlength="2000" required :aria-invalid="!!errors.message" aria-describedby="h-message" />
        <p id="h-message" class="text-sm text-ink-500" :class="errors.message && '!text-[oklch(0.78_0.14_20)]'">
          {{ errors.message ?? 'Target markets, timeline and the services you need.' }}
        </p>
      </div>

      <input v-model="honeypot" type="text" name="_hp" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />

      <div class="flex flex-col gap-4 sm:col-span-2 sm:flex-row sm:items-center sm:justify-between">
        <p v-if="status === 'error'" role="alert" class="flex items-center gap-2 text-sm text-[oklch(0.78_0.14_20)]">
          <PhWarningCircle :size="18" class="shrink-0" />
          {{ note }}
        </p>
        <p v-else class="text-sm text-ink-500">We reply within one business day.</p>
        <button type="submit" class="btn btn-primary disabled:opacity-70" :disabled="status === 'sending'">
          <PhCircleNotch v-if="status === 'sending'" :size="16" class="animate-spin" />
          <PhPaperPlaneTilt v-else :size="16" />
          {{ status === 'sending' ? 'Sending' : 'Send request' }}
        </button>
      </div>
    </form>
  </div>
</template>
