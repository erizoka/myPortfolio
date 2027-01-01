<script setup lang="ts">
import { computed, ref } from 'vue'

interface Props {
    modelValue?: boolean
    title: string
    driveFileId?: string
}

const props = withDefaults(defineProps<Props>(), {
    modelValue: undefined,
    driveFileId: '',
})

const emit = defineEmits<{
    'update:modelValue': [value: boolean]
}>()

const internalOpen = ref(false)

const isOpen = computed({
    get: () => (props.modelValue !== undefined ? props.modelValue : internalOpen.value),
    set: (value: boolean) => {
        internalOpen.value = value
        emit('update:modelValue', value)
    },
})

const cleanFileId = computed(() => {
    const raw = (props.driveFileId || '').trim()
    // Se alguém colou a URL completa por engano, tenta extrair o ID
    const match = raw.match(/\/d\/([a-zA-Z0-9_-]+)/)
    return match ? match[1] : raw
})

const previewUrl = computed(() =>
    cleanFileId.value
        ? `https://drive.google.com/file/d/${cleanFileId.value}/preview`
        : ''
)

const viewUrl = computed(() =>
    cleanFileId.value
        ? `https://drive.google.com/file/d/${cleanFileId.value}/view?usp=sharing`
        : ''
)

function openModal(event: MouseEvent): void {
    event.preventDefault()
    event.stopPropagation()
    isOpen.value = true
}
</script>

<template>
    <span class="certification-trigger" role="button" tabindex="0" :aria-label="`Abrir ${title}`" @click="openModal"
        @keydown.enter.prevent="isOpen = true" @keydown.space.prevent="isOpen = true">
        <slot />
    </span>

    <v-dialog v-model="isOpen" max-width="980" :retain-focus="false" scrollable class="certification-dialog">
        <v-card class="diploma-dialog-card" elevation="12">
            <v-card-title class="diploma-header">
                <span class="diploma-title text-truncate">{{ title }}</span>

                <div class="diploma-actions">
                    <v-btn v-if="viewUrl" :href="viewUrl" target="_blank" rel="noopener noreferrer" variant="tonal"
                        size="small" class="drive-btn">
                        Abrir no Drive
                    </v-btn>

                    <v-btn icon="$close" variant="text" size="small" class="close-btn" aria-label="Fechar modal"
                        @click="isOpen = false" />
                </div>
            </v-card-title>

            <v-divider class="diploma-divider" />

            <v-card-text class="diploma-body">
                <div class="diploma-frame-wrapper">
                    <iframe v-if="isOpen && previewUrl" :src="previewUrl" title="Visualização do certificado"
                        allow="autoplay" class="diploma-iframe" />
                    <div v-else class="diploma-empty">
                        ID do arquivo no Google Drive não informado ou inválido.
                    </div>
                </div>
            </v-card-text>
        </v-card>
    </v-dialog>
</template>

<style scoped>
.certification-trigger {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
}

.diploma-dialog-card {
    height: 86vh;
    max-height: 860px;
    display: flex;
    flex-direction: column;
    background-color: #e6e6e6;
    color: #262626;
    border-radius: 16px;
    border: 1px solid rgba(0, 0, 0, 0.08);
    overflow: hidden;
}

.diploma-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    padding: 14px 20px;
    background-color: #efefef;
}

.diploma-title {
    font-size: 1.05rem;
    font-weight: 700;
    color: #1f1f1f;
}

.diploma-actions {
    display: flex;
    align-items: center;
    gap: 8px;
}

.drive-btn {
    color: #E21E80 !important;
    background-color: rgba(226, 30, 128, 0.1) !important;
    font-weight: 600;
    letter-spacing: 0.02em;
    text-transform: none;
    border-radius: 999px;
}

.close-btn {
    color: #333333;
}

.close-btn:hover {
    color: #E21E80;
    background-color: rgba(226, 30, 128, 0.08);
}

.diploma-divider {
    border-color: rgba(0, 0, 0, 0.1);
}

.diploma-body {
    flex: 1 1 auto;
    min-height: 0;
    padding: 16px;
    background-color: #d8d8d8;
}

.diploma-frame-wrapper {
    width: 100%;
    height: 100%;
    border-radius: 12px;
    overflow: hidden;
    background-color: #ffffff;
    box-shadow: inset 0 0 0 1px rgba(0, 0, 0, 0.08);
}

.diploma-iframe {
    width: 100%;
    height: 100%;
    min-height: 460px;
    border: 0;
    display: block;
}

.diploma-empty {
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    text-align: center;
    color: #444;
}

/* Ajuste para o backdrop escurecido combinar com o tema */
:deep(.v-overlay__scrim) {
    background-color: rgba(20, 20, 22, 0.65);
    backdrop-filter: blur(2px);
}

@media (max-width: 600px) {
    .diploma-dialog-card {
        height: 90vh;
        border-radius: 12px;
    }

    .diploma-header {
        padding: 12px 14px;
    }

    .diploma-body {
        padding: 10px;
    }
}
</style>