<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { useFluidStore } from '../store/fluid'
import type { SelectionBox } from '../types'

const store = useFluidStore()
const canvas = ref<HTMLCanvasElement | null>(null)

const W = 800
const H = 500

let isDragging = false
let dragStart = { x: 0, y: 0 }
let dragCurrent = { x: 0, y: 0 }

function velocityToColor(speed: number): string {
  const maxSpeed = 200
  const t = Math.min(speed / maxSpeed, 1)
  const hue = (1 - t) * 240
  const sat = 80
  const light = 40 + t * 20
  return `hsl(${hue}, ${sat}%, ${light}%)`
}

function hexToRgba(hex: string, alpha: number): string {
  const r = parseInt(hex.slice(1, 3), 16)
  const g = parseInt(hex.slice(3, 5), 16)
  const b = parseInt(hex.slice(5, 7), 16)
  return `rgba(${r}, ${g}, ${b}, ${alpha})`
}

function drawTrails(ctx: CanvasRenderingContext2D) {
  if (!store.engine) return
  for (const tracked of store.engine.trackedParticles) {
    if (tracked.trail.length < 2) continue

    for (let i = 1; i < tracked.trail.length; i++) {
      const prev = tracked.trail[i - 1]
      const curr = tracked.trail[i]
      const alpha = i / tracked.trail.length
      const width = 1 + alpha * 3

      ctx.beginPath()
      ctx.moveTo(prev.x, prev.y)
      ctx.lineTo(curr.x, curr.y)
      ctx.strokeStyle = hexToRgba(tracked.color, alpha * 0.85)
      ctx.lineWidth = width
      ctx.lineCap = 'round'
      ctx.stroke()
    }

    for (let i = 0; i < tracked.trail.length; i++) {
      const point = tracked.trail[i]
      const alpha = i / tracked.trail.length
      if (alpha < 0.2) continue
      ctx.beginPath()
      ctx.arc(point.x, point.y, 1.5, 0, Math.PI * 2)
      ctx.fillStyle = hexToRgba(tracked.color, alpha * 0.6)
      ctx.fill()
    }
  }
}

function drawTrackedParticles(ctx: CanvasRenderingContext2D) {
  if (!store.engine) return
  for (const tracked of store.engine.trackedParticles) {
    const p = store.engine.particles[tracked.particleIndex]
    if (!p) continue
    const speed = Math.sqrt(p.vx * p.vx + p.vy * p.vy)

    ctx.beginPath()
    ctx.arc(p.x, p.y, 9, 0, Math.PI * 2)
    ctx.strokeStyle = tracked.color
    ctx.lineWidth = 2.5
    ctx.stroke()

    ctx.beginPath()
    ctx.arc(p.x, p.y, 5, 0, Math.PI * 2)
    ctx.fillStyle = tracked.color
    ctx.fill()

    if (store.showVelocityVectors && speed > 1) {
      const scale = 0.15
      const ex = p.x + p.vx * scale
      const ey = p.y + p.vy * scale
      ctx.beginPath()
      ctx.moveTo(p.x, p.y)
      ctx.lineTo(ex, ey)
      ctx.strokeStyle = tracked.color
      ctx.lineWidth = 2
      ctx.lineCap = 'round'
      ctx.stroke()

      const angle = Math.atan2(p.vy, p.vx)
      const headLen = 6
      ctx.beginPath()
      ctx.moveTo(ex, ey)
      ctx.lineTo(ex - headLen * Math.cos(angle - Math.PI / 6), ey - headLen * Math.sin(angle - Math.PI / 6))
      ctx.moveTo(ex, ey)
      ctx.lineTo(ex - headLen * Math.cos(angle + Math.PI / 6), ey - headLen * Math.sin(angle + Math.PI / 6))
      ctx.strokeStyle = tracked.color
      ctx.lineWidth = 2
      ctx.stroke()
    }

    if (store.showSpeedInfo) {
      ctx.font = 'bold 10px monospace'
      ctx.fillStyle = tracked.color
      ctx.textAlign = 'center'
      ctx.fillText(`${speed.toFixed(0)}`, p.x, p.y - 14)
    }
  }
}

