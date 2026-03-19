<script setup>
import { ref, computed } from 'vue'
import PasswordInput from './components/PasswordInput.vue'
import PasswordOptions from './components/PasswordOptions.vue'
import StrengthGuesser from './components/StrengthGuesser.vue'
import CodeChaos from './components/CodeChaos.vue'

const password = ref('')
const length = ref(16)
const includeUppercase = ref(true)
const includeLowercase = ref(true)
const includeNumbers = ref(true)
const includeSymbols = ref(true)
const includeEmojis = ref(false)
const includeRussian = ref(false)
const includeHiragana = ref(false)
const includeKatakana = ref(false)
// Advanced options
const includeGreek = ref(false)
const includeHebrew = ref(false)
const includeArabic = ref(false)
const includeKorean = ref(false)
const includeThai = ref(false)
const includeMath = ref(false)
const includeCurrency = ref(false)
const includeArrows = ref(false)
const includeBraille = ref(false)
const includeRoman = ref(false)
const includeChess = ref(false)
const includeCards = ref(false)
const includeZodiac = ref(false)
const includeDingbats = ref(false)
// Code Chaos options (dropdown selections)
const selectedBrackets = ref('')
const selectedTerminator = ref('')
const selectedWhitespace = ref('')
const selectedKeyword = ref('')
const selectedRegex = ref('')
const selectedSql = ref('')
const selectedEscape = ref('')
const selectedNull = ref('')

// Character sets
const charsets = {
  uppercase: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ',
  lowercase: 'abcdefghijklmnopqrstuvwxyz',
  numbers: '0123456789',
  symbols: '!@#$%^&*()_+-=[]{}|;:,.<>?',
  emojis: '😀😁😂🤣😃😄😅😆😉😊😋😎😍😘🥰😗😙🥲😚🤗🤩🤔🤨😐😑😶🙄😏😣😥😮🤐😯😪😫🥱😴😌😛😜😝🤤😒😓😔😕🙃🤑😲☹🙁😖😞😟😤😢😭😦😧😨😩🤯😬😰😱🥵🥶😳🤪😵🥴😠😡🤬😷🤒🤕🤢🤮🤧😇🥳🥸🤠🤡🤥🤫🤭🧐🤓💀👻👽🤖💩😺😸😹😻😼😽🙀😿😾🔥⭐🌟✨💫🎉🎊🎁🎈💎🔑🔒🔓💡💰💵💸🚀✈️🛸🌈☀️🌙⚡🔋💻📱🎮🎲🎯🏆🥇🎵🎶❤️🧡💛💚💙💜🖤🤍🤎💔💯✅❌⚠️🔴🟠🟡🟢🔵🟣⚫⚪🟤',
  russian: 'АБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯабвгдеёжзийклмнопрстуфхцчшщъыьэюя',
  hiragana: 'あいうえおかきくけこさしすせそたちつてとなにぬねのはひふへほまみむめもやゆよらりるれろわをんがぎぐげござじずぜぞだぢづでどばびぶべぼぱぴぷぺぽ',
  katakana: 'アイウエオカキクケコサシスセソタチツテトナニヌネノハヒフヘホマミムメモヤユヨラリルレロワヲンガギグゲゴザジズゼゾダヂヅデドバビブベボパピプペポ',
  greek: 'ΑΒΓΔΕΖΗΘΙΚΛΜΝΞΟΠΡΣΤΥΦΧΨΩαβγδεζηθικλμνξοπρστυφχψω',
  hebrew: 'אבגדהוזחטיכלמנסעפצקרשת',
  arabic: 'ابتثجحخدذرزسشصضطظعغفقكلمنهوي',
  korean: '가나다라마바사아자차카타파하',
  thai: 'กขฃคฅฆงจฉชซฌญฎฏฐฑฒณดตถทธนบปผฝพฟภมยรลวศษสหฬอฮ',
  math: '∑∏∫∂∆∇√∞±≠≈≤≥∈∉⊂⊃∪∩∧∨¬∀∃÷×',
  currency: '$€£¥₹₽₿¢₩₪₫฿₴₦₲₡₵',
  arrows: '←→↑↓↔↕↖↗↘↙⇐⇒⇑⇓⇔⇕➜➡➢➣➤',
  braille: '⠁⠂⠃⠄⠅⠆⠇⠈⠉⠊⠋⠌⠍⠎⠏⠐⠑⠒⠓⠔⠕⠖⠗⠘⠙⠚⠛⠜⠝⠞⠟⠠⠡⠢⠣⠤⠥⠦⠧⠨⠩⠪⠫⠬⠭⠮⠯⠰⠱⠲⠳⠴⠵⠶⠷⠸⠹⠺⠻⠼⠽⠾⠿',
  roman: 'ⅠⅡⅢⅣⅤⅥⅦⅧⅨⅩⅪⅫⅰⅱⅲⅳⅴⅵⅶⅷⅸⅹⅺⅻ',
  chess: '♔♕♖♗♘♙♚♛♜♝♞♟',
  cards: '♠♣♥♦♤♧♡♢🂠🂡🂢🂣🂤🂥🂦🂧🂨🂩🂪🂫🂭🂮🃁🃂🃃🃄🃅🃆🃇🃈🃉🃊🃋🃍🃎🃑🃒🃓🃔🃕🃖🃗🃘🃙🃚🃛🃝🃞',
  zodiac: '♈♉♊♋♌♍♎♏♐♑♒♓',
  dingbats: '✿❀❁❂❃❄❅❆❇❈❉❊❋✦✧✩✪✫✬✭✮✯✰✱✲✳✴✵✶✷✸✹✺✻✼✽✾'
}

