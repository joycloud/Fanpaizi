<script setup>
import { ref, reactive, computed } from 'vue'

/**
 * 《甄嬛傳》劇中出場嬪妃名冊
 * - name：封號（牌子上顯示的字）
 * - rank：位分（皇后／貴妃／妃／嬪／貴人／常在／答應）
 * - who：本名或全稱，hover 時顯示於 title
 * - tier：位分階級（5=最高，0=太監，用來決定牌身樣式）
 * - flipped：當前是否翻面（true=顯示背面「幸」字）
 * - _o：原始排序索引，供未來排序用
 */
const list = reactive([
  { name: '純元', rank: '皇后', who: '純元皇后',       tier: 5 },
  { name: '宜修', rank: '皇后', who: '烏拉那拉·宜修', tier: 5 },
  { name: '熹',   rank: '貴妃', who: '甄嬛',           tier: 4 },
  { name: '華',   rank: '妃',   who: '年世蘭',         tier: 4 },
  { name: '端',   rank: '妃',   who: '齊月賓',         tier: 4 },
  { name: '敬',   rank: '妃',   who: '馮若昭',         tier: 4 },
  { name: '齊',   rank: '妃',   who: '李氏',           tier: 4 },
  { name: '惠',   rank: '妃',   who: '沈眉莊',         tier: 4 },
  { name: '鸝',   rank: '妃',   who: '安陵容',         tier: 4 },
  { name: '襄',   rank: '嬪',   who: '曹琴默',         tier: 3 },
  { name: '寧',   rank: '嬪',   who: '葉瀾依',         tier: 3 },
  { name: '麗',   rank: '嬪',   who: '麗嬪',           tier: 3 },
  { name: '祺',   rank: '貴人', who: '瓜爾佳·文鴛',   tier: 2 },
  { name: '欣',   rank: '貴人', who: '欣貴人',         tier: 2 },
  { name: '瑛',   rank: '貴人', who: '瑛貴人',         tier: 2 },
  { name: '富察', rank: '貴人', who: '富察·儀欣',     tier: 2 },
  { name: '沈',   rank: '貴人', who: '沈貴人',         tier: 2 },
  { name: '淳',   rank: '常在', who: '淳兒',           tier: 1 },
  { name: '夏',   rank: '常在', who: '夏冬春',         tier: 1 },
  { name: '康',   rank: '常在', who: '康常在',         tier: 1 },
  { name: '余',   rank: '答應', who: '余答應',         tier: 1 },
  // 蘇培盛為敬事房總管太監，非嬪妃，tier=0 套用特殊灰素牌樣式，純屬彩蛋
  { name: '蘇培盛', rank: '', who: '敬事房總管太監', tier: 0 },
].map((c, i) => ({ ...c, flipped: false, _o: i })))

// 當前被選中的牌子索引（null 表示尚未抽牌）
const chosenIndex = ref(null)
// 是否被退牌（true = 皇上今夜不翻此牌）
const rejected = ref(false)
// 是否正在執行翻牌流程（包含 2 秒等待 + 跑馬燈）
const drawing = ref(false)
// 跑馬燈是否正在快速輪播中（用來切換動畫速度）
const spinning = ref(false)

/**
 * 退牌話語庫：比照劇情口吻，共 6 句，隨機取一
 * - lead：開頭說話人（聖旨欄上方的小字）
 * - text：接在封號後的說法
 */
const rejectMsgs = [
  { lead: '敬事房回稟', text: '的牌子落了灰，今夜不必了 — 撤下' },
  { lead: '蘇培盛躬身', text: '的牌子？喲，這牌子蒙了塵，奴才這就撤下去' },
  { lead: '皇上擺手',   text: '？今兒乏了，都歇了吧' },
  { lead: '皇上口諭',   text: '不必了，朕今夜要批奏摺' },
  { lead: '皇上起駕',   text: '先擱著 — 朕自個兒去趟碎玉軒' },
  { lead: '敬事房回稟', text: '近日身子不爽利，今夜免了請皇上恕罪' },
]
// 當前顯示的退牌訊息（reactive 以便聖旨欄即時更新）
const rejectMsg = reactive({ lead: '敬事房回稟', text: '' })

// 目前展示的牌子順序（預留給未來排序功能擴充）
const ordered = computed(() => list)
// 當前被選中的牌子物件，未抽牌時為 null
const chosen = computed(() => (chosenIndex.value === null ? null : list[chosenIndex.value]))

/**
 * 重置所有狀態：收回全部牌子、清除選中與退牌記錄
 * 對應「收牌」按鈕
 */
function reset() {
  drawing.value = false
  spinning.value = false
  chosenIndex.value = null
  rejected.value = false
  list.forEach(c => (c.flipped = false))
}

/**
 * 手動點牌：點擊單張牌子將其翻面
 * - 翻牌流程進行中時不允許手動點牌
 * - 同一時間只能翻開一張，點新牌會讓上一張自動歸位
 * - 再次點同一張則將其收回
 */
function flipOne(i) {
  if (drawing.value) return
  chosenIndex.value = null
  rejected.value = false
  const willOpen = !list[i].flipped
  list.forEach((c, j) => { c.flipped = j === i ? willOpen : false })
}

/**
 * 隨機翻牌主流程：
 * 1. 按下後立即歸位所有牌子
 * 2. 等待 2 秒（呈牌準備儀式感）
 * 3. 啟動跑馬燈：依序快速翻開各牌（先快後慢，模擬減速定格）
 * 4. 最終定格於隨機選中的牌，牌子以慢轉呈現
 * 5. 20% 機率被退牌：隨機選一句退牌話語顯示於聖旨欄
 */
