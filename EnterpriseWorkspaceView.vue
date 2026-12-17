<script setup lang="ts">
import { ref, computed, reactive, useId } from 'vue'
import { useSmartFetch } from '@/composables/useSmartFetch'
import MultiStepWizard from '@/components/MultiStepWizard.vue'
import WizardStepPanel from '@/components/WizardStepPanel.vue'
import RecursiveOrgTree, { type OrgNode } from '@/components/RecursiveOrgTree.vue'

// 1. Live Debounced API Lookup with Vue 3.5 `onWatcherCleanup`
const repoQuery = ref('vuejs/core')
const apiUrl = computed(() =>
  repoQuery.value.trim()
    ? `https://api.github.com/repos/${encodeURIComponent(repoQuery.value.trim())}`
    : null
)

interface RepoSummary {
  full_name: string
  stargazers_count: number
  description: string
}

const { data: repoData, isFetching, error: fetchError, isFromCache } = useSmartFetch<RepoSummary>(
  apiUrl,
  { debounceMs: 400 }
)

// 2. Multi-Step Wizard State
const wizardForm = reactive({
  environmentName: '',
  region: 'ap-south-1',
  enableAuditLogs: true,
})

const envInputId = useId()
const regionInputId = useId()
const wizardSubmitted = ref(false)

// 3. Recursive Organization Tree Data
const selectedMemberId = ref<string | null>('eng-lead-1')
const orgRoot: OrgNode = {
  id: 'cto-1',
  name: 'Aarav Sharma',
  role: 'VP of Engineering',
  children: [
    {
      id: 'eng-lead-1',
      name: 'Priya Nair',
      role: 'Frontend Architect',
      children: [
        { id: 'dev-1', name: 'Rohan Mehta', role: 'Senior Vue Engineer' },
        { id: 'dev-2', name: 'Sneha Kulkarni', role: 'Design Systems Engineer' },
      ],
    },
    {
      id: 'eng-lead-2',
      name: 'Vikram Rao',
      role: 'Platform Lead',
    },
  ],
}

// 4. Custom Directive (`v-intersect.once`) State
const auditBannerVisible = ref(false)
</script>

<template>
  <div class="workspace-container">
    <h1>Vue 3.5+ Enterprise Architecture Showcase</h1>

    <!-- Section A: Reactive Fetch + onWatcherCleanup + Caching -->
    <section class="card">
      <h2>1. Debounced Fetch &amp; <code>onWatcherCleanup()</code></h2>
      <input
        v-model="repoQuery"
        placeholder="owner/repo (e.g. vuejs/core)"
        class="text-input"
      />
      <p v-if="isFetching">Loading repository metadata...</p>
      <p v-else-if="fetchError" class="error">{{ fetchError.message }}</p>
      <div v-else-if="repoData" class="repo-preview">
        <strong>{{ repoData.full_name }}</strong> — ⭐ {{ repoData.stargazers_count.toLocaleString() }}
        <span v-if="isFromCache" class="cache-pill">Cached</span>
        <p>{{ repoData.description }}</p>
      </div>
    </section>

    <!-- Section B: Compound Components + Typed Provide/Inject -->
    <section class="card">
      <h2>2. Type-Safe Compound Wizard (<code>provide</code> / <code>inject</code>)</h2>
      <div v-if="wizardSubmitted" class="success-banner">
        Deployment configured for <strong>{{ wizardForm.environmentName }}</strong> ({{ wizardForm.region }}).
        <button @click="wizardSubmitted = false">Reset</button>
      </div>
      <MultiStepWizard v-else @complete="wizardSubmitted = true">
        <WizardStepPanel
          id="step-env"
          label="Environment"
          :valid="wizardForm.environmentName.trim().length >= 3"
        >
          <label :for="envInputId">Environment Name (min 3 chars)</label>
          <input :id="envInputId" v-model="wizardForm.environmentName" class="text-input" />
        </WizardStepPanel>

        <WizardStepPanel id="step-region" label="Cloud Region" :valid="Boolean(wizardForm.region)">
          <label :for="regionInputId">Select Region</label>
          <select :id="regionInputId" v-model="wizardForm.region" class="text-input">
            <option value="ap-south-1">ap-south-1 (Mumbai)</option>
            <option value="us-east-1">us-east-1 (N. Virginia)</option>
            <option value="eu-central-1">eu-central-1 (Frankfurt)</option>
          </select>
        </WizardStepPanel>

        <WizardStepPanel id="step-review" label="Review" :valid="true">
          <p><strong>Environment:</strong> {{ wizardForm.environmentName }}</p>
          <p><strong>Region:</strong> {{ wizardForm.region }}</p>
        </WizardStepPanel>
      </MultiStepWizard>
    </section>

    <!-- Section C: Recursive Tree Component -->
    <section class="card">
      <h2>3. Recursive Component &amp; Forwarded Scoped Slots</h2>
      <p>Selected Node ID: <code>{{ selectedMemberId }}</code></p>
      <RecursiveOrgTree v-model:selected-id="selectedMemberId" :node="orgRoot" />
    </section>

    <!-- Section D: Custom Directive `v-intersect.once` -->
    <section
      v-intersect.once="() => (auditBannerVisible = true)"
      class="card"
    >
      <h2>4. Custom <code>v-intersect.once</code> Directive</h2>
      <p>
        Viewport Observation Status:
        <strong>{{ auditBannerVisible ? 'Observed in Viewport' : 'Pending' }}</strong>
      </p>
    </section>
  </div>
</template>

<style scoped>
.workspace-container {
  max-width: 880px;
  margin: 2rem auto;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  font-family: system-ui, sans-serif;
}
.card {
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 1.25rem;
  background: #f8fafc;
}
.text-input {
  display: block;
  width: 100%;
  max-width: 360px;
  padding: 0.5rem 0.75rem;
  margin-top: 0.4rem;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
}
.cache-pill {
  margin-left: 0.5rem;
  padding: 0.15rem 0.45rem;
  background: #dcfce7;
  color: #166534;
  border-radius: 999px;
  font-size: 0.75rem;
}
.error {
  color: #b91c1c;
}
.success-banner {
  padding: 1rem;
  background: #ecfdf5;
  border: 1px solid #a7f3d0;
  border-radius: 8px;
}
</style>
