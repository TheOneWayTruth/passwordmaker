<script setup>
import { ref } from 'vue'

const props = defineProps({
  selectedBrackets: String,
  selectedTerminator: String,
  selectedWhitespace: String,
  selectedKeyword: String,
  selectedRegex: String,
  selectedSql: String,
  selectedEscape: String,
  selectedNull: String,
  alwaysOpen: Boolean
})

const emit = defineEmits([
  'update:selectedBrackets',
  'update:selectedTerminator',
  'update:selectedWhitespace',
  'update:selectedKeyword',
  'update:selectedRegex',
  'update:selectedSql',
  'update:selectedEscape',
  'update:selectedNull'
])

const showSection = ref(false)

const bracketOptions = [
  { value: '', label: 'None' },
  { value: '()', label: '( )' },
  { value: '[]', label: '[ ]' },
  { value: '{}', label: '{ }' },
  { value: '<>', label: '< >' },
  { value: '〈〉', label: '〈 〉' },
  { value: '「」', label: '「 」' },
  { value: '【】', label: '【 】' },
  { value: '⟨⟩', label: '⟨ ⟩' }
]

const terminatorOptions = [
  { value: '', label: 'None' },
  { value: ';', label: ';' },
  { value: "';", label: "'" + ";" },
  { value: '";', label: '";' },
  { value: '`;', label: '`;' },
  { value: '; --', label: '; --' },
  { value: "';--", label: "';--" }
]

const whitespaceOptions = [
  { value: '', label: 'None' },
  { value: '\\n', label: '\\n' },
  { value: '\\r', label: '\\r' },
  { value: '\\t', label: '\\t' },
  { value: '\\r\\n', label: '\\r\\n' },
  { value: '\\x0a', label: '\\x0a' }
]

const keywordOptions = [
  { value: '', label: 'None' },
  { value: 'END', label: 'END' },
  { value: 'NULL', label: 'NULL' },
  { value: 'DROP', label: 'DROP' },
  { value: 'TRUNCATE', label: 'TRUNCATE' },
  { value: 'DELETE', label: 'DELETE' },
  { value: 'SHUTDOWN', label: 'SHUTDOWN' }
]

const regexOptions = [
  { value: '', label: 'None' },
  { value: '^$', label: '^$' },
  { value: '.*', label: '.*' },
  { value: '.+', label: '.+' },
  { value: '\\d+', label: '\\d+' },
  { value: '\\w+', label: '\\w+' },
  { value: '(?:)', label: '(?:)' },
  { value: '(.*?)', label: '(.*?)' }
]

const sqlOptions = [
  { value: '', label: 'None' },
  { value: "' OR '1'='1", label: "' OR '1'='1" },
  { value: "' OR 1=1--", label: "' OR 1=1--" },
  { value: "'; DROP TABLE", label: "'; DROP TABLE" },
  { value: "' UNION SELECT", label: "' UNION SELECT" },
  { value: "admin'--", label: "admin'--" }
]

const escapeOptions = [
  { value: '', label: 'None' },
  { value: '\\x00', label: '\\x00' },
  { value: '\\u0000', label: '\\u0000' },
  { value: '\\0', label: '\\0' },
  { value: '\\\\', label: '\\\\' },
  { value: '\\"', label: '\\"' },
  { value: "\\'", label: "\\'" }
]

const nullOptions = [
  { value: '', label: 'None' },
  { value: '%00', label: '%00' },
  { value: '\\0', label: '\\0' },
  { value: 'NULL', label: 'NULL' },
  { value: '%2500', label: '%2500' }
]

const chaosOptions = [
  { key: 'selectedBrackets', label: 'Brackets', icon: '🔗', options: bracketOptions },
  { key: 'selectedTerminator', label: 'Terminators', icon: '💉', options: terminatorOptions },
  { key: 'selectedWhitespace', label: 'Whitespace', icon: '↵', options: whitespaceOptions },
  { key: 'selectedKeyword', label: 'Keywords', icon: '🛑', options: keywordOptions },
  { key: 'selectedRegex', label: 'Regex', icon: '🎯', options: regexOptions },
  { key: 'selectedSql', label: 'SQL Chaos', icon: '🗃️', options: sqlOptions },
  { key: 'selectedEscape', label: 'Escapes', icon: '🚪', options: escapeOptions },
  { key: 'selectedNull', label: 'Null Bytes', icon: '💀', options: nullOptions }
]
</script>

