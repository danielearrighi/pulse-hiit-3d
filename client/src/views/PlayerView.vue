<template>
  <div class="player-screen" :class="{ 'is-rest-phase': isRestPhase }">
    <!-- Top Bar -->
    <header class="player-top-bar">
      <div>
        <div style="font-size: 0.75rem; font-weight: 700; color: var(--md-sys-color-on-surface-variant); text-transform: uppercase; letter-spacing: 0.5px;">
          {{ t('player.step_counter', { current: currentExerciseNumber, total: totalExercisesCount, defaultValue: `Passaggio ${currentExerciseNumber} di ${totalExercisesCount}` }) }}
        </div>
        <div style="font-size: 1.15rem; font-weight: 800; color: var(--md-sys-color-on-surface);">
          {{ currentStepInfo.groupTitle }} (Giro {{ currentStepInfo.currentRound }}/{{ currentStepInfo.totalRounds }})
        </div>
      </div>
      <div style="display: flex; align-items: center; gap: 0.5rem;">
        <button
          type="button"
          class="md-btn md-btn-tonal"
          style="height: 38px; padding: 0 0.75rem;"
          :title="t('player.audio_settings_title', { defaultValue: 'Audio Beep' })"
          :aria-label="t('player.audio_settings_title', { defaultValue: 'Audio Beep' })"
          @click="openAudioSheet"
        >
          <span class="material-symbols-rounded" style="font-size: 20px;">{{ volumeIcon }}</span>
        </button>
        <button
          type="button"
          class="md-btn md-btn-tonal"
          style="height: 38px; padding: 0 0.75rem;"
          :title="t('player.test_beep', { defaultValue: 'Prova Beep' })"
          :aria-label="t('player.test_beep', { defaultValue: 'Prova Beep' })"
          @click="playTestBeep"
        >
          <span class="material-symbols-rounded" style="font-size: 20px;">notifications</span>
        </button>
        <router-link to="/" class="md-btn md-btn-danger" style="height: 38px; padding: 0 1rem; text-decoration: none;">
          <span class="material-symbols-rounded" style="font-size: 18px;">close</span>
          <span>{{ t('player.exit') }}</span>
        </router-link>
      </div>
    </header>

    <!-- Main Workout Area -->
    <main class="player-main-area">
      <!-- 3D Mannequin Viewport -->
      <div class="player-canvas-container">
        <canvas ref="playerCanvasRef" style="width: 100%; height: 100%; display: block;"></canvas>

        <!-- Next Exercise Preview Overlay (during recovery) -->
        <div v-if="isRestPhase && nextStep" class="player-next-preview" aria-live="polite">
          <div class="player-next-preview-card">
            <div class="player-next-preview-canvas-wrap">
              <MannequinPreview :keyframes="nextStep.exercise?.keyframes" :equipment="nextStep.exercise?.equipment" :duration="nextStep.exercise?.duration || 0.8" />
            </div>
            <div class="player-next-preview-info">
              <div class="player-next-preview-badge">
                <span class="material-symbols-rounded">skip_next</span>
                <span>{{ t('player.next_up', { defaultValue: 'Prossimo' }) }}</span>
              </div>
              <div class="player-next-preview-name">{{ getStepDisplayName(nextStep) }}</div>
              <div class="player-next-preview-target">
                {{ nextStep.type === 'reps' ? `${nextStep.target} Ripetizioni` : `${nextStep.target} Secondi` }}
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Controls & Timer Wrap -->
      <div class="player-info-container">
        <div class="player-exercise-header">
          <span 
            class="md-badge" 
            :class="isRestPhase ? 'md-badge-tertiary' : getCategoryBadgeClass(currentStep?.exercise?.category)" 
            style="margin-bottom: 0.5rem;"
          >
            {{ isRestPhase ? 'Recupero / Riposo' : getCategoryName(currentStep?.exercise?.category || 'Full Body') }}
          </span>
          <h2 class="player-exercise-name">
            {{ isRestPhase ? 'Pausa di Recupero' : getStepDisplayName(currentStep) }}
          </h2>

          <div 
            v-if="currentNote" 
            class="player-exercise-note" 
            role="button" 
            tabindex="0" 
            :title="t('player.notes_dialog_title', { defaultValue: 'Nota Esercizio' })"
            @click="showNoteModal = true"
          >
            <span class="material-symbols-rounded" style="font-size: 16px; color: var(--md-sys-color-primary); flex-shrink: 0;">{{ isRestPhase ? 'self_improvement' : 'sticky_note_2' }}</span>
            <span class="player-exercise-note-text">{{ currentNote }}</span>
            <span class="material-symbols-rounded" style="font-size: 15px; color: var(--md-sys-color-on-surface-variant); flex-shrink: 0; margin-left: 0.15rem;">info</span>
          </div>

          <div 
            v-if="currentPlanNote" 
            class="player-exercise-note player-exercise-note--plan" 
            role="button" 
            tabindex="0" 
            :title="t('player.plan_note_label', { defaultValue: 'Nota Scheda' })"
            @click="showNoteModal = true"
          >
            <span class="material-symbols-rounded" style="font-size: 16px; color: var(--md-sys-color-primary); flex-shrink: 0;">bookmark</span>
            <span class="player-exercise-note-text">{{ currentPlanNote }}</span>
          </div>
        </div>

        <div class="player-timer-group">
          <div v-if="finishAtLabel" class="player-finish-at">
            <span class="material-symbols-rounded" style="font-size: 16px;">schedule</span>
            <span>{{ t('player.finish_at', { time: finishAtLabel, defaultValue: `Finisce alle ${finishAtLabel}` }) }}</span>
          </div>

          <!-- Duration Countdown Ring -->
          <div v-if="isDurationMode" class="timer-ring-wrap" id="timerRingWrap">
            <svg class="timer-ring-svg" viewBox="0 0 240 240">
              <circle class="timer-ring-bg" cx="120" cy="120" r="110" />
              <circle 
                class="timer-ring-progress" 
                cx="120" 
                cy="120" 
                r="110" 
                :style="{ strokeDashoffset: ringDashOffset, stroke: isRestPhase ? 'var(--md-sys-color-tertiary)' : 'var(--md-sys-color-primary)' }"
              />
            </svg>
            <div class="timer-number-display" :style="{ color: isRestPhase ? 'var(--md-sys-color-tertiary)' : 'var(--md-sys-color-primary)' }">
              {{ secondsRemaining }}
            </div>
          </div>

          <!-- Repetition Target Display Mode -->
          <div v-else class="reps-display-wrap">
            <div class="reps-target-label">{{ t('player.target_goal', { defaultValue: 'Obiettivo Ripetizioni' }) }}</div>
            <div class="reps-number-display">{{ currentStep?.target }} RIPETIZIONI</div>
          </div>
        </div>

        <!-- Action Control Buttons -->
        <div class="player-bottom-controls">
          <button type="button" class="md-btn md-btn-tonal btn-player-pause" @click="togglePause">
            <span class="material-symbols-rounded">{{ isPaused ? 'play_arrow' : 'pause' }}</span>
            <span>{{ isPaused ? 'Riprendi' : t('player.pause') }}</span>
          </button>

          <div class="player-nav-btn-group" role="group">
            <button 
              type="button" 
              class="md-btn md-btn-filled btn-player-prev" 
              :disabled="currentIndex === 0"
              title="Indietro" 
              @click="prevStep"
            >
              <span class="material-symbols-rounded filled">skip_previous</span>
            </button>
            <button 
              type="button" 
              class="md-btn md-btn-filled btn-player-next" 
              @click="nextStepOrFinish"
            >
              <span class="material-symbols-rounded filled">skip_next</span>
              <span>{{ t('player.next') }}</span>
            </button>
          </div>
        </div>
      </div>
    </main>

    <!-- Workout Finished Celebration Overlay -->
    <div v-if="isWorkoutCompleted" class="workout-finished-overlay active">
      <span class="material-symbols-rounded" style="font-size: 5rem; color: var(--md-sys-color-primary); margin-bottom: 1rem; animation: bounce 1s infinite alternate;">emoji_events</span>
      <h1 style="font-size: 2.2rem; font-weight: 900; margin-bottom: 0.5rem;">{{ t('player.workout_completed', { defaultValue: 'Allenamento Completato!' }) }}</h1>
      <p style="font-size: 1.1rem; color: var(--md-sys-color-on-surface-variant); max-width: 480px; margin-bottom: 1.5rem;">
        {{ t('player.great_job', { defaultValue: 'Ottimo lavoro! Hai completato la scheda HIIT.' }) }}
      </p>
      <div v-if="currentUser" class="workout-summary-actions">
        <div class="workout-duration-display">
          <span class="material-symbols-rounded">timer</span>
          <div>
            <div class="workout-duration-label">{{ t('player.workout_duration', { defaultValue: 'Durata allenamento' }) }}</div>
            <div class="workout-duration-value">{{ workoutMinutes }} {{ t('player.minutes_short', { defaultValue: 'min' }) }}</div>
          </div>
        </div>

        <button type="button" class="md-btn md-btn-tonal" style="height: 48px;" @click="openDurationModal">
          <span class="material-symbols-rounded">schedule</span>
          <span>{{ t('player.edit_duration', { defaultValue: 'Modifica Durata' }) }}</span>
        </button>

        <button
          type="button"
          class="md-btn md-btn-filled"
          style="height: 48px;"
          :disabled="isStatsSaved || isSavingStats"
          @click="saveWorkoutStats"
        >
          <span class="material-symbols-rounded">{{ isStatsSaved ? 'check_circle' : 'save' }}</span>
          <span>{{ isStatsSaved ? t('player.workout_saved', { defaultValue: 'Allenamento Salvato' }) : t('player.save_workout', { defaultValue: 'Salva Allenamento' }) }}</span>
        </button>

        <div v-if="statsSaveMessage" class="workout-saved-message">
          <span class="material-symbols-rounded" style="font-size: 18px;">check_circle</span>
          <span>{{ statsSaveMessage }}</span>
        </div>
      </div>

      <router-link to="/" class="workout-back-link">
        <span class="material-symbols-rounded">home</span>
        <span>Torna alla Dashboard</span>
      </router-link>
    </div>

    <!-- Exercise Note Modal Dialog -->
    <ModalDialog v-model="showNoteModal" :title="t('player.notes_dialog_title', { defaultValue: 'Nota Esercizio' })">
      <div v-if="currentStep">
        <h4 style="font-size: 1.15rem; font-weight: 700; margin: 0 0 0.75rem 0; color: var(--md-sys-color-primary);">
          {{ isRestPhase ? t('player.rest_title', { defaultValue: 'Recupero' }) : getStepDisplayName(currentStep) }}
        </h4>
        <p style="font-size: 0.95rem; line-height: 1.6; color: var(--md-sys-color-on-surface); margin: 0; white-space: pre-line;">
          {{ currentNote }}
        </p>
        <div v-if="currentPlanNote" style="margin-top: 1rem; padding-top: 1rem; border-top: 1px solid var(--md-sys-color-outline-variant);">
          <div style="display: flex; align-items: center; gap: 0.4rem; font-weight: 700; font-size: 0.78rem; color: var(--md-sys-color-primary); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 0.35rem;">
            <span class="material-symbols-rounded" style="font-size: 16px;">bookmark</span>
            <span>{{ t('player.plan_note_label', { defaultValue: 'Nota Scheda' }) }}</span>
          </div>
          <p style="font-size: 0.95rem; line-height: 1.6; color: var(--md-sys-color-on-surface); margin: 0; white-space: pre-line;">
            {{ currentPlanNote }}
          </p>
        </div>
      </div>
      <template #actions>
        <button type="button" class="md-btn md-btn-filled" @click="showNoteModal = false">{{ t('player.notes_dialog_close', { defaultValue: 'Chiudi' }) }}</button>
      </template>
    </ModalDialog>

    <!-- Workout Duration Modal Dialog -->
    <ModalDialog v-model="showDurationModal" :title="t('player.edit_duration', { defaultValue: 'Modifica Durata' })">
      <div class="workout-duration-editor">
        <p class="workout-duration-editor-hint">
          {{ t('player.duration_hint', { defaultValue: 'Regola la durata totale dell\'allenamento prima di salvarlo.' }) }}
        </p>
        <div class="workout-duration-stepper">
          <button type="button" class="md-btn md-btn-tonal workout-duration-step-btn" :aria-label="t('player.decrease_duration', { defaultValue: 'Diminuisci di 1 minuto' })" @click="adjustDuration(-1)">
            <span class="material-symbols-rounded">remove</span>
          </button>
          <div class="workout-duration-input-wrap">
            <input
              v-model.number="workoutMinutes"
              type="number"
              min="1"
              max="600"
              class="workout-duration-input"
              :aria-label="t('player.workout_duration', { defaultValue: 'Durata allenamento' })"
              @change="normalizeDuration"
            />
            <span class="workout-duration-input-unit">{{ t('player.minutes_short', { defaultValue: 'min' }) }}</span>
          </div>
          <button type="button" class="md-btn md-btn-tonal workout-duration-step-btn" :aria-label="t('player.increase_duration', { defaultValue: 'Aumenta di 1 minuto' })" @click="adjustDuration(1)">
            <span class="material-symbols-rounded">add</span>
          </button>
        </div>
        <div class="workout-duration-quick">
          <button type="button" class="md-btn md-btn-outlined" @click="adjustDuration(-5)">-5 min</button>
          <button type="button" class="md-btn md-btn-outlined" @click="adjustDuration(5)">+5 min</button>
          <button type="button" class="md-btn md-btn-text" @click="resetDuration">{{ t('player.reset_duration', { defaultValue: 'Ripristina' }) }}</button>
        </div>
      </div>
      <template #actions>
        <button type="button" class="md-btn md-btn-filled" @click="showDurationModal = false">{{ t('player.notes_dialog_close', { defaultValue: 'Chiudi' }) }}</button>
      </template>
    </ModalDialog>

    <!-- Beep Volume Bottom Sheet -->
    <Teleport to="body">
      <Transition name="audio-sheet-fade">
        <div v-if="showAudioSheet" class="md-sheet-backdrop open active" @click.self="showAudioSheet = false">
          <div class="md-bottom-sheet" style="max-width: 480px; margin: 0 auto; left: 0; right: 0;">
            <div class="md-sheet__handle"></div>

            <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1.25rem;">
              <h3 style="font-size: 1.15rem; font-weight: 700; color: var(--md-sys-color-on-surface); margin: 0;">
                {{ t('player.audio_settings_title', { defaultValue: 'Audio Beep' }) }}
              </h3>
              <button type="button" class="md-btn-icon" :aria-label="t('player.notes_dialog_close', { defaultValue: 'Chiudi' })" @click="showAudioSheet = false">
                <span class="material-symbols-rounded">close</span>
              </button>
            </div>

            <div class="player-volume-row">
              <span class="material-symbols-rounded player-volume-icon">{{ volumeIcon }}</span>
              <input
                v-model.number="beepVolume"
                class="player-volume-slider"
                type="range"
                min="0"
                max="100"
                step="5"
                :aria-label="t('player.beep_volume', { defaultValue: 'Volume' })"
                @input="handleVolumeInput"
                @change="playTestBeep"
              />
              <span class="player-volume-value">{{ beepVolume }}%</span>
            </div>

            <p class="player-volume-hint">
              {{ t('player.beep_volume_hint', { defaultValue: 'Regola il volume dei beep di allenamento.' }) }}
            </p>

            <button
              type="button"
              class="md-btn md-btn-tonal"
              style="width: 100%; height: 46px; margin-top: 1rem;"
              @click="playTestBeep"
            >
              <span class="material-symbols-rounded">notifications</span>
              <span>{{ t('player.test_beep', { defaultValue: 'Prova Beep' }) }}</span>
            </button>
          </div>
        </div>
      </Transition>
    </Teleport>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { api } from '../services/api.js';
