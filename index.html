<!doctype html>
<html lang='ru'>
<meta charset='utf-8'>
<meta name='viewport' content='width=device-width, initial-scale=1'>
<title>BCD-калькулятор • Схема и такты</title>
<style>
* { box-sizing:border-box }
body { margin:0; background:#e9eff3; color:#172e45; font:16px 'Segoe UI',sans-serif }
main { max-width:1380px; margin:auto; padding:20px }
header,article { background:white; border:1px solid #cfdce5; border-radius:14px; box-shadow:0 4px 14px #203f5810 }
header { padding:20px 25px }
h1 { font-size:24px; margin:0 auto 0 0 }
.row,form,nav { display:flex; align-items:center; flex-wrap:wrap; gap:12px }
nav a { color:#006f67; text-underline-offset:3px }
form { margin:20px 0 10px }
button,input,select { font:inherit; color:inherit; border:1px solid #bfced9; border-radius:7px; background:white; padding:7px 12px; min-height:38px }
button,select { cursor:pointer; font-weight:600 }
button:hover:not(:disabled) { border-color:#00786f; background:#e9f8f4; color:#00544e }
button:disabled { opacity:.5; cursor:default }
button.primary,button[aria-pressed=true] { background:#006c63; color:white; border-color:#006c63 }
input[type=text] { width:90px; text-align:center; font:600 21px Consolas,monospace }
select { font:600 20px 'Segoe UI',sans-serif; padding:4px 10px }
output { font-size:21px; font-weight:650; color:#006c63 }
#position { flex:1; min-width:100px; accent-color:#00786f; padding:0 }
#ticks { font-variant-numeric:tabular-nums; min-width:115px; text-align:right }
#explain { margin:12px 0 0; background:#eff5fa; padding:12px; border-radius:6px; line-height:1.4 }
article { margin-top:20px; overflow:auto; scroll-margin:10px }
svg { display:block; width:100%; min-width:940px; font-family:'Segoe UI',Arial,sans-serif }
svg text { fill:#172e45 }
.bold { font-weight:650 }
.small { fill:#486077 }
.teal { fill:#006e64 }
.purple { fill:#6246a4 }
.amber { fill:#a44b0a }
.mono { font-family:Consolas,monospace }
.clickable { cursor:pointer }
.clickable:hover rect,.clickable:focus rect { stroke:#00867b; stroke-width:4 }
@media(max-width:720px) { main { padding:8px } header { padding:15px } .row,form,nav { gap:8px } }
@page { size:A4 landscape; margin:7mm }
@media print {
  body,main,article { margin:0; padding:0; background:white; border:0; border-radius:0; box-shadow:none; overflow:visible }
  main { max-width:none } header { display:none }
  article + article { break-before:page }
  svg { width:281mm; min-width:0; height:195.15mm; print-color-adjust:exact }
  .interactive { display:none }
}
</style>
<main>
<header>
  <div class='row'>
    <h1>BCD-калькулятор · 8421</h1>
    <nav><a href='#path'>Тракт данных</a><a href='#digit'>Сумматор</a><a href='#fsm'>Управление</a></nav>
    <button id='print'>Печать схемы</button>
  </div>
  <form id='calc'>
    <label>A <input type='text' inputmode='numeric' pattern='[0-9]{1,4}' maxlength='4' required value='37' id='first' title='Целое число от 0 до 9999'></label>
    <select id='op' aria-label='Операция'>
      <option value='ADD'>+</option><option value='SUB'>−</option><option value='MUL'>×</option><option value='DIV' selected>÷</option>
    </select>
    <label>B <input type='text' inputmode='numeric' pattern='[0-9]{1,4}' maxlength='4' required value='5' id='second' title='Целое число от 0 до 9999'></label>
    <button class='primary'>Вычислить</button>
    <output id='result' aria-live='polite'></output>
  </form>
  <div class='row'>
    <button id='start'>Загрузка</button><button id='prev' aria-label='Предыдущий такт'>←</button>
    <button id='next'>Такт →</button><button id='end'>Итог</button>
    <button id='remainder' aria-pressed='false' title='Переключить индикатор между частным и остатком после деления'>Остаток (ОСТ)</button>
    <input type='range' min='0' value='0' id='position' aria-label='Номер такта'><span id='ticks'></span>
  </div>
  <p id='explain'></p>
</header>
<article id='path'></article>
<article id='digit'></article>
<article id='fsm'></article>
</main>
<script>
'use strict';
const byId = id => document.getElementById(id);
const symbols = {ADD:'+', SUB:'−', MUL:'×', DIV:'÷'};
const bits = (value, width = 4) => value.toString(2).padStart(width, '0');
const digits = (packed, width = 1) => packed.toString(16).padStart(width, '0');
const nibble = (packed, index) => (packed >>> (index * 4)) & 15;

function arithmetic(left, right, subtract, cells) {
  let carry = Number(subtract);
  let data = 0;
  for (let index = 0; index < 8; index++) {
    const first = nibble(left, index);
    const second = nibble(right, index);
    const operand = subtract ? 9 - second : second;
    const raw = first + operand + carry;
    const sum = raw & 15;
    const binaryCarry = raw >>> 4;
    const correct = binaryCarry | ((sum >>> 3) & ((sum >>> 2) | (sum >>> 1)));
    const digit = (sum + 6 * correct) & 15;
    if (cells) cells.push({first, second, operand, carry, sum, binaryCarry, correct, digit});
    data |= digit << (index * 4);
    carry = correct;
  }
  return {data:data >>> 0, carry};
}

function count(packed, up) {
  for (let index = 0; index < 4; index++) {
    const digit = nibble(packed, index);
    const wrap = digit === (up ? 9 : 0);
    const next = wrap ? (up ? 0 : 9) : digit + (up ? 1 : -1);
    const shift = 4 * index;
    packed = (packed & ~(15 << shift)) | (next << shift);
    if (!wrap) break;
  }
  return packed;
}

function signals(frame, operand, cells) {
  const {state, acc, counter} = frame;
  const swap = state === 'REV';
  const subtract = swap || state === 'SUB' || state === 'DIV';
  const {data, carry} = arithmetic(swap ? operand : acc, swap ? acc : operand, subtract, cells);
  const down = state === 'MUL' && counter !== 0;
  const up = state === 'DIV' && operand !== 0 && carry === 1;
  const write = state === 'ADD' || swap || (state === 'SUB' && carry === 1) || down || up;
  return {swap, subtract, data, carry, down, up, write};
}

function simulate(first, second, operation) {
  const input = parseInt(first, 16);
  const operand = parseInt(second, 16);
  const frames = [];
  let acc = operation === 'MUL' ? 0 : input;
  let counter = operation === 'MUL' ? input : 0;
  let state = operation;
  let negative = false;
  while (true) {
    const frame = {state, acc, counter, negative};
    frames.push(frame);
    if (state === 'DONE' || state === 'ERR') break;
    const action = signals(frame, operand);
    if (action.write) acc = action.data;
    if (action.up || action.down) counter = count(counter, action.up);
    if (state === 'REV') negative = true;
    if (state === 'DIV' && !operand) state = 'ERR';
    else if (state === 'SUB' && !action.carry) state = 'REV';
    else if (!action.down && !action.up) state = 'DONE';
  }
  const answer = state === 'ERR' ? 'Ошибка: деление на ноль' : operation === 'DIV'
    ? `${digits(counter)} (остаток ${digits(acc)})` : `${negative ? '−' : ''}${digits(acc)}`;
  const expression = `${digits(input)} ${symbols[operation]} ${digits(operand)}`;
  return {input, operand, operation, frames, answer, expression};
}

const ink = '#294861';
const teal = '#00786f';
const purple = '#7155ae';
const amber = '#ac5315';
const border = '#c8d7e1';
const light = '#f1f6fa';
const mint = '#e6f7f2';
const lilac = '#f5f2fc';
const cream = '#fff4e6';
let drawing, page, run, tick = 0, selected = 0;

function text(left, top, content, size = 19, style = '', anchor = 'start') {
  drawing += `<text x='${left}' y='${top}' text-anchor='${anchor}' font-size='${size}' class='${style}'>${content}</text>`;
}
function center(left, top, content, size, style) { text(left, top, content, size, style, 'middle'); }
function rect(left, top, width, height, fill = 'white', stroke = border, radius = 9, weight = 2) {
  drawing += `<rect x='${left}' y='${top}' width='${width}' height='${height}' rx='${radius}' fill='${fill}' stroke='${stroke}' stroke-width='${weight}'/>`;
}
function wire(route, color = ink, arrow = true, width = 3) {
  const marker = arrow ? `marker-end='url(#tip${page}${color.slice(1)})'` : '';
  drawing += `<path d='${route}' fill='none' stroke='${color}' stroke-linejoin='round' stroke-width='${width}' ${marker}/>`;
}
function node(left, top, color = ink) {
  drawing += `<circle cx='${left}' cy='${top}' r='5' fill='${color}'/>`;
}
function rule(route) { wire(route, border, false, 1.5); }
function begin(number, title) {
  page = number;
  drawing = `<svg viewBox='0 0 1440 1000' xmlns='http://www.w3.org/2000/svg' role='group' aria-label='${title}'><defs>`;
  for (const color of [ink, teal, purple, amber]) {
    drawing += `<marker id='tip${page}${color.slice(1)}' markerUnits='userSpaceOnUse' markerWidth='13' markerHeight='12' refX='12' refY='6' orient='auto'><path d='M0 0 L12 6 L0 12Z' fill='${color}'/></marker>`;
  }
  drawing += '</defs>';
  text(44, 37, 'ЦИФРОВАЯ СХЕМА     /     BCD 8421', 17, 'bold teal');
  text(44, 82, title, 36, 'bold');
  text(1396, 37, `ЛИСТ  0${page}  /  03`, 17, 'mono bold small', 'end');
  text(1396, 79, `${run.expression}  =  ${run.answer}     ·     такт ${tick}`, 21, 'bold teal', 'end');
  rule('M44 105 H1396');
}
function finish(target, note) {
  rule('M44 951 H1396');
  text(44, 981, note, 17, 'small');
  byId(target).innerHTML = drawing + '</svg>';
}
function notes(top, columns) {
  const span = 1352 / columns.length;
  rect(44, top, 1352, 930 - top, light, 'none');
  columns.forEach(([title, ...lines], index) => {
    const left = 44 + span * index;
    if (index) rule(`M${left} ${top+18} V912`);
    text(left+22, top+35, title, 21, 'bold');
    lines.forEach((line, row) => text(left+22, top+68+row*28, line, 18));
  });
}
function register(left, title, subtitle, value) {
  rect(left, 284, 240, 116, mint, teal);
  center(left+120, 314, title, 21, 'bold');
  center(left+120, 340, subtitle, 17, 'small');
  center(left+120, 380, value, 31, 'bold mono teal');
}
function datapath(frame, action) {
  const {state, acc, counter, negative} = frame;
  const {input, operand, operation} = run;
  const showCounter = operation === 'DIV' && byId('remainder').getAttribute('aria-pressed') !== 'true';
  const ready = state === 'DONE';
  const error = state === 'ERR';
  begin(1, 'BCD-калькулятор: тракт данных');
  for (const [left, name, value] of [[193,'A',input],[748,'B',operand]]) {
    rect(left, 132, 240, 72, light, ink);
    text(left+17, 161, `Вход ${name}`, 21, 'bold');
    text(left+17, 187, '4 × 4 бита', 17, 'small');
    text(left+222, 180, digits(value,4), 28, 'mono bold', 'end');
  }
  wire('M313 204 V239 H174 V284');
  wire('M313 239 H508 V284');
  node(313,239);
  text(186,269,'A / 16',17,'mono');
  text(520,269,'0000‖A / 32',17,'mono');
  wire('M868 204 V284');
  text(880,249,'B / 16',17,'mono');
  center(586,155,'Входы: 0…9999',20,'bold');
  center(586,182,'Одна тетрада на цифру',17,'small');
  register(54,'Q  ·  16 бит','Счётчик BCD  ↑ / ↓',digits(counter,4));
  register(388,'P  ·  32 бита','Аккумулятор',digits(acc,8));
  register(748,'B  ·  16 бит','Второй операнд',digits(operand,4));
  wire('M388 691 H341 V342 H388',teal);
  drawing += `<text transform='translate(327 626) rotate(-90)' class='teal bold' font-size='18'>D / 32  ·  запись WP</text>`;
  wire('M117 400 V481');
  text(106,449,'Q',18,'mono bold','end');
  wire('M508 400 V481');
  wire('M508 437 H352 Q341 416 330 437 H231 V481');
  node(508,437);
  text(218,462,'P',18,'mono bold','end');
  text(522,449,'P / 32',18,'mono');
  wire('M868 400 V481');
  text(881,449,'0000‖B',18,'mono');
  rect(54,481,240,80,light,ink);
  center(174,513,'Выбор ответа',21,'bold');
  center(174,542,'SEL ? 0000‖Q : P',18,'mono purple');
  wire('M174 561 V636');
  text(188,605,'32 бита',17,'small');
  rect(54,636,240,114,light,ink);
  center(174,666,'8 × CD4511B',21,'bold');
  center(174,695,'8 индикаторов',17,'small');
  center(174,732,ready ? digits(showCounter ? counter : acc,8) : '────────',26,'mono bold teal');
  rect(388,481,600,80,light,ink);
  center(688,513,'Два мультиплексора 2 → 1 по 32 бита',21,'bold');
  center(688,542,action.swap ? 'SWAP = 1     X = 0000‖B     Y = P' : 'SWAP = 0     X = P     Y = 0000‖B',19,'mono purple');
  for (const [left, name, value] of [[508,'X',action.swap ? operand : acc],[868,'Y',action.swap ? acc : operand]]) {
    wire(`M${left} 561 V636`);
    text(left+12,605,`${name} / 32`,18,'mono');
    text(left-12,605,digits(value,8),17,'mono small','end');
  }
  rect(388,636,600,114,mint,teal);
  center(688,670,'АЛУ: 8 последовательно соединённых ячеек BCD',21,'bold');
  center(688,706,`D = X ${action.subtract ? '−' : '+'} Y  →  ${digits(action.data,8)}`,26,'mono teal bold');
  center(688,734,`C₀ = SUB = ${+action.subtract}     ·     схема ячейки на листе 2`,17,'small');
  wire('M988 694 H1054',amber);
  center(1021,680,'C₈',19,'amber bold');
  rect(1054,132,342,618,lilac,purple);
  center(1225,169,'Автомат управления',23,'bold purple');
  center(1225,200,'CLK  ·  СБРОС  ·  ПУСК  ·  OP',18,'bold');
  rule('M1076 222 H1374');
  center(1225,252,'СОСТОЯНИЕ  /  ЛИСТ 3',16,'small bold');
  center(1225,294,state,34,'mono bold purple');
  const flags = [
    ['WP','запись в P',action.write],['ENQ','счёт Q',action.up || action.down],
    ['UP','направление ↑',state === 'DIV'],['SWAP','обмен X и Y',action.swap],
    ['SUB','вычитание',action.subtract],['SEL','вывод Q',showCounter],
    ['NEG','знак «−»',negative],['DONE','ответ готов',ready],['ERR','деление на 0',error]
  ];
  flags.forEach(([pin, label, value], index) => {
    const top = 335 + index*34;
    text(1080,top,pin,19,'mono bold purple');
    text(1162,top,label,18);
    text(1369,top,Number(value),20,value ? 'mono bold teal' : 'mono small','end');
  });
  rule('M1076 634 H1374');
  center(1225,669,'Входы условий',18,'bold');
  center(1225,705,`C₈=${action.carry}    ZQ=${+!counter}    ZB=${+!operand}`,21,'mono amber bold');
  center(1225,733,'ZQ = [Q = 0]   ·   ZB = [B = 0]',17,'small');
  notes(779,[
    ['Загрузка по ПУСК','Для +, −, ÷:  P ← 0000‖A,  Q ← 0.','Для ×:  P ← 0,  Q ← A.','B сохраняется до нового запуска.'],
    ['Выбор результата','При делении SEL = 1: на выходе Q.','Если включить «ОСТ», то SEL = 0','и на индикаторах виден остаток P.'],
    ['Индикация','Видна только при DONE. Знак «−»','и ошибка ERR — отдельные светодиоды.','Для +, − и × всегда выбран P.']
  ]);
  finish('path','‖ — приписывание цифр слева. Точка — соединение, дуга — пересечение без контакта. Управляющие линии обозначены именами.');
}

function digitSheet(cells, action) {
  begin(2,'Сложение и вычитание: одна цифра');
  const subscript = '₀₁₂₃₄₅₆₇₈';
  for (let index = 0; index < 8; index++) {
    const left = 1197 - 155*index;
    const cell = cells[index];
    const active = selected === index;
    drawing += `<g data-index='${index}' class='clickable' tabindex='0' role='button' aria-label='Разряд ${index}' aria-pressed='${active}'>`;
    rect(left,137,102,78,active ? mint : light,active ? teal : border,8,active ? 3 : 2);
    center(left+51,164,`i = ${index}`,17,'mono small');
    center(left+51,199,`${cell.digit}`,27,'mono bold teal');
    drawing += '</g>';
    const from = index === 0 ? 1396 : left+155;
    wire(`M${from} 181 H${left+102}`,amber);
    center((from+left+102)/2,166,`C${subscript[index]}`,17,'amber bold');
  }
  wire('M112 181 H44',amber);
  center(78,166,'C₈',17,'amber bold');
  text(44,251,'Перенос идёт от единиц (i = 0) к старшим цифрам. В блоках показаны цифры D.',18,'small');
  text(1396,251,`C₀ = SUB = ${+action.subtract}       C₈ = ${action.carry}`,20,'mono bold amber','end');
  rule('M44 272 H1396');
  const cell = cells[selected];
  text(44,314,`Разряд i = ${selected}   ·   ${cell.first} + ${cell.operand} + ${cell.carry} = ${cell.first+cell.operand+cell.carry}`,24,'bold');
  text(1396,312,'Чтобы сменить разряд, выберите одну из восьми ячеек.',17,'small interactive','end');
  text(44,391,`Yᵢ = ${bits(cell.second)}`,20,'mono bold');
  wire('M44 408 H364');
  wire('M105 408 V509 H164');
  node(105,408);
  rect(164,463,132,91,light,ink);
  center(230,497,'9 − Yᵢ',23,'bold');
  center(230,531,bits(9-cell.second),21,'mono small');
  wire('M296 509 H364');
  center(330,494,'Z',18,'mono bold');
  rect(364,368,157,186,lilac,purple);
  text(378,415,'0',18,'mono purple bold');
  text(378,515,'1',18,'mono purple bold');
  center(445,446,'MUX',23,'bold');
  center(445,477,'74HC157',18,'mono');
  wire('M442 601 V554',purple);
  center(442,627,`SUB = ${+action.subtract}`,19,'mono bold purple');
  wire('M521 459 H661');
  center(591,443,`T = ${bits(cell.operand)}`,18,'mono');
  rect(661,368,197,186,mint,teal);
  center(759,410,'Σ1',28,'bold teal');
  center(759,444,'74HC283',20,'mono bold');
  center(759,485,'Xᵢ + T + Cᵢ',21,'bold');
  center(759,520,`K:S = ${cell.binaryCarry}:${bits(cell.sum)}`,18,'mono small');
  wire('M759 322 V368');
  text(774,348,`Xᵢ = ${bits(cell.first)}`,19,'mono bold');
  wire('M705 602 V554',amber);
  center(705,628,`Cᵢ = ${cell.carry}`,19,'mono bold amber');
  wire('M858 433 H1080');
  center(969,415,`S = ${bits(cell.sum)}`,20,'mono bold');
  rect(1080,368,191,186,mint,teal);
  center(1175,410,'Σ2',28,'bold teal');
  center(1175,444,'74HC283',20,'mono bold');
  center(1175,485,'S + 0HH0',21,'bold');
  center(1175,520,'Cвх = 0',18,'small');
  wire('M1271 433 H1396',teal);
  center(1335,415,`Dᵢ = ${bits(cell.digit)}`,18,'mono bold teal');
  center(1335,477,'Cвых',17,'small');
  center(1335,501,'не нужен',17,'small');
  rect(44,584,293,190,light,'none');
  text(62,616,'Логика 9 − Yᵢ',20,'bold');
  for (const [index, equation] of ['Z₃ = ¬(Y₃ ∨ Y₂ ∨ Y₁)','Z₂ = Y₂ ⊕ Y₁','Z₁ = Y₁','Z₀ = ¬Y₀'].entries()) {
    text(62,650+index*32,equation,20);
  }
  function gate(left, top, label) {
    rect(left,top,80,81,cream,amber,3);
    center(left+40,top+50,label,27,'bold amber');
  }
  center(960,485,'S₃, S₂, S₁',18,'small');
  center(960,510,'к логике H',17,'small');
  node(960,433);
  wire('M960 433 V464',ink,true,2);
  gate(464,657,'≥1');
  text(375,684,'S₂',20,'bold');
  text(375,726,'S₁',20,'bold');
  wire('M405 677 H464');
  wire('M405 719 H464');
  gate(652,677,'&amp;');
  wire('M544 697 H652',amber);
  text(570,745,'S₃',20,'bold');
  wire('M600 738 H652');
  gate(900,657,'≥1');
  wire('M732 718 H900',amber);
  wire('M819 554 V677 H900',amber);
  text(836,606,`K = ${cell.binaryCarry}`,19,'mono bold amber');
  wire('M980 698 H1396',amber);
  wire('M1175 698 V554',amber);
  node(1175,698,amber);
  center(1078,682,`H = ${cell.correct}`,20,'mono amber bold');
  text(1190,594,`0HH0 = ${bits(6*cell.correct)}`,19,'mono amber bold');
  text(1190,621,'входы B₃…B₀',17,'small');
  center(1307,682,`Cᵢ₊₁ = ${cell.correct}`,21,'bold amber');
  center(1188,752,'Перенос берётся с H, а не с выхода Σ2.',18,'bold amber');
  notes(790,[
    ['Десятичная коррекция','H = K ∨ (S₃ ∧ (S₂ ∨ S₁)).','Если сумма ≥ 10, прибавляем 0110.','Например: 7 + 8 → 1111 + 0110 → 1 0101.'],
    ['Вычитание во всех 8 разрядах','При SUB = 1 выбираем T = 9 − Yᵢ.','Только в разряд единиц подаём C₀ = 1.','Так вычисляется X + (99 999 999 − Y) + 1.'],
    ['Что означает C₈ при вычитании','C₈ = 1: X ≥ Y, результат можно записать.','C₈ = 0: X меньше Y, возник заём.','В этом случае запись в P запрещена.']
  ]);
  finish('digit','Обозначения: ≥1 — ИЛИ; &amp; — И; ⊕ — исключающее ИЛИ; ¬ — НЕ. Бит 3 имеет вес 8, бит 0 — вес 1. Вход разрешения /E у 74HC157 подключён к 0.');
}

function controlSheet(frame) {
  begin(3,'Автомат управления и такты');
  text(44,145,'OP:   00 → ADD (+)      01 → SUB (−)      10 → MUL (×)      11 → DIV (÷)',20,'bold purple');
  text(1396,145,'СБРОС имеет приоритет: WAIT, NEG = 0, F÷ = 0.',18,'small','end');
  const rows = [
    ['WAIT','Ожидание запуска.','ПУСК → состояние по OP, иначе WAIT.'],
    ['ADD','P ← P + B.','DONE.'],
    ['SUB','Если C₈ = 1: P ← P − B. Иначе сохранить P.','C₈ = 1 → DONE, иначе REV.'],
    ['REV','Поменять входы АЛУ: P ← B − P. NEG ← 1.','DONE.'],
    ['MUL','Если Q ≠ 0: P ← P + B, Q ← Q − 1.','Q = 0 → DONE, иначе MUL.'],
    ['DIV','Если B ≠ 0 и C₈ = 1: P ← P − B, Q ← Q + 1.','B = 0 → ERR; иначе C₈ = 0 → DONE, иначе DIV.'],
    ['DONE','Разрешить индикацию. Данные сохраняются.','ПУСК → состояние по OP, иначе DONE.'],
    ['ERR','Погасить цифры, зажечь индикатор ошибки.','ПУСК → состояние по OP, иначе ERR.']
  ];
  rect(44,174,1352,484,'white',border,8);
  rect(45,175,1350,50,light,'none',7);
  text(65,207,'Код  /  состояние',19,'bold');
  text(302,207,'Действия на фронте CLK',19,'bold');
  text(844,207,'Следующее состояние',19,'bold');
  rows.forEach(([name, action, transition], index) => {
    const top = 225 + 54*index;
    const active = frame.state === name;
    if (active) rect(45,top,1350,54,mint,'none',0);
    rule(`M44 ${top} H1396`);
    text(66,top+34,bits(index,3),19,'mono small');
    text(139,top+34,name,22,'mono bold '+(active ? 'teal' : 'purple'));
    if (active) node(253,top+27,teal);
    text(302,top+34,action,19);
    text(844,top+34,transition,19);
  });
  rule('M280 174 V658 M822 174 V658');
  notes(682,[
    ['Запуск и запись в P','ПУСК в WAIT, DONE или ERR загружает','A, B по листу 1 и сбрасывает NEG.','F÷ ← 1 только для ÷, иначе F÷ ← 0.','WP = 1 в ADD, REV, при успешном','SUB или одновременно с ENQ.','SWAP = 1 только в REV. Сигнал SUB','активен в состояниях SUB, REV, DIV.'],
    ['Счётчик Q: 4 цифры BCD','ENQ = (MUL ∧ ¬ZQ) ∨ (DIV ∧ ¬ZB ∧ C₈).','UP = 1 в DIV, в MUL счёт идёт вниз.','Разрешение младшей цифры e₀ = ENQ.','Для старших: eᵢ₊₁ = eᵢ ∧ [Qᵢ = предел].','Предел: 9 вверх, 0 вниз. Счёт по модулю','10, все цифры меняются синхронно.','Пример: 0099 → 0100; 0100 → 0099.'],
    ['Выход и синхронизация','SEL = F÷ ∧ ¬ОСТ. Для 37 ÷ 5 после','семи вычитаний Q = 7, а P = 2.','CD4511B: LE = 0, LT = 1, BI = DONE.','Индикатор с общим катодом; на каждый','сегмент — токоограничивающий резистор.','Для ПУСК нужен одиночный импульс.','Период CLK больше задержки АЛУ и УУ.']
  ]);
  finish('fsm','Условия проверяются до фронта CLK. Если запись не указана, регистр хранит значение. Такт 0 соответствует уже выполненной загрузке.');
}

function explain(frame, action) {
  const {state, acc, counter} = frame;
  const {operand, answer} = run;
  switch (state) {
    case 'DONE': return `Готово. Ответ: ${answer}. Запись в P и счёт Q отключены. Значение на выходе АЛУ больше не используется.`;
    case 'ERR': return 'Деление на ноль. Индикаторы погашены, ERR = 1. Выберите ненулевой делитель.';
    case 'ADD': return `На следующем фронте P ← ${digits(acc)} + ${digits(operand)} = ${digits(action.data)}.`;
    case 'SUB': return action.carry ? `Заёма нет. В P запишется ${digits(action.data)}.` : 'Возник заём (C₈ = 0). P сохраняется. На следующем такте автомат поменяет входы АЛУ местами.';
    case 'REV': return `Вычитаем в обратном порядке: ${digits(operand)} − ${digits(acc)} = ${digits(action.data)}. Включится знак «−».`;
    case 'MUL': return counter ? `К P прибавится ${digits(operand)}. Счётчик Q уменьшится на 1. Осталось сложений: ${digits(counter)}.` : 'Q = 0. Все сложения выполнены, следующий такт разрешит показ результата.';
    case 'DIV':
      if (!operand) return 'Нулевой делитель обнаружен до записи: следующий такт установит ERR.';
      return action.carry ? `P ≥ B. Запишется P ← ${digits(acc)} − ${digits(operand)} = ${digits(action.data)}, а Q увеличится на 1.` : `P меньше B. Пробную разность не записываем. Частное Q = ${digits(counter)}, остаток P = ${digits(acc)}.`;
  }
}
function render(position) {
  const last = run.frames.length-1;
  tick = Math.max(0,Math.min(last,position));
  const frame = run.frames[tick];
  const cells = [];
  const action = signals(frame,run.operand,cells);
  byId('position').max = last;
  byId('position').value = tick;
  byId('ticks').textContent = `Такт ${tick} / ${last}`;
  byId('prev').disabled = byId('start').disabled = tick === 0;
  byId('next').disabled = byId('end').disabled = tick === last;
  const remainder = byId('remainder');
  remainder.disabled = run.operation !== 'DIV' || frame.state !== 'DONE';
  if (remainder.disabled) remainder.setAttribute('aria-pressed','false');
  byId('result').textContent = `${run.expression} = ${run.answer}`;
  byId('explain').textContent = `${frame.state} · ${explain(frame,action)}`;
  datapath(frame,action);
  digitSheet(cells,action);
  controlSheet(frame);
}
function calculate() {
  run = simulate(byId('first').value,byId('second').value,byId('op').value);
  render(0);
}
byId('calc').onsubmit = event => { event.preventDefault(); calculate(); };
byId('position').oninput = event => render(Number(event.target.value));
byId('start').onclick = () => render(0);
byId('prev').onclick = () => render(tick-1);
byId('next').onclick = () => render(tick+1);
byId('end').onclick = () => render(run.frames.length-1);
byId('remainder').onclick = event => {
  const button = event.currentTarget;
  button.setAttribute('aria-pressed',button.getAttribute('aria-pressed') !== 'true');
  render(tick);
};
byId('print').onclick = () => window.print();
function selectDigit(event) {
  const button = event.target.closest('[data-index]');
  if (!button) return;
  selected = Number(button.dataset.index);
  render(tick);
  if (event.type === 'keydown') byId('digit').querySelectorAll('[data-index]')[selected].focus({preventScroll:true});
}
byId('digit').onclick = selectDigit;
byId('digit').onkeydown = event => {
  if (event.key === 'Enter' || event.key === ' ') { event.preventDefault(); selectDigit(event); }
};
calculate();
</script>
</html>
