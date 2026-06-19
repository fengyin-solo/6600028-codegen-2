<script setup lang="ts">
import { useFluidStore } from '../store/fluid'
import { PRESETS } from '../utils/sph-engine'
import type { Preset } from '../types'

const store = useFluidStore()

function selectPreset(preset: Preset) {
  store.initSimulation(preset)
}

function toggleRun() {
  if (store.isRunning) {
    store.stop()
  } else {
    store.start()
  }
}

function reset() {
  store.reset()
}

function stepOnce() {
  store.stepOnce()
}

function onGravity(e: Event) {
  store.updateParam('gravity', parseFloat((e.target as HTMLInputElement).value))
}
function onViscosity(e: Event) {
  store.updateParam('viscosity', parseFloat((e.target as HTMLInputElement).value))
}
function onSmoothingRadius(e: Event) {
  store.updateParam('smoothingRadius', parseFloat((e.target as HTMLInputElement).value))
}
function onParticleCount(e: Event) {
  store.particleCount = parseInt((e.target as HTMLInputElement).value)
}
function onDt(e: Event) {
  store.updateParam('dt', parseFloat((e.target as HTMLInputElement).value))
}
</script>

<template>
  <div class="w-72 bg-gray-800 rounded-lg border border-gray-700 p-4 flex flex-col gap-4 overflow-auto h-full">
    <!-- Presets -->
    <div>
      <h3 class="text-xs font-semibold text-gray-400 uppercase tracking-wider mb-2">预设场景</h3>
      <div class="grid grid-cols-2 gap-2">
        <button
          v-for="preset in PRESETS"
          :key="preset.name"
          @click="selectPreset(preset)"
          class="text-xs px-2 py-2 rounded transition text-left"
          :class="store.currentPreset.name === preset.name
            ? 'bg-blue-600 text-white'
            : 'bg-gray-700 text-gray-300 hover:bg-gray-600'"
        >
          {{ preset.label }}
        </button>
      </div>
      <p class="text-xs text-gray-500 mt-1">{{ store.currentPreset.description }}</p>
    </div>

    <!-- Controls -->
    <div class="flex gap-2">
      <button
        @click="toggleRun"
        class="flex-1 py-2 rounded text-sm font-medium transition"
        :class="store.isRunning
          ? 'bg-red-600 hover:bg-red-700 text-white'
          : 'bg-green-600 hover:bg-green-700 text-white'"
      >
        {{ store.isRunning ? '暂停' : '开始' }}
      </button>
      <button
        @click="reset"
        class="flex-1 bg-gray-700 hover:bg-gray-600 text-gray-200 py-2 rounded text-sm transition"
      >
        重置
      </button>
      <button
        @click="stepOnce"
        :disabled="store.isRunning"
        class="flex-1 bg-gray-700 hover:bg-gray-600 disabled:opacity-40 text-gray-200 py-2 rounded text-sm transition"
      >
        单步
      </button>
    </div>

    <!-- Trail Observation Panel -->
    <div class="space-y-3 border-t border-gray-700 pt-3">
      <h3 class="text-xs font-semibold text-pink-400 uppercase tracking-wider flex items-center gap-1.5">
        <span>🔍</span>
        粒子轨迹观察
      </h3>

      <button
        @click="store.toggleTrailMode"
        class="w-full py-2 rounded text-sm font-medium transition"
        :class="store.trailMode
          ? 'bg-pink-600 hover:bg-pink-700 text-white shadow-lg shadow-pink-900/50'
          : 'bg-gray-700 hover:bg-gray-600 text-gray-200'"
      >
        {{ store.trailMode ? '✓ 轨迹观察已开启' : '开启轨迹观察' }}
      </button>

      <div v-if="store.trailMode" class="space-y-3 bg-gray-900/50 rounded p-3 border border-gray-700">
        <div>
          <label class="text-xs text-gray-400 mb-1.5 block">选择方式</label>
          <div class="grid grid-cols-2 gap-2">
            <button
              @click="store.setSelectMode('click')"
              class="py-1.5 rounded text-xs transition"
              :class="store.selectMode === 'click'
                ? 'bg-blue-600 text-white'
                : 'bg-gray-700 text-gray-300 hover:bg-gray-600'"
            >
              🖱️ 点击选择
            </button>
            <button
              @click="store.setSelectMode('box')"
              class="py-1.5 rounded text-xs transition"
              :class="store.selectMode === 'box'
                ? 'bg-blue-600 text-white'
                : 'bg-gray-700 text-gray-300 hover:bg-gray-600'"
            >
              📦 框选
            </button>
          </div>
          <p class="text-xs text-gray-600 mt-1.5">
            {{ store.selectMode === 'click'
              ? '左键点击粒子进行追踪，右键取消单个追踪'
              : '按住左键拖动画框选择区域内的粒子' }}
          </p>
        </div>

        <div class="space-y-1.5">
          <label class="flex items-center justify-between text-xs text-gray-400 cursor-pointer">
            <span>显示速度数值</span>
            <input
              type="checkbox"
              :checked="store.showSpeedInfo"
              @change="store.showSpeedInfo = !store.showSpeedInfo"
              class="accent-pink-500 w-4 h-4"
            />
          </label>
          <label class="flex items-center justify-between text-xs text-gray-400 cursor-pointer">
            <span>显示速度矢量</span>
            <input
              type="checkbox"
              :checked="store.showVelocityVectors"
              @change="store.showVelocityVectors = !store.showVelocityVectors"
              class="accent-pink-500 w-4 h-4"
            />
          </label>
        </div>

        <div class="grid grid-cols-2 gap-2">
          <button
            @click="store.clearTrails"
            :disabled="store.trackedCount === 0"
            class="py-1.5 bg-gray-700 hover:bg-gray-600 disabled:opacity-40 text-gray-200 rounded text-xs transition"
          >
            清除轨迹
          </button>
          <button
            @click="store.clearAllTracked"
            :disabled="store.trackedCount === 0"
            class="py-1.5 bg-red-700/80 hover:bg-red-700 disabled:opacity-40 text-gray-200 rounded text-xs transition"
          >
            清除全部
          </button>
        </div>
      </div>
    </div>

    <!-- Tracked Particles Stats -->
    <div v-if="store.trackedCount > 0" class="space-y-2 border-t border-gray-700 pt-3">
      <h3 class="text-xs font-semibold text-pink-400 uppercase tracking-wider">
        追踪粒子统计 ({{ store.trackedCount }})
      </h3>
      <div class="space-y-1.5 max-h-36 overflow-auto pr-1">
        <div
          v-for="stat in store.trackedStats"
          :key="stat.index"
          class="bg-gray-900 rounded p-2 text-xs border-l-4"
          :style="{ borderLeftColor: stat.color }"
        >
          <div class="flex justify-between items-center mb-1">
            <span class="text-gray-300 font-mono">粒子 #{{ stat.index }}</span>
            <button
              @click="store.removeTrackedParticle(stat.index)"
              class="text-gray-500 hover:text-red-400 transition text-sm leading-none"
              title="移除追踪"
            >✕</button>
          </div>
          <div class="grid grid-cols-3 gap-1 text-center">
            <div>
              <span class="text-gray-500 text-[10px] block">当前</span>
              <span class="text-blue-400 font-mono">{{ stat.currentSpeed.toFixed(0) }}</span>
            </div>
            <div>
              <span class="text-gray-500 text-[10px] block">平均</span>
              <span class="text-green-400 font-mono">{{ stat.avgSpeed.toFixed(0) }}</span>
            </div>
            <div>
              <span class="text-gray-500 text-[10px] block">峰值</span>
              <span class="text-yellow-400 font-mono">{{ stat.maxSpeed.toFixed(0) }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Parameters -->
    <div class="space-y-3 border-t border-gray-700 pt-3">
      <h3 class="text-xs font-semibold text-gray-400 uppercase tracking-wider">模拟参数</h3>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>重力</span>
          <span class="text-gray-300">{{ store.params.gravity.toFixed(1) }}</span>
        </label>
        <input
          type="range" min="0" max="20" step="0.1"
          :value="store.params.gravity"
          @input="onGravity"
          class="w-full accent-blue-500 h-1.5"
        />
      </div>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>粘性</span>
          <span class="text-gray-300">{{ store.params.viscosity.toFixed(1) }}</span>
        </label>
        <input
          type="range" min="0" max="5" step="0.1"
          :value="store.params.viscosity"
          @input="onViscosity"
          class="w-full accent-blue-500 h-1.5"
        />
      </div>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>光滑半径</span>
          <span class="text-gray-300">{{ store.params.smoothingRadius.toFixed(0) }}</span>
        </label>
        <input
          type="range" min="10" max="50" step="1"
          :value="store.params.smoothingRadius"
          @input="onSmoothingRadius"
          class="w-full accent-blue-500 h-1.5"
        />
      </div>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>粒子数量</span>
          <span class="text-gray-300">{{ store.particleCount }}</span>
        </label>
        <input
          type="range" min="200" max="2000" step="50"
          :value="store.particleCount"
          @input="onParticleCount"
          class="w-full accent-blue-500 h-1.5"
        />
        <p class="text-xs text-gray-600 mt-0.5">重置后生效</p>
      </div>

      <div>
        <label class="flex justify-between text-xs text-gray-400 mb-1">
          <span>时间步长</span>
          <span class="text-gray-300">{{ store.params.dt.toFixed(4) }}</span>
        </label>
        <input
          type="range" min="0.001" max="0.02" step="0.001"
          :value="store.params.dt"
          @input="onDt"
          class="w-full accent-blue-500 h-1.5"
        />
      </div>
    </div>

    <!-- Stats -->
    <div class="mt-auto pt-3 border-t border-gray-700">
      <h3 class="text-xs font-semibold text-gray-400 uppercase tracking-wider mb-2">运行状态</h3>
      <div class="grid grid-cols-2 gap-2 text-xs">
        <div class="bg-gray-900 rounded px-2 py-1.5">
          <span class="text-gray-500">FPS</span>
          <p class="text-green-400 font-mono text-sm">{{ store.fps }}</p>
        </div>
        <div class="bg-gray-900 rounded px-2 py-1.5">
          <span class="text-gray-500">粒子数</span>
          <p class="text-blue-400 font-mono text-sm">{{ store.particleArray.length }}</p>
        </div>
        <div class="bg-gray-900 rounded px-2 py-1.5">
          <span class="text-gray-500">平均密度</span>
          <p class="text-yellow-400 font-mono text-sm">{{ store.avgDensity.toFixed(0) }}</p>
        </div>
        <div class="bg-gray-900 rounded px-2 py-1.5">
          <span class="text-gray-500">最大速度</span>
          <p class="text-red-400 font-mono text-sm">{{ store.maxVelocity.toFixed(1) }}</p>
        </div>
      </div>
    </div>
  </div>
</template>