import { audio } from '../services/audio.js';
import { wakeLock } from '../services/wakeLock.js';
import { setAutoReloadBlocked } from '../services/appUpdate.js';
import { useI18n } from '../composables/useI18n.js';
import { useSnackbar } from '../composables/useSnackbar.js';
import { useAuth } from '../composables/useAuth.js';
import { useCategories } from '../composables/useCategories.js';
import { Mannequin, BASE_POSES } from '../mannequin/mannequin.js';
import ModalDialog from '../components/ui/ModalDialog.vue';
import MannequinPreview from '../components/mannequin/MannequinPreview.vue';

const route = useRoute();
const router = useRouter();

const { t } = useI18n();
const { showSnackbar } = useSnackbar();
const { currentUser } = useAuth();
const { getCategoryName, getCategoryBadgeClass } = useCategories();

const playerCanvasRef = ref(null);
let mannequin = null;

const plan = ref(null);
const queue = ref([]);
const currentIndex = ref(0);

const isPaused = ref(false);
const secondsRemaining = ref(0);
const totalStepDuration = ref(0);
let timerInterval = null;
let saveRedirectTimeout = null;

const isWorkoutCompleted = ref(false);
const showNoteModal = ref(false);

const showAudioSheet = ref(false);
const beepVolume = ref(Math.round(audio.getVolume() * 100));
const volumeIcon = computed(() => {
  if (beepVolume.value <= 0) return 'volume_off';
  if (beepVolume.value < 50) return 'volume_down';
  return 'volume_up';
});