function drawSelectionBox(ctx: CanvasRenderingContext2D) {
  if (store.selectionBox) {
    const sb = store.selectionBox
    const x = Math.min(sb.startX, sb.endX)
    const y = Math.min(sb.startY, sb.endY)
    const w = Math.abs(sb.endX - sb.startX)
    const h = Math.abs(sb.endY - sb.startY)
    ctx.fillStyle = 'rgba(96, 165, 250, 0.15)'
    ctx.fillRect(x, y, w, h)
    ctx.strokeStyle = '#60a5fa'
    ctx.lineWidth = 1.5
    ctx.setLineDash([5, 5])
    ctx.strokeRect(x, y, w, h)
    ctx.setLineDash([])
  } else if (isDragging && store.selectMode === 'box') {
    const x = Math.min(dragStart.x, dragCurrent.x)
    const y = Math.min(dragStart.y, dragCurrent.y)
    const w = Math.abs(dragCurrent.x - dragStart.x)
    const h = Math.abs(dragCurrent.y - dragStart.y)
    ctx.fillStyle = 'rgba(96, 165, 250, 0.15)'
    ctx.fillRect(x, y, w, h)
    ctx.strokeStyle = '#60a5fa'
    ctx.lineWidth = 1.5
    ctx.setLineDash([5, 5])
    ctx.strokeRect(x, y, w, h)
    ctx.setLineDash([])
  }
}

function drawModeIndicator(ctx: CanvasRenderingContext2D) {
  if (!store.trailMode) return
  ctx.fillStyle = 'rgba(239, 68, 68, 0.85)'
  ctx.fillRect(5, 5, 120, 26)
  ctx.fillStyle = '#fff'
  ctx.font = 'bold 12px sans-serif'
  ctx.textAlign = 'left'
  const modeText = store.selectMode === 'click' ? '点击选择模式' : '框选模式'
  ctx.fillText(`🔍 ${modeText}`, 12, 22)
}

function draw() {
  const ctx = canvas.value?.getContext('2d')
  if (!ctx) return

  ctx.fillStyle = '#0c1222'
  ctx.fillRect(0, 0, W, H)

  ctx.strokeStyle = '#475569'
  ctx.lineWidth = 3
  ctx.strokeRect(2, 2, W - 4, H - 4)

  ctx.strokeStyle = '#1e293b'
  ctx.lineWidth = 0.3
  for (let x = 0; x < W; x += 50) {
    ctx.beginPath()
    ctx.moveTo(x, 0)
    ctx.lineTo(x, H)
    ctx.stroke()
  }
  for (let y = 0; y < H; y += 50) {
    ctx.beginPath()
    ctx.moveTo(0, y)
    ctx.lineTo(W, y)
    ctx.stroke()
  }

  if (!store.engine) return

  const gridSize = 20
  const gw = Math.ceil(W / gridSize)
  const gh = Math.ceil(H / gridSize)
  const densityGrid = new Float32Array(gw * gh)
  for (const p of store.engine.particles) {
    const gx = Math.floor(p.x / gridSize)
    const gy = Math.floor(p.y / gridSize)
    if (gx >= 0 && gx < gw && gy >= 0 && gy < gh) {
      densityGrid[gy * gw + gx] += p.density
    }
  }
  const maxDens = Math.max(...densityGrid, 1)
  for (let gy = 0; gy < gh; gy++) {
    for (let gx = 0; gx < gw; gx++) {
      const d = densityGrid[gy * gw + gx]
      if (d > 0) {
        const alpha = Math.min(d / maxDens * 0.15, 0.15)
        ctx.fillStyle = `rgba(59, 130, 246, ${alpha})`
        ctx.fillRect(gx * gridSize, gy * gridSize, gridSize, gridSize)
      }
    }
  }

  const trackedIndices = new Set(store.engine.trackedParticles.map(t => t.particleIndex))
  const particles = store.engine.particles
  for (let i = 0; i < particles.length; i++) {
    if (trackedIndices.has(i)) continue
    const p = particles[i]
    const speed = Math.sqrt(p.vx * p.vx + p.vy * p.vy)
    const color = velocityToColor(speed)
    const radius = 4

    ctx.beginPath()
    ctx.arc(p.x, p.y, radius, 0, Math.PI * 2)
    ctx.fillStyle = color
    ctx.fill()
  }

  drawTrails(ctx)
  drawTrackedParticles(ctx)
  drawSelectionBox(ctx)
  drawModeIndicator(ctx)

  ctx.fillStyle = 'rgba(0, 0, 0, 0.6)'
  ctx.fillRect(W - 80, 5, 75, 22)
  ctx.fillStyle = '#22c55e'
  ctx.font = 'bold 12px monospace'
  ctx.fillText(`FPS: ${store.fps}`, W - 74, 20)

  ctx.fillStyle = 'rgba(0, 0, 0, 0.6)'
  ctx.fillRect(W - 120, 30, 115, 22)
  ctx.fillStyle = '#94a3b8'
  ctx.font = '11px monospace'
  ctx.fillText(`Frame: ${store.frameCount}`, W - 114, 44)

  if (store.trackedCount > 0) {
    ctx.fillStyle = 'rgba(0, 0, 0, 0.6)'
    ctx.fillRect(W - 120, 55, 115, 22)
    ctx.fillStyle = '#f472b6'
    ctx.font = '11px monospace'
    ctx.fillText(`追踪: ${store.trackedCount} 粒子`, W - 114, 69)
  }
}

