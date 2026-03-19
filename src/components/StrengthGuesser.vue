<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  charsetSize: {
    type: Number,
    required: true
  },
  length: {
    type: Number,
    required: true
  }
})

// Selected attack scenario
const selectedScenario = ref('standard')

// Guesses per second for each scenario
const scenarios = {
  standard: { name: 'Standard PC', speed: '10 billion/sec', gps: 10_000_000_000 },
  google: { name: 'Google Servers', speed: '1 quadrillion/sec', gps: 1_000_000_000_000_000 },
  quantum: { name: 'Quantum Computer', speed: '1 sextillion/sec', gps: 1_000_000_000_000_000_000_000 }
}

const totalCombinations = computed(() => {
  if (props.charsetSize === 0) return 0
  return Math.pow(props.charsetSize, props.length)
})

function formatTime(seconds) {
  const minute = 60
  const hour = 3600
  const day = 86400
  const year = 31536000
  const century = year * 100
  const millennium = year * 1000
  const million_years = year * 1_000_000
  const billion_years = year * 1_000_000_000
  const trillion_years = year * 1_000_000_000_000
  
  let time, color
  
  if (seconds < 0.001) {
    time = 'Instant'
    color = '#ef4444'
  } else if (seconds < 1) {
    time = `${(seconds * 1000).toFixed(0)} ms`
    color = '#ef4444'
  } else if (seconds < minute) {
    time = `${seconds.toFixed(1)} sec`
    color = '#ef4444'
  } else if (seconds < hour) {
    time = `${(seconds / minute).toFixed(1)} min`
    color = '#f59e0b'
  } else if (seconds < day) {
    time = `${(seconds / hour).toFixed(1)} hours`
    color = '#f59e0b'
  } else if (seconds < year) {
    time = `${(seconds / day).toFixed(1)} days`
    color = '#eab308'
  } else if (seconds < century) {
    time = `${(seconds / year).toFixed(1)} years`
    color = '#84cc16'
  } else if (seconds < millennium) {
    time = `${(seconds / century).toFixed(0)} centuries`
    color = '#22c55e'
  } else if (seconds < million_years) {
    time = `${(seconds / millennium).toFixed(0)} millennia`
    color = '#10b981'
  } else if (seconds < billion_years) {
    time = `${(seconds / million_years).toFixed(0)} million yrs`
    color = '#06b6d4'
  } else if (seconds < trillion_years) {
    time = `${(seconds / billion_years).toFixed(0)} billion yrs`
    color = '#8b5cf6'
  } else {
    time = `${(seconds / trillion_years).toExponential(1)} trillion yrs`
    color = '#8b5cf6'
  }
  
  return { time, color }
}

const crackResult = computed(() => {
  if (totalCombinations.value === 0) return { time: 'N/A', color: '#ef4444' }
  const gps = scenarios[selectedScenario.value].gps
  return formatTime(totalCombinations.value / gps)
})

const strengthPercent = computed(() => {
  if (totalCombinations.value <= 1) return 0
  const logCombinations = Math.log10(totalCombinations.value)
  const maxLog = 80
  return Math.min((logCombinations / maxLog) * 100, 100)
})

function formatCombinations(num) {
  if (num === 0) return '0'
  if (num < 1e6) return num.toLocaleString()
  return num.toExponential(2)
}
</script>

<template>
  <div class="stats-panel">
    <div class="stat-row">
      <span class="stat-label">Combinations</span>
      <span class="stat-value">{{ charsetSize }}<sup>{{ length }}</sup> = {{ formatCombinations(totalCombinations) }}</span>
    </div>
    <div class="strength-bar">
      <div 
        class="strength-fill" 
        :style="{ width: strengthPercent + '%', backgroundColor: crackResult.color }"
      ></div>
    </div>

    <div class="crack-section">
      <div class="crack-header">
        <span>🖥️ Time to crack</span>
        <select v-model="selectedScenario" class="scenario-select">
          <option value="standard">Standard PC (10B/sec)</option>
          <option value="google">Google Servers (1Q/sec)</option>
          <option value="quantum">Quantum Computer (1S/sec)</option>
        </select>
      </div>
      
      <div class="crack-result-display">
        <span class="crack-time" :style="{ color: crackResult.color }">{{ crackResult.time }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.stats-panel {
  background: rgba(0, 0, 0, 0.2);
  border-radius: 12px;
  padding: 16px;
  margin: 16px 0;
}

.stat-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.stat-label {
  color: rgba(255, 255, 255, 0.6);
  font-size: 13px;
}

.stat-value {
  color: #fff;
  font-family: 'Consolas', 'Monaco', monospace;
  font-size: 14px;
}

.stat-value sup {
  color: #8b5cf6;
  font-size: 11px;
}

.strength-bar {
  height: 8px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
  overflow: hidden;
  margin-bottom: 16px;
}

.strength-fill {
  height: 100%;
  border-radius: 4px;
  transition: all 0.3s;
}

.crack-section {
  margin-top: 12px;
}

.crack-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: rgba(255, 255, 255, 0.8);
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 12px;
}

.scenario-select {
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 8px;
  padding: 6px 10px;
  color: #fff;
  font-size: 12px;
  cursor: pointer;
  outline: none;
  transition: all 0.2s;
}

.scenario-select:hover {
  background: rgba(255, 255, 255, 0.15);
  border-color: rgba(255, 255, 255, 0.3);
}

.scenario-select:focus {
  border-color: #6366f1;
}

.scenario-select option {
  background: #1a1a2e;
  color: #fff;
}

.crack-result-display {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  padding: 16px;
  text-align: center;
}

.crack-time {
  font-size: 24px;
  font-weight: 700;
}
</style>