const hasPingedWakeup = ref(false);
const isStatsSaved = ref(false);
const isSavingStats = ref(false);
const statsSaveMessage = ref('');
const showDurationModal = ref(false);
const workoutMinutes = ref(0);
const defaultWorkoutMinutes = ref(0);
const hasLoggedStart = ref(false);
const hasLoggedEnd = ref(false);
const currentPlanName = ref('');

const currentStep = computed(() => queue.value[currentIndex.value] || null);
const nextStep = computed(() => queue.value[currentIndex.value + 1] || null);

const isRestPhase = computed(() => currentStep.value?.isRest === true);
const isDurationMode = computed(() => isRestPhase.value || currentStep.value?.type === 'duration');

const totalExercisesCount = computed(() => {
  return queue.value.filter(s => !s.isRest).length;
});

const currentExerciseNumber = computed(() => {
  if (queue.value.length === 0) return 0;
  let count = 0;
  for (let i = 0; i <= currentIndex.value && i < queue.value.length; i++) {
    if (!queue.value[i].isRest) {
      count++;
    }
  }
  return Math.max(1, count);
});

const currentNote = computed(() => {
  if (isRestPhase.value) {
    return t('player.rest_note', { defaultValue: 'Respira e sciogli i muscoli' });
  }
  return currentStep.value?.exercise?.notes || '';
});