const charsetSize = computed(() => {
  let size = 0
  if (includeUppercase.value) size += charsets.uppercase.length
  if (includeLowercase.value) size += charsets.lowercase.length
  if (includeNumbers.value) size += charsets.numbers.length
  if (includeSymbols.value) size += charsets.symbols.length
  if (includeEmojis.value) size += [...charsets.emojis].length
  if (includeRussian.value) size += charsets.russian.length
  if (includeHiragana.value) size += charsets.hiragana.length
  if (includeKatakana.value) size += charsets.katakana.length
  if (includeGreek.value) size += charsets.greek.length
  if (includeHebrew.value) size += charsets.hebrew.length
  if (includeArabic.value) size += charsets.arabic.length
  if (includeKorean.value) size += charsets.korean.length
  if (includeThai.value) size += charsets.thai.length
  if (includeMath.value) size += charsets.math.length
  if (includeCurrency.value) size += charsets.currency.length
  if (includeArrows.value) size += [...charsets.arrows].length
  if (includeBraille.value) size += charsets.braille.length
  if (includeRoman.value) size += charsets.roman.length
  if (includeChess.value) size += charsets.chess.length
  if (includeCards.value) size += [...charsets.cards].length
  if (includeZodiac.value) size += charsets.zodiac.length
  if (includeDingbats.value) size += charsets.dingbats.length
  // Count chaos injections (each selected adds its sequence length to effective charset)
  if (selectedBrackets.value) size += selectedBrackets.value.length
  if (selectedTerminator.value) size += selectedTerminator.value.length
  if (selectedWhitespace.value) size += selectedWhitespace.value.length
  if (selectedKeyword.value) size += selectedKeyword.value.length
  if (selectedRegex.value) size += selectedRegex.value.length
  if (selectedSql.value) size += selectedSql.value.length
  if (selectedEscape.value) size += selectedEscape.value.length
  if (selectedNull.value) size += selectedNull.value.length
  return size
})

// Helper: insert string at random position
function insertAtRandom(str, toInsert) {
  const pos = Math.floor(Math.random() * (str.length + 1))
  return str.slice(0, pos) + toInsert + str.slice(pos)
}

// Helper: insert brackets (wraps a portion of the string)
function insertBrackets(str, bracketPair) {
  if (str.length < 2) return bracketPair[0] + str + bracketPair[1]
  const chars = [...str]
  const start = Math.floor(Math.random() * (chars.length - 1))
  const end = start + 1 + Math.floor(Math.random() * (chars.length - start - 1))
  return chars.slice(0, start).join('') + 
         bracketPair[0] + 
         chars.slice(start, end).join('') + 
         bracketPair[1] + 
         chars.slice(end).join('')
}

