<script setup>
import { ref } from 'vue'

const props = defineProps({
  modelValue: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue'])

const copied = ref(false)

async function copyToClipboard() {
  if (props.modelValue) {
    await navigator.clipboard.writeText(props.modelValue)
    copied.value = true
    setTimeout(() => copied.value = false, 2000)
  }
}
</script>

<template>
  <div class="password-input-container">
    <div class="password-display">
      <input 
        type="text" 
        :value="modelValue" 
        readonly 
        class="password-input"
        placeholder="Click generate to create password"
      />
      <button @click="copyToClipboard" class="copy-btn" :class="{ copied }">
        <span v-if="copied">✓</span>
        <span v-else>📋</span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.password-display {
  display: flex;
  gap: 12px;
}

.password-input {
  flex: 1;
  background: rgba(0, 0, 0, 0.3);
  border: 2px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  padding: 16px 20px;
  font-size: 18px;
  font-family: 'Consolas', 'Monaco', monospace;
  color: #fff;
  letter-spacing: 1px;
  outline: none;
  transition: border-color 0.3s;
}

.password-input:focus {
  border-color: #6366f1;
}

.copy-btn {
  background: rgba(99, 102, 241, 0.2);
  border: 2px solid rgba(99, 102, 241, 0.3);
  border-radius: 12px;
  width: 56px;
  cursor: pointer;
  font-size: 20px;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.copy-btn:hover {
  background: rgba(99, 102, 241, 0.4);
  border-color: #6366f1;
}

.copy-btn.copied {
  background: rgba(34, 197, 94, 0.3);
  border-color: #22c55e;
}
</style>