// Plan-specific note for the current exercise (stored in the plan structure JSON).
// Only meaningful during the exercise phase, not during recovery.
const currentPlanNote = computed(() => {
  if (isRestPhase.value) return '';
  return currentStep.value?.note || '';
});

const currentStepInfo = computed(() => {
  if (!currentStep.value) return { groupTitle: 'Circuito', currentRound: 1, totalRounds: 1 };
  return {
    groupTitle: currentStep.value.groupTitle || 'Circuito',
    currentRound: currentStep.value.round || 1,
    totalRounds: currentStep.value.totalRounds || 1
  };
});

const ringDashOffset = computed(() => {
  const radius = 110;
  const circumference = 2 * Math.PI * radius;
  if (!totalStepDuration.value || totalStepDuration.value <= 0) return 0;
  const fraction = Math.max(0, Math.min(1, secondsRemaining.value / totalStepDuration.value));
  return circumference * (1 - fraction);
});

// Estimated wall-clock finish time. Recomputed on every tick (secondsRemaining)
// and on every skip (currentIndex), matching the remaining-time estimate.
const finishAt = computed(() => {
  if (isWorkoutCompleted.value) return null;
  const remaining = getEstimatedRemainingSeconds();
  if (remaining <= 0) return null;
  return new Date(Date.now() + remaining * 1000);
});