function generatePassword() {
  let chars = ''
  if (includeUppercase.value) chars += charsets.uppercase
  if (includeLowercase.value) chars += charsets.lowercase
  if (includeNumbers.value) chars += charsets.numbers
  if (includeSymbols.value) chars += charsets.symbols
  if (includeEmojis.value) chars += charsets.emojis
  if (includeRussian.value) chars += charsets.russian
  if (includeHiragana.value) chars += charsets.hiragana
  if (includeKatakana.value) chars += charsets.katakana
  if (includeGreek.value) chars += charsets.greek
  if (includeHebrew.value) chars += charsets.hebrew
  if (includeArabic.value) chars += charsets.arabic
  if (includeKorean.value) chars += charsets.korean
  if (includeThai.value) chars += charsets.thai
  if (includeMath.value) chars += charsets.math
  if (includeCurrency.value) chars += charsets.currency
  if (includeArrows.value) chars += charsets.arrows
  if (includeBraille.value) chars += charsets.braille
  if (includeRoman.value) chars += charsets.roman
  if (includeChess.value) chars += charsets.chess
  if (includeCards.value) chars += charsets.cards
  if (includeZodiac.value) chars += charsets.zodiac
  if (includeDingbats.value) chars += charsets.dingbats

  if (chars === '') {
    password.value = ''
    return
  }

  // Convert to array to handle multi-byte characters (emojis)
  const charArray = [...chars]
  
  // Step 1: Generate base password from charset
  let result = ''
  const array = new Uint32Array(length.value)
  crypto.getRandomValues(array)
  
  for (let i = 0; i < length.value; i++) {
    result += charArray[array[i] % charArray.length]
  }
  
  // Step 2: Inject chaos elements into the password
  // Brackets wrap a portion
  if (selectedBrackets.value) {
    result = insertBrackets(result, [...selectedBrackets.value])
  }
  
  // Other chaos elements get inserted at random positions
  if (selectedTerminator.value) {
    result = insertAtRandom(result, selectedTerminator.value)
  }
  if (selectedWhitespace.value) {
    result = insertAtRandom(result, selectedWhitespace.value)
  }
  if (selectedKeyword.value) {
    result = insertAtRandom(result, selectedKeyword.value)
  }
  if (selectedRegex.value) {
    result = insertAtRandom(result, selectedRegex.value)
  }
  if (selectedSql.value) {
    result = insertAtRandom(result, selectedSql.value)
  }
  if (selectedEscape.value) {
    result = insertAtRandom(result, selectedEscape.value)
  }
  if (selectedNull.value) {
    result = insertAtRandom(result, selectedNull.value)
  }
  
  password.value = result
}

// Generate initial password
generatePassword()
</script>