let raf: number | null = null
function animate() {
  draw()
  raf = requestAnimationFrame(animate)
}

function getCanvasCoords(e: MouseEvent) {
  if (!canvas.value) return { x: 0, y: 0 }
  const rect = canvas.value.getBoundingClientRect()
  const scaleX = W / rect.width
  const scaleY = H / rect.height
  return {
    x: (e.clientX - rect.left) * scaleX,
    y: (e.clientY - rect.top) * scaleY,
  }
}

function onMouseDown(e: MouseEvent) {
  if (!store.engine || !canvas.value) return
  const { x, y } = getCanvasCoords(e)

  if (e.button === 2) {
    e.preventDefault()
    if (store.trailMode) {
      const clickedTracked = store.engine.trackedParticles.find(t => {
        const p = store.engine!.particles[t.particleIndex]
        if (!p) return false
        const dx = p.x - x
        const dy = p.y - y
        return Math.sqrt(dx * dx + dy * dy) < 15
      })
      if (clickedTracked) {
        store.removeTrackedParticle(clickedTracked.particleIndex)
      }
    }
    return
  }

  if (store.trailMode) {
    if (store.selectMode === 'box') {
      isDragging = true
      dragStart = { x, y }
      dragCurrent = { x, y }
    } else {
      store.selectParticleAt(x, y)
    }
  } else {
    store.engine.applyImpulse(x, y, 300)
  }
}

function onMouseMove(e: MouseEvent) {
  if (!isDragging) return
  const { x, y } = getCanvasCoords(e)
  dragCurrent = { x, y }
}

function onMouseUp(e: MouseEvent) {
  if (!store.engine || !isDragging) return
  isDragging = false

  if (store.trailMode && store.selectMode === 'box') {
    const { x, y } = getCanvasCoords(e)
    const dx = Math.abs(x - dragStart.x)
    const dy = Math.abs(y - dragStart.y)
    if (dx > 5 || dy > 5) {
      const box: SelectionBox = {
        startX: dragStart.x,
        startY: dragStart.y,
        endX: x,
        endY: y,
      }
      store.selectParticlesInBox(box)
    } else {
      store.selectParticleAt(x, y)
    }
  }
  store.setSelectionBox(null)
}

function onContextMenu(e: Event) {
  e.preventDefault()
}

onMounted(() => {
  animate()
})

onUnmounted(() => {
  if (raf) cancelAnimationFrame(raf)
})
</script>

<template>
  <div class="relative">
    <canvas
      ref="canvas"
      :width="W"
      :height="H"
      class="rounded-lg border border-gray-700 w-full max-w-[800px] select-none"
      :class="store.trailMode
        ? (store.selectMode === 'box' ? 'cursor-crosshair' : 'cursor-pointer')
        : 'cursor-crosshair'"
      @mousedown="onMouseDown"
      @mousemove="onMouseMove"
      @mouseup="onMouseUp"
      @mouseleave="isDragging = false"
      @contextmenu="onContextMenu"
    />
  </div>
</template>