const finishAtLabel = computed(() => {
  const d = finishAt.value;
  if (!d) return '';
  return `${String(d.getHours()).padStart(2, '0')}:${String(d.getMinutes()).padStart(2, '0')}`;
});

function getStepDisplayName(step) {
  if (!step || !step.exercise) return 'Esercizio';
  const ex = step.exercise;
  if (ex.is_standard) {
    const tr = t(`exercises.${ex.name}`);
    if (tr && tr !== `exercises.${ex.name}`) return tr;
  }
  return ex.name;
}

function buildQueue(planData, exercisesList) {
  const q = [];
  const groups = (planData.structure && planData.structure.groups) || [];

  groups.forEach((g, gIdx) => {
    const rounds = Math.max(1, parseInt(g.repetitions, 10) || 1);
    const groupTitle = g.title || `Circuito ${gIdx + 1}`;

    for (let r = 1; r <= rounds; r++) {
      (g.items || []).forEach(item => {
        const exId = item.exercise_id || item.exerciseId;
        const ex = exercisesList.find(e => e.id === exId) || {
          id: exId,
          name: 'Esercizio',
          category: 'Full Body'
        };

        const target = item.target !== undefined ? item.target : (item.target_value !== undefined ? item.target_value : (item.type === 'reps' ? 15 : 40));
        const restAfter = item.restAfter !== undefined ? item.restAfter : (item.rest_seconds !== undefined ? item.rest_seconds : 20);

        // Work step
        q.push({
          groupTitle,
          round: r,
          totalRounds: rounds,
          exercise: ex,
          type: item.type || 'duration',
          target: Math.max(1, parseInt(target, 10) || 1),
          note: item.note || '',
          isRest: false
        });

        // Rest step
        if (restAfter > 0) {
          q.push({
            groupTitle,
            round: r,
            totalRounds: rounds,
            exercise: ex,
            type: 'duration',
            target: Math.max(1, parseInt(restAfter, 10) || 1),
            note: item.note || '',
            isRest: true
          });
        }
      });
    }
  });

  // Se l'ultimissimo step è una pausa/recupero, rimuovila e termina direttamente il workout
  while (q.length > 0 && q[q.length - 1].isRest) {
    q.pop();
  }

  return q;
}

function initMannequin() {
  if (!playerCanvasRef.value) return;
  if (mannequin) {
    mannequin.destroy();
    mannequin = null;
  }

  mannequin = new Mannequin(playerCanvasRef.value, {
    enableAnchors: false,
    isEditor: false,
    symmetry: false,
    onion: false,
    loop: true
  });
}