<template>
  <div class="container">
    <div class="layout">
      <!-- Left Panel - Code Chaos (desktop only) -->
      <div class="panel panel-chaos">
        <div class="card">
          <CodeChaos
            v-model:selected-brackets="selectedBrackets"
            v-model:selected-terminator="selectedTerminator"
            v-model:selected-whitespace="selectedWhitespace"
            v-model:selected-keyword="selectedKeyword"
            v-model:selected-regex="selectedRegex"
            v-model:selected-sql="selectedSql"
            v-model:selected-escape="selectedEscape"
            v-model:selected-null="selectedNull"
            :always-open="true"
          />
        </div>
      </div>

      <!-- Center Panel - Password Generator -->
      <div class="panel panel-center">
        <div class="card">
          <div class="header">
            <div class="icon">🔐</div>
            <h1>Password Generator</h1>
            <p class="subtitle">Generate secure, random passwords instantly</p>
          </div>

          <PasswordInput v-model="password" />

          <StrengthGuesser 
            v-if="password" 
            :charset-size="charsetSize" 
            :length="length" 
          />

          <button @click="generatePassword" class="generate-btn">
            <span>⚡</span> Generate Password
          </button>
        </div>
      </div>

      <!-- Right Panel - Character Sets -->
      <div class="panel panel-right">
        <div class="card">
          <h2 class="panel-title">🎨 Character Sets</h2>
          <PasswordOptions
            v-model:length="length"
            v-model:include-uppercase="includeUppercase"
            v-model:include-lowercase="includeLowercase"
            v-model:include-numbers="includeNumbers"
            v-model:include-symbols="includeSymbols"
            v-model:include-emojis="includeEmojis"
            v-model:include-russian="includeRussian"
            v-model:include-hiragana="includeHiragana"
            v-model:include-katakana="includeKatakana"
            v-model:include-greek="includeGreek"
            v-model:include-hebrew="includeHebrew"
            v-model:include-arabic="includeArabic"
            v-model:include-korean="includeKorean"
            v-model:include-thai="includeThai"
            v-model:include-math="includeMath"
            v-model:include-currency="includeCurrency"
            v-model:include-arrows="includeArrows"
            v-model:include-braille="includeBraille"
            v-model:include-roman="includeRoman"
            v-model:include-chess="includeChess"
            v-model:include-cards="includeCards"
            v-model:include-zodiac="includeZodiac"
            v-model:include-dingbats="includeDingbats"
          />
        </div>

        <div class="card card-chaos-mobile">
          <CodeChaos
            v-model:selected-brackets="selectedBrackets"
            v-model:selected-terminator="selectedTerminator"
            v-model:selected-whitespace="selectedWhitespace"
            v-model:selected-keyword="selectedKeyword"
            v-model:selected-regex="selectedRegex"
            v-model:selected-sql="selectedSql"
            v-model:selected-escape="selectedEscape"
            v-model:selected-null="selectedNull"
            :always-open="false"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.container {
  min-height: 100vh;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
  padding: 40px 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.layout {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 24px;
  width: 100%;
  max-width: 100%;
  align-items: start;
}

.panel {
  display: flex;
  flex-direction: column;
  gap: 24px;
  min-width: 0;
}

.panel-chaos {
  position: sticky;
  top: 40px;
  min-width: 400px;
}

.panel-center {
  position: sticky;
  top: 40px;
  min-width: 400px;
}

.panel-right {
  min-width: 400px;
}

.card {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
  border-radius: 24px;
  padding: 32px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
}

.panel-title {
  color: #fff;
  font-size: 18px;
  font-weight: 600;
  margin: 0 0 20px 0;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.header {
  text-align: center;
  margin-bottom: 32px;
}

.icon {
  font-size: 48px;
  margin-bottom: 16px;
}

h1 {
  color: #fff;
  font-size: 28px;
  font-weight: 700;
  margin: 0 0 8px 0;
}

.subtitle {
  color: rgba(255, 255, 255, 0.6);
  font-size: 14px;
  margin: 0;
}

.generate-btn {
  width: 100%;
  padding: 18px;
  background: linear-gradient(135deg, #6366f1, #8b5cf6);
  border: none;
  border-radius: 14px;
  color: #fff;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: all 0.3s;
  box-shadow: 0 10px 30px rgba(99, 102, 241, 0.3);
  margin-top: 24px;
}

.generate-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 15px 40px rgba(99, 102, 241, 0.4);
}

.generate-btn:active {
  transform: translateY(0);
}

/* Desktop: show chaos panel on left, hide mobile version */
.panel-chaos {
  display: block;
}

.card-chaos-mobile {
  display: none;
}

/* < 1500px: 2 columns - Password | Character Sets + Code Chaos */
@media (max-width: 1500px) {
  .layout {
    grid-template-columns: 1fr 1fr;
    max-width: 1000px;
  }
  
  .panel-chaos {
    display: none;
  }

  .card-chaos-mobile {
    display: block;
  }

  .panel-center,
  .panel-right {
    min-width: 0;
  }
}

/* < 1000px: 1 column - everything stacked */
@media (max-width: 1000px) {
  .layout {
    grid-template-columns: 1fr;
    max-width: 600px;
  }
  
  .panel-center {
    position: static;
  }
}

/* Mobile */
@media (max-width: 480px) {
  .container {
    padding: 20px;
  }
  
  .card {
    padding: 24px;
  }
  
  h1 {
    font-size: 24px;
  }
}
</style>