function draw() {
  drawing.value = true
  chosenIndex.value = null
  rejected.value = false
  // 立即歸位（不等轉場），確保 2 秒延遲是準的
  list.forEach(c => (c.flipped = false))

  const pick = Math.floor(Math.random() * list.length)
  let step = 0, prev = -1
  // 繞超過一圈多才定格，避免轉太快讓人看不清楚
  const total = list.length + pick + 2

  // 遞迴計時器：每次點亮下一張牌，結束條件達成後定格
  const tick = () => {
    const idx = step % list.length
    if (prev >= 0) list[prev].flipped = false  // 熄滅上一張
    list[idx].flipped = true                   // 點亮本張
    prev = idx
    step++

    if (step >= total) {
      // 跑馬燈結束：熄滅最後一格，以慢轉定格於目標牌
      if (prev >= 0) list[prev].flipped = false
      spinning.value = false
      list[pick].flipped = true
      chosenIndex.value = pick

      // 30% 機率退牌，隨機挑一句話
      rejected.value = Math.random() < 0.30
      if (rejected.value) {
        const m = rejectMsgs[Math.floor(Math.random() * rejectMsgs.length)]
        rejectMsg.lead = m.lead
        rejectMsg.text = m.text
      }
      drawing.value = false
      return
    }

    // 剩餘步數越少，延遲越長（模擬跑馬燈逐漸減速）
    const remain = total - step
    const delay = remain < 6 ? 180 + (6 - remain) * 120 : 160
    setTimeout(tick, delay)
  }

  // 按下後恰好停頓 2 秒（呈牌準備），再開始跑馬燈
  setTimeout(() => { spinning.value = true; tick() }, 2000)
}
</script>

<template>
  <!-- 頂部宮廷標題橫幅 -->
  <div class="crest">大 清 後 宮</div>
  <h1>翻 牌 子</h1>
  <p class="sub">敬事房承幸名冊 · 隨機侍寢</p>

  <!-- 漆木托盤：包裹所有牌子，跑馬燈時加上 .spinning 切換快速翻牌動畫 -->
  <div class="box">
    <div class="tray" :class="{ spinning: spinning }">
      <!--
        牌子按鈕：每個嬪妃一張
        - t{tier} class：控制牌身樣式（描金框線、底色等）
        - .flipped：翻至背面顯示「幸」字
        - .chosen：當前被選中（排除退牌），呈現金光高亮並上移
        - .rejected：被退牌，呈現灰塵濾鏡並顯示「落灰」文字
        - .dimmed：其他未選中的牌子，淡化成背景
      -->
      <button
        v-for="(c, i) in ordered"
        :key="c.name + c.rank"
        class="tablet"
        :class="[
          't' + c.tier,
          {
            flipped:  c.flipped,
            chosen:   chosenIndex === i && !rejected,
            rejected: chosenIndex === i && rejected,
            dimmed:   chosenIndex !== null && chosenIndex !== i,
          }
        ]"
        @click="flipOne(i)"
        :title="c.who || ''"
        :aria-label="'牌子：' + c.name + c.rank + (c.who ? '（' + c.who + '）' : '')"
      >
        <!-- 3D 翻轉容器：包含正面與背面，由 CSS perspective + rotateY 驅動 -->
        <span class="face">
          <!-- 正面：翠玉牌頭（jade）+ 封號文字（name） -->
          <span class="side front">
            <span class="jade"></span>
            <!-- tier=0（蘇培盛）為太監，不顯示位分 -->
            <span class="name">{{ c.name }}{{ c.tier === 0 ? '' : c.rank }}</span>
          </span>
          <!-- 背面：朱漆底，顯示「幸」字 -->
          <span class="side back"><span class="back-mark">幸</span></span>
        </span>
      </button>
    </div>
  </div>

  <!-- 操作按鈕列 -->
  <div class="controls">
    <!-- 翻牌流程進行中時禁用，並切換文字提示 -->
    <button class="btn" @click="draw" :disabled="drawing">{{ drawing ? '正在翻牌…' : '隨 機' }}</button>
    <!-- 收牌：重置所有狀態 -->
    <button class="btn ghost" @click="reset">收 牌</button>
  </div>

  <!-- 位分說明文字 -->
  <p class="legend">牌身依位分而異：皇后鑲金雙框 · 妃／貴妃描金 · 嬪淡金邊 · 貴人素面 · 常在答應樸素（牌頭一律翠玉綠頭牌，依清制）。蘇培盛為敬事房總管太監，非嬪妃，以灰素牌區隔，純屬彩蛋。</p>

  <!--
    聖旨結果欄：
    - .show：選定後淡入顯示（opacity 動畫）
    - .reject：退牌時切換為灰色調
    三種顯示分支：
    1. 退牌 → 退牌話語
    2. 選中蘇培盛（tier=0）→ 當值侍奉
    3. 選中嬪妃 → 今夜召侍寢
  -->
  <div class="edict" :class="{ show: chosen, reject: rejected }">
    <span class="lead">{{ rejected ? rejectMsg.lead : '皇上口諭' }}</span>
    <span v-if="rejected && chosen">
      <span class="who">{{ chosen.name }}{{ chosen.tier === 0 ? '' : chosen.rank }}</span>{{ rejectMsg.text }}
    </span>
    <span v-else-if="chosen && chosen.tier === 0">
      今夜由 <span class="who">{{ chosen.name }}</span> 當值侍奉
      <span class="real"> （{{ chosen.who }}）</span>
    </span>
    <span v-else-if="chosen">
      今夜召 <span class="who">{{ chosen.name }}{{ chosen.rank }}</span>
      <span v-if="chosen.who" class="real"> （{{ chosen.who }}）</span> 侍寢
    </span>
  </div>

  <!-- 頁腳署名 -->
  <p class="foot">— 翻牌子 · 愛睡的柯基 2026.06.24製 —</p>
</template>