function executeCurrentStep() {
  if (timerInterval) {
    clearInterval(timerInterval);
    timerInterval = null;
  }

  const step = currentStep.value;
  if (!step) {
    finishWorkout();
    return;
  }

  const localizedName = getStepDisplayName(step);
  document.title = `${localizedName} (${currentExerciseNumber.value}/${totalExercisesCount.value}) - Pulse HIIT 3D`;

  if (step.isRest) {
    // Rest Phase: display resting pose on main mannequin
    if (mannequin) {
      mannequin.setEquipment([]);
      mannequin.stop();
      mannequin.applyBase('stand');
    }
    secondsRemaining.value = step.target;
    totalStepDuration.value = step.target;
    startTimer();
  } else {
    // Work Phase: animate mannequin
    const kf = step.exercise?.keyframes;
    const eq = step.exercise?.equipment;
    const parsedEq = typeof eq === 'string' ? JSON.parse(eq) : (eq || []);
    if (mannequin) {
      mannequin.setEquipment(parsedEq);
    }
    if (mannequin && kf) {
      const parsed = typeof kf === 'string' ? JSON.parse(kf) : kf;
      if (Array.isArray(parsed) && parsed.length > 0) {
        mannequin.setKeyframes(parsed, step.exercise.duration || 0.8);
        mannequin.play();
      } else {
        mannequin.stop();
        mannequin.applyBase('stand');
      }
    }

    if (step.type === 'duration') {
      secondsRemaining.value = step.target;
      totalStepDuration.value = step.target;
      startTimer();
    } else {
      // Reps mode: no countdown timer
      secondsRemaining.value = 0;
      totalStepDuration.value = 0;
    }
  }
}

function getEstimatedRemainingSeconds() {
  if (currentIndex.value >= queue.value.length) return 0;
  let remaining = 0;
  if (isDurationMode.value) {
    remaining += Math.max(0, secondsRemaining.value);
  } else {
    remaining += Math.max(0, (currentStep.value?.target || 15) * 2);
  }
  for (let i = currentIndex.value + 1; i < queue.value.length; i++) {
    const s = queue.value[i];
    if (s.isRest || s.type === 'duration') {
      remaining += (s.target || 0);
    } else {
      remaining += (s.target || 15) * 2;
    }
  }
  return remaining;
}

function checkWakeupPing() {
  if (hasPingedWakeup.value) return;
  const rem = getEstimatedRemainingSeconds();
  // Ping server when ~1 minute (<= 65 seconds) remains before workout ends
  if (rem <= 65) {
    hasPingedWakeup.value = true;
    api.ping();
  }
}

function startTimer() {
  if (timerInterval) clearInterval(timerInterval);
  timerInterval = setInterval(() => {
    if (isPaused.value) return;
    secondsRemaining.value--;

    checkWakeupPing();

    if (secondsRemaining.value === 10) {
      audio.playTenSecondsWarning();
    }

    if (secondsRemaining.value <= 3 && secondsRemaining.value > 0) {
      audio.playCountdownBeep();
    }

    if (secondsRemaining.value <= 0) {
      clearInterval(timerInterval);
      timerInterval = null;
      if (currentIndex.value < queue.value.length - 1) {
        audio.playStepTransitionBeep();
      }
      nextStepOrFinish();
    }
  }, 1000);
}

function playTestBeep() {
  audio.unlock();
  audio.playCountdownBeep();
}

function openAudioSheet() {
  audio.unlock();
  beepVolume.value = Math.round(audio.getVolume() * 100);
  showAudioSheet.value = true;
}

function handleVolumeInput() {
  audio.setVolume(beepVolume.value / 100);
}

function togglePause() {
  isPaused.value = !isPaused.value;
  if (mannequin) {
    if (isPaused.value) {
      mannequin.stop();
    } else if (!currentStep.value?.isRest) {
      mannequin.play();
    }
  }
}

function nextStepOrFinish() {
  checkWakeupPing();
  if (currentIndex.value < queue.value.length - 1) {
    currentIndex.value++;
    executeCurrentStep();
  } else {
    finishWorkout();
  }
}

function prevStep() {
  if (currentIndex.value > 0) {
    currentIndex.value--;
    executeCurrentStep();
  }
}