<template>
  <div class="chaos-section" :class="{ 'always-open': alwaysOpen }">
    <button 
      v-if="!alwaysOpen"
      class="chaos-toggle" 
      @click="showSection = !showSection"
      :class="{ active: showSection }"
    >
      <span class="chaos-icon">🔥</span>
      <span class="chaos-title">Code Chaos Mode</span>
      <span class="chaos-badge">Break Everything</span>
      <span class="expand-arrow" :class="{ expanded: showSection }">▼</span>
    </button>
    <h2 v-else class="chaos-header-static">
      <span class="header-icon">🔥</span> Code Chaos
    </h2>

    <div class="chaos-content" :class="{ visible: showSection || alwaysOpen }">
      <p v-if="!alwaysOpen" class="chaos-warning">
        ⚠️ Inject chaos sequences INTO the password at random positions
      </p>
      
      <div class="chaos-options">
        <div 
          v-for="opt in chaosOptions" 
          :key="opt.key" 
          class="chaos-option"
          :class="{ active: props[opt.key] }"
        >
          <div class="option-header">
            <span class="option-icon">{{ opt.icon }}</span>
            <span class="option-label">{{ opt.label }}</span>
          </div>
          <select 
            :value="props[opt.key]"
            @change="emit(`update:${opt.key}`, ($event.target).value)"
            class="chaos-select"
          >
            <option 
              v-for="choice in opt.options" 
              :key="choice.value" 
              :value="choice.value"
            >
              {{ choice.label }}
            </option>
          </select>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.chaos-section {
  margin-bottom: 0;
}

.chaos-section.always-open {
  margin-bottom: 0;
}

.chaos-header-static {
  color: #fff;
  font-size: 18px;
  font-weight: 600;
  margin: 0 0 20px 0;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(239, 68, 68, 0.3);
  display: flex;
  align-items: center;
  gap: 8px;
}

.header-icon {
  font-size: 20px;
}

.chaos-toggle {
  width: 100%;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 14px 16px;
  background: linear-gradient(135deg, rgba(239, 68, 68, 0.1), rgba(249, 115, 22, 0.1));
  border: 1px solid rgba(239, 68, 68, 0.2);
  border-radius: 12px;
  color: #fff;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.chaos-toggle:hover {
  background: linear-gradient(135deg, rgba(239, 68, 68, 0.2), rgba(249, 115, 22, 0.2));
  border-color: rgba(239, 68, 68, 0.4);
}

.chaos-toggle.active {
  background: linear-gradient(135deg, rgba(239, 68, 68, 0.25), rgba(249, 115, 22, 0.25));
  border-color: rgba(239, 68, 68, 0.5);
}

.chaos-icon {
  font-size: 20px;
}

.chaos-title {
  font-weight: 600;
  flex: 1;
  text-align: left;
}

.chaos-badge {
  background: linear-gradient(135deg, #ef4444, #f97316);
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.expand-arrow {
  font-size: 12px;
  transition: transform 0.3s ease;
  opacity: 0.7;
}

.expand-arrow.expanded {
  transform: rotate(180deg);
}

.chaos-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease, padding 0.4s ease, opacity 0.3s ease;
  opacity: 0;
  background: rgba(239, 68, 68, 0.05);
  border-radius: 0 0 12px 12px;
  margin-top: -4px;
  padding: 0 16px;
}

.always-open .chaos-content {
  background: transparent;
  margin-top: 0;
  padding: 0;
  border-radius: 0;
}

.chaos-content.visible {
  max-height: 800px;
  padding: 16px;
  opacity: 1;
  border: 1px solid rgba(239, 68, 68, 0.15);
  border-top: none;
}

.always-open .chaos-content.visible {
  border: none;
  padding: 0;
}

.chaos-warning {
  color: #fca5a5;
  font-size: 12px;
  margin-bottom: 16px;
  padding: 10px;
  background: rgba(239, 68, 68, 0.1);
  border-radius: 8px;
  border-left: 3px solid #ef4444;
}

.chaos-options {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.chaos-option {
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 12px;
  background: rgba(239, 68, 68, 0.08);
  border: 1px solid rgba(239, 68, 68, 0.15);
  border-radius: 10px;
  transition: all 0.2s ease;
}

.chaos-option.active {
  background: rgba(239, 68, 68, 0.15);
  border-color: rgba(239, 68, 68, 0.4);
}

.chaos-option:hover {
  border-color: rgba(239, 68, 68, 0.3);
}

.option-header {
  display: flex;
  align-items: center;
  gap: 8px;
}

.option-icon {
  font-size: 16px;
  flex-shrink: 0;
}

.option-label {
  font-size: 13px;
  color: #fff;
  font-weight: 500;
}

.chaos-select {
  width: 100%;
  padding: 10px 12px;
  background: rgba(0, 0, 0, 0.3);
  border: 1px solid rgba(239, 68, 68, 0.25);
  border-radius: 8px;
  color: #fff;
  font-size: 13px;
  cursor: pointer;
}

.chaos-select:hover {
  border-color: rgba(239, 68, 68, 0.5);
}

.chaos-select:focus {
  outline: none;
  border-color: #ef4444;
  box-shadow: 0 0 0 2px rgba(239, 68, 68, 0.2);
}

.chaos-select option {
  background: #1a1a2e;
  color: #fff;
}

/* Mobile - single column */
@media (max-width: 600px) {
  .chaos-section:not(.always-open) .chaos-options {
    grid-template-columns: 1fr;
  }
}
</style>
  