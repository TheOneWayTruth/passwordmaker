<script setup>
import { ref } from 'vue'

const props = defineProps({
  length: {
    type: Number,
    required: true
  },
  includeUppercase: Boolean,
  includeLowercase: Boolean,
  includeNumbers: Boolean,
  includeSymbols: Boolean,
  includeEmojis: Boolean,
  includeRussian: Boolean,
  includeHiragana: Boolean,
  includeKatakana: Boolean,
  includeGreek: Boolean,
  includeHebrew: Boolean,
  includeArabic: Boolean,
  includeKorean: Boolean,
  includeThai: Boolean,
  includeMath: Boolean,
  includeCurrency: Boolean,
  includeArrows: Boolean,
  includeBraille: Boolean,
  includeRoman: Boolean,
  includeChess: Boolean,
  includeCards: Boolean,
  includeZodiac: Boolean,
  includeDingbats: Boolean
})

const emit = defineEmits([
  'update:length',
  'update:includeUppercase',
  'update:includeLowercase',
  'update:includeNumbers',
  'update:includeSymbols',
  'update:includeEmojis',
  'update:includeRussian',
  'update:includeHiragana',
  'update:includeKatakana',
  'update:includeGreek',
  'update:includeHebrew',
  'update:includeArabic',
  'update:includeKorean',
  'update:includeThai',
  'update:includeMath',
  'update:includeCurrency',
  'update:includeArrows',
  'update:includeBraille',
  'update:includeRoman',
  'update:includeChess',
  'update:includeCards',
  'update:includeZodiac',
  'update:includeDingbats'
])

const showAdvanced = ref(false)

const basicOptions = [
  { key: 'includeUppercase', label: 'Uppercase', desc: 'A-Z', icon: '🔠' },
  { key: 'includeLowercase', label: 'Lowercase', desc: 'a-z', icon: '🔡' },
  { key: 'includeNumbers', label: 'Numbers', desc: '0-9', icon: '🔢' },
  { key: 'includeSymbols', label: 'Symbols', desc: '!@#$%', icon: '🔣' },
  { key: 'includeEmojis', label: 'Emojis', desc: '😀🎉🔥', icon: '😎' },
  { key: 'includeRussian', label: 'Russian', desc: 'А-Я', icon: '🇷🇺' },
  { key: 'includeHiragana', label: 'Hiragana', desc: 'あ-ん', icon: '🇯🇵' },
  { key: 'includeKatakana', label: 'Katakana', desc: 'ア-ン', icon: '🗾' }
]

const advancedOptions = [
  { key: 'includeGreek', label: 'Greek', desc: 'Α-Ω α-ω', icon: '🇬🇷' },
  { key: 'includeHebrew', label: 'Hebrew', desc: 'א-ת', icon: '🇮🇱' },
  { key: 'includeArabic', label: 'Arabic', desc: 'ا-ي', icon: '🇸🇦' },
  { key: 'includeKorean', label: 'Korean', desc: '가-힣', icon: '🇰🇷' },
  { key: 'includeThai', label: 'Thai', desc: 'ก-ฮ', icon: '🇹🇭' },
  { key: 'includeMath', label: 'Math', desc: '∑∏∫√', icon: '➗' },
  { key: 'includeCurrency', label: 'Currency', desc: '€£¥₿', icon: '💰' },
  { key: 'includeArrows', label: 'Arrows', desc: '←→↑↓', icon: '➡️' },
  { key: 'includeBraille', label: 'Braille', desc: '⠁⠃⠉⠙', icon: '👁️' },
  { key: 'includeRoman', label: 'Roman', desc: 'Ⅰ-Ⅻ', icon: '🏛️' },
  { key: 'includeChess', label: 'Chess', desc: '♔♕♖♗', icon: '♟️' },
  { key: 'includeCards', label: 'Cards', desc: '♠♣♥♦', icon: '🃏' },
  { key: 'includeZodiac', label: 'Zodiac', desc: '♈♉♊♋', icon: '⭐' },
  { key: 'includeDingbats', label: 'Dingbats', desc: '✿❀✦✧', icon: '✨' }
]

function toggle(key) {
  emit(`update:${key}`, !props[key])
}
</script>