function finishWorkout() {
  if (timerInterval) {
    clearInterval(timerInterval);
    timerInterval = null;
  }
  if (mannequin) {
    mannequin.stop();
    mannequin.applyBase('stand');
  }
  isWorkoutCompleted.value = true;
  wakeLock.release();
  document.title = `${t('player.workout_completed')} - Pulse HIIT 3D`;
  audio.playFinishFanfare();

  // Log completion of the plan (works for logged-in users and anonymous/direct-link visitors)
  if (!hasLoggedEnd.value && plan.value && plan.value.name) {
    hasLoggedEnd.value = true;
    currentPlanName.value = plan.value.name;
    api.recordPlanEvent('ENDPLAN', plan.value.name);
  }

  // Prepare the default workout duration. Statistics are saved manually by the
  // user via the "Salva Allenamento" button, which also allows editing the duration.
  if (currentUser.value) {
    let totalPlannedSec = 0;
    queue.value.forEach(s => {
      totalPlannedSec += (s.isRest || s.type === 'duration') ? (s.target || 0) : ((s.target || 15) * 2);
    });
    const minutes = Math.max(1, Math.round(totalPlannedSec / 60));
    defaultWorkoutMinutes.value = minutes;
    workoutMinutes.value = minutes;
  }
}

function openDurationModal() {
  statsSaveMessage.value = '';
  showDurationModal.value = true;
}

function normalizeDuration() {
  const parsed = Math.round(Number(workoutMinutes.value));
  workoutMinutes.value = Number.isFinite(parsed) && parsed > 0
    ? Math.min(600, parsed)
    : defaultWorkoutMinutes.value;
}

function adjustDuration(delta) {
  const base = Number(workoutMinutes.value) || defaultWorkoutMinutes.value || 1;
  workoutMinutes.value = Math.min(600, Math.max(1, Math.round(base) + delta));
}

function resetDuration() {
  workoutMinutes.value = defaultWorkoutMinutes.value;
}

async function saveWorkoutStats() {
  if (!currentUser.value || isStatsSaved.value || isSavingStats.value) return;
  normalizeDuration();
  const minutes = workoutMinutes.value;
  isSavingStats.value = true;
  try {
    const res = await api.recordWorkoutCompletion(minutes);
    if (res && res.success) {
      isStatsSaved.value = true;
      showDurationModal.value = false;
      statsSaveMessage.value = t('player.stats_saved', {
        minutes,
        defaultValue: `Allenamento registrato! (+${minutes} min)`
      });
      // Give the user a moment to see the confirmation, then go back home.
      saveRedirectTimeout = setTimeout(() => {
        saveRedirectTimeout = null;
        router.push('/');
      }, 3000);
    }
  } catch (err) {
    console.warn('[Player] Error recording workout completion:', err);
  } finally {
    isSavingStats.value = false;
  }
}

function handleVisibilityChange() {
  if (document.visibilityState === 'visible' && !isWorkoutCompleted.value) {
    wakeLock.request();
  }
}

function handleUserInteraction() {
  if (!isWorkoutCompleted.value && !wakeLock.isActive) {
    wakeLock.request();
  }
}

// Fallback: if the user leaves the player before the plan finished loading, still
// record the STARTPLAN event so short sessions are not lost.
function handlePageHide() {
  wakeLock.release();
  if (!hasLoggedStart.value && !isWorkoutCompleted.value) {
    const fallbackName = currentPlanName.value || `Scheda #${route.query.planId || 'diretta'}`;
    hasLoggedStart.value = true;
    api.recordPlanEvent('STARTPLAN', fallbackName);
  }
}

onMounted(async () => {
  // Never auto-reload the app while a workout is running.
  setAutoReloadBlocked(true);
  wakeLock.request();
  audio.unlock();
  document.addEventListener('visibilitychange', handleVisibilityChange);
  document.addEventListener('click', handleUserInteraction);
  window.addEventListener('pagehide', handlePageHide);
  window.addEventListener('beforeunload', handlePageHide);
  initMannequin();

  const planId = route.query.planId;
  const exercises = await api.getExercises();

  if (planId) {
    try {
      plan.value = await api.getPlanById(planId);
    } catch (e) {
      console.warn('Could not load plan by id, falling back to first plan');
    }
  }

  if (!plan.value) {
    const plans = await api.getPlans();
    if (plans && plans.length > 0) {
      plan.value = plans[0];
    }
  }

  if (plan.value) {
    // Log the start of the plan right when it is resolved (works for direct links too).
    // If the plan name was not available yet, the fallback handler already logged the start.
    if (!hasLoggedStart.value && plan.value.name) {
      hasLoggedStart.value = true;
      currentPlanName.value = plan.value.name;
      api.recordPlanEvent('STARTPLAN', plan.value.name);
    }

    queue.value = buildQueue(plan.value, exercises);
    if (queue.value.length > 0) {
      currentIndex.value = 0;
      executeCurrentStep();
    } else {
      showSnackbar('Scheda non valida o senza esercizi.');
      router.push('/');
    }
  } else {
    showSnackbar('Nessuna scheda HIIT selezionata.');
    router.push('/');
  }
});