<template>
  <div class="controls">
    <div class="length-control">
      <label>
        <span>Password Length: <strong>{{ length }}</strong></span>
        <input 
          type="range" 
          :value="length"
          @input="emit('update:length', Number($event.target.value))"
          min="4" 
          max="64" 
          class="slider"
        />
      </label>
    </div>

    <div class="options">
      <label 
        v-for="opt in basicOptions" 
        :key="opt.key" 
        class="option"
        :class="{ active: props[opt.key] }"
      >
        <input 
          type="checkbox" 
          :checked="props[opt.key]"
          @change="toggle(opt.key)"
        />
        <span class="checkmark"></span>
        <span class="option-icon">{{ opt.icon }}</span>
        <span class="option-text">
          <span class="option-label">{{ opt.label }}</span>
          <span class="option-desc">{{ opt.desc }}</span>
        </span>
      </label>
    </div>

    <button 
      class="expand-btn" 
      @click="showAdvanced = !showAdvanced"
      :class="{ expanded: showAdvanced }"
    >
      <span class="expand-icon">▲</span>
      <span>{{ showAdvanced ? 'Hide' : 'Show' }} Advanced Options</span>
    </button>

    <div class="advanced-options" :class="{ visible: showAdvanced }">
      <div class="options">
        <label 
          v-for="opt in advancedOptions" 
          :key="opt.key" 
          class="option"
          :class="{ active: props[opt.key] }"
        >
          <input 
            type="checkbox" 
            :checked="props[opt.key]"
            @change="toggle(opt.key)"
          />
          <span class="checkmark"></span>
          <span class="option-icon">{{ opt.icon }}</span>
          <span class="option-text">
            <span class="option-label">{{ opt.label }}</span>
            <span class="option-desc">{{ opt.desc }}</span>
          </span>
        </label>
      </div>
    </div>
  </div>
</template>

<style scoped>
.controls {
  margin-bottom: 24px;
}

.length-control {
  margin-bottom: 24px;
}

.length-control label {
  display: block;
  color: rgba(255, 255, 255, 0.8);
  font-size: 14px;
}

.length-control span {
  display: block;
  margin-bottom: 12px;
}

.length-control strong {
  color: #6366f1;
  font-size: 18px;
}

.slider {
  width: 100%;
  height: 8px;
  -webkit-appearance: none;
  appearance: none;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
  outline: none;
}

.slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 24px;
  height: 24px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.4);
  transition: transform 0.2s;
}

.slider::-webkit-slider-thumb:hover {
  transform: scale(1.1);
}

.options {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.option {
  display: flex;
  align-items: center;
  gap: 10px;
  color: rgba(255, 255, 255, 0.8);
  font-size: 14px;
  cursor: pointer;
  padding: 10px 12px;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  transition: all 0.2s;
  border: 1px solid transparent;
}

.option:hover {
  background: rgba(255, 255, 255, 0.08);
}

.option.active {
  background: rgba(99, 102, 241, 0.1);
  border-color: rgba(99, 102, 241, 0.3);
}

.option input[type="checkbox"] {
  display: none;
}

.checkmark {
  width: 18px;
  height: 18px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 5px;
  position: relative;
  transition: all 0.2s;
  flex-shrink: 0;
}

.option input:checked + .checkmark {
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  border-color: transparent;
}

.option input:checked + .checkmark::after {
  content: '✓';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: #fff;
  font-size: 11px;
  font-weight: bold;
}

.option-icon {
  font-size: 16px;
}

.option-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.option-label {
  font-size: 13px;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.9);
}

.option-desc {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.4);
}

.expand-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px;
  margin-top: 16px;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  color: rgba(255, 255, 255, 0.6);
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
}

.expand-btn:hover {
  background: rgba(255, 255, 255, 0.06);
  color: rgba(255, 255, 255, 0.8);
}

.expand-icon {
  transition: transform 0.3s;
  font-size: 10px;
}

.expand-btn.expanded .expand-icon {
  transform: rotate(180deg);
}

.advanced-options {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease-out, margin-top 0.3s;
  margin-top: 0;
}

.advanced-options.visible {
  max-height: 500px;
  margin-top: 16px;
}

@media (max-width: 480px) {
  .options {
    grid-template-columns: 1fr;
  }
  
  .advanced-options.visible {
    max-height: 800px;
  }
}
</style>