onUnmounted(() => {
  setAutoReloadBlocked(false);
  document.removeEventListener('visibilitychange', handleVisibilityChange);
  document.removeEventListener('click', handleUserInteraction);
  window.removeEventListener('pagehide', handlePageHide);
  window.removeEventListener('beforeunload', handlePageHide);
  if (!hasLoggedStart.value) {
    handlePageHide();
  }
  wakeLock.release();
  document.title = 'Pulse HIIT 3D';
  if (timerInterval) {
    clearInterval(timerInterval);
    timerInterval = null;
  }
  if (saveRedirectTimeout) {
    clearTimeout(saveRedirectTimeout);
    saveRedirectTimeout = null;
  }
  if (mannequin) {
    mannequin.stop();
    mannequin.destroy();
    mannequin = null;
  }
});
</script>

<style scoped>
@keyframes bounce {
  from { transform: translateY(0); }
  to { transform: translateY(-12px); }
}

.workout-finished-overlay.active {
  display: flex !important;
}

/* Beep volume bottom sheet */
.audio-sheet-fade-enter-active,
.audio-sheet-fade-leave-active {
  transition: opacity 0.25s cubic-bezier(0.2, 0, 0, 1);
}

.audio-sheet-fade-enter-active .md-bottom-sheet,
.audio-sheet-fade-leave-active .md-bottom-sheet {
  transition: transform 0.25s cubic-bezier(0.2, 0, 0, 1);
}

.audio-sheet-fade-enter-from,
.audio-sheet-fade-leave-to {
  opacity: 0;
}

.audio-sheet-fade-enter-from .md-bottom-sheet,
.audio-sheet-fade-leave-to .md-bottom-sheet {
  transform: translateY(100%);
}

.player-volume-row {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  padding: 0.5rem 0;
}

.player-volume-icon {
  font-size: 26px;
  color: var(--md-sys-color-primary);
  flex-shrink: 0;
}

.player-volume-slider {
  flex: 1;
  height: 6px;
  border-radius: var(--md-shape-full);
  background-color: var(--md-sys-color-surface-container-highest);
  accent-color: var(--md-sys-color-primary);
  outline: none;
  cursor: pointer;
}

.player-volume-value {
  min-width: 3.2rem;
  text-align: right;
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--md-sys-color-on-surface);
  font-variant-numeric: tabular-nums;
}

.player-volume-hint {
  margin: 0.35rem 0 0;
  font-size: 0.8rem;
  text-align: center;
  color: var(--md-sys-color-on-surface-variant);
}

/* Workout summary actions */
.workout-finished-overlay {
  overflow-y: auto;
}

.workout-summary-actions {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  width: 100%;
  max-width: 420px;
  margin-bottom: 1.75rem;
}

.workout-duration-display {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  color: var(--md-sys-color-on-surface);
}

.workout-duration-display > .material-symbols-rounded {
  font-size: 28px;
  color: var(--md-sys-color-primary);
}

.workout-duration-label {
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  font-weight: 700;
  color: var(--md-sys-color-on-surface-variant);
  text-align: left;
}

.workout-duration-value {
  font-size: 1.4rem;
  font-weight: 800;
  font-variant-numeric: tabular-nums;
  text-align: left;
}

.workout-saved-message {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  font-size: 0.95rem;
  color: #81c784;
  font-weight: 700;
}

.workout-duration-editor-hint {
  margin: 0 0 1.25rem;
  font-size: 0.92rem;
  line-height: 1.5;
  color: var(--md-sys-color-on-surface-variant);
  text-align: center;
}

.workout-duration-stepper {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.85rem;
}

.workout-duration-step-btn {
  width: 48px;
  height: 48px;
  padding: 0;
  border-radius: 50%;
  flex-shrink: 0;
}

.workout-duration-input-wrap {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 0.35rem;
  flex: 1;
}

.workout-duration-input {
  width: 100px;
  text-align: center;
  font-size: 1.75rem;
  font-weight: 800;
  padding: 0.5rem 0.25rem;
  border: 1px solid var(--md-sys-color-outline);
  border-radius: var(--md-shape-medium);
  background-color: var(--md-sys-color-surface-container-lowest);
  color: var(--md-sys-color-on-surface);
  font-variant-numeric: tabular-nums;
}

.workout-duration-input-unit {
  font-weight: 700;
  color: var(--md-sys-color-on-surface-variant);
}

.workout-duration-quick {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: center;
  margin-top: 1rem;
}

.workout-back-link {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  color: var(--md-sys-color-primary);
  font-size: 1rem;
  font-weight: 600;
  text-decoration: none;
}

.workout-back-link:hover {
  text-decoration: underline;
}

.workout-back-link .material-symbols-rounded {
  font-size: 20px;
}
</style>
