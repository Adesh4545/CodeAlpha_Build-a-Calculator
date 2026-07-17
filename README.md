# CodeAlpha_Build-a-Calculator
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculator</title>
<style>
  :root {
    --bg: #1b1d22;
    --panel: #24262d;
    --display-bg: #15161a;
    --key-bg: #2e3138;
    --key-hover: #3a3e47;
    --op-bg: #ff9f43;
    --op-hover: #ffb266;
    --equals-bg: #4cd9a8;
    --equals-hover: #6fe3ba;
    --clear-bg: #ff5c5c;
    --clear-hover: #ff7a7a;
    --text-main: #f3f4f6;
    --text-dim: #8a8d96;
    --font-display: "Space Mono", "Courier New", monospace;
    --font-ui: "Segoe UI", system-ui, sans-serif;
  }

  * { box-sizing: border-box; }

  body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: radial-gradient(circle at top, #2a2d35, #131418 70%);
    font-family: var(--font-ui);
  }

  .calculator {
    width: 340px;
    background: var(--panel);
    border-radius: 24px;
    padding: 22px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.04);
  }

  .display {
    background: var(--display-bg);
    border-radius: 16px;
    padding: 22px 18px 16px;
    margin-bottom: 18px;
    text-align: right;
    overflow: hidden;
    box-shadow: inset 0 2px 6px rgba(0,0,0,0.6);
  }

  .display .history {
    min-height: 20px;
    font-family: var(--font-display);
    font-size: 14px;
    color: var(--text-dim);
    white-space: nowrap;
    overflow-x: auto;
  }

  .display .current {
    font-family: var(--font-display);
    font-size: 40px;
    color: var(--text-main);
    white-space: nowrap;
    overflow-x: auto;
    margin-top: 4px;
    letter-spacing: 1px;
  }

  .keys {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
  }

  button {
    border: none;
    border-radius: 14px;
    padding: 18px 0;
    font-size: 20px;
    font-weight: 600;
    font-family: var(--font-ui);
    color: var(--text-main);
    background: var(--key-bg);
    cursor: pointer;
    transition: background 0.15s ease, transform 0.08s ease;
    user-select: none;
  }

  button:hover { background: var(--key-hover); }
  button:active { transform: scale(0.94); }

  button:focus-visible {
    outline: 2px solid var(--equals-bg);
    outline-offset: 2px;
  }

  .op {
    background: rgba(255,159,67,0.15);
    color: var(--op-bg);
  }
  .op:hover { background: rgba(255,159,67,0.28); }

  .equals {
    background: var(--equals-bg);
    color: #0d1a15;
    grid-row: span 2;
  }
  .equals:hover { background: var(--equals-hover); }

  .clear {
    background: rgba(255,92,92,0.15);
    color: var(--clear-bg);
  }
  .clear:hover { background: rgba(255,92,92,0.28); }

  .span-two { grid-column: span 2; }

  .keyboard-hint {
    text-align: center;
    color: var(--text-dim);
    font-size: 12px;
    margin-top: 16px;
    font-family: var(--font-ui);
  }
</style>
</head>
<body>

<div class="calculator">
  <div class="display">
    <div class="history" id="history"></div>
    <div class="current" id="current">0</div>
  </div>

  <div class="keys">
    <button class="clear" data-action="clear">AC</button>
    <button class="clear" data-action="del">⌫</button>
    <button class="op" data-action="percent">%</button>
    <button class="op" data-value="/">÷</button>

    <button data-value="7">7</button>
    <button data-value="8">8</button>
    <button data-value="9">9</button>
    <button class="op" data-value="*">×</button>

    <button data-value="4">4</button>
    <button data-value="5">5</button>
    <button data-value="6">6</button>
    <button class="op" data-value="-">−</button>

    <button data-value="1">1</button>
    <button data-value="2">2</button>
    <button data-value="3">3</button>
    <button class="op" data-value="+">+</button>

    <button class="span-two" data-value="0">0</button>
    <button data-value=".">.</button>
    <button class="equals" data-action="equals">=</button>
  </div>

  <div class="keyboard-hint">Keyboard: 0-9 · + − * / · Enter = · Esc clears · Backspace deletes</div>
</div>

<script>
  const historyEl = document.getElementById('history');
  const currentEl = document.getElementById('current');

  let expression = '';   // full expression being typed, e.g. "12+8"
  let justEvaluated = false;

  const operators = ['+', '-', '*', '/'];
  const opSymbols = { '+': '+', '-': '−', '*': '×', '/': '÷' };

  function formatForDisplay(expr) {
    // replace operators with display symbols for a nicer look
    let out = '';
    for (const ch of expr) {
      out += operators.includes(ch) ? opSymbols[ch] : ch;
    }
    return out;
  }

  function lastNumberSegment(expr) {
    const match = expr.match(/(-?\d*\.?\d*)$/);
    return match ? match[0] : '';
  }

  function updateDisplay(previewResult) {
    currentEl.textContent = expression === '' ? '0' : formatForDisplay(expression);
    historyEl.textContent = previewResult !== undefined && previewResult !== null
      ? formatForDisplay(expression) + ' = ' + previewResult
      : '';
  }

  function safeEvaluate(expr) {
    // strip a trailing operator before evaluating
    let clean = expr.replace(/[+\-*/.]$/, m => (m === '.' ? m : ''));
    if (/[+\-*/]$/.test(clean)) clean = clean.slice(0, -1);
    if (clean === '') return null;
    if (!/^[0-9+\-*/.]+$/.test(clean)) return null;
    try {
      // eslint-disable-next-line no-new-func
      const result = Function('"use strict"; return (' + clean + ')')();
      if (!isFinite(result)) return 'Error';
      return Math.round(result * 1e10) / 1e10;
    } catch (e) {
      return null;
    }
  }

  function inputDigit(d) {
    if (justEvaluated) {
      expression = '';
      justEvaluated = false;
    }
    const lastSeg = lastNumberSegment(expression);
    if (d === '.' && lastSeg.includes('.')) return; // no double decimals
    if (d === '0' && lastSeg === '0') return; // avoid leading extra zeros
    expression += d;
    liveUpdate();
  }

  function inputOperator(op) {
    if (expression === '' && op !== '-') return; // nothing to operate on yet
    justEvaluated = false;
    const lastChar = expression.slice(-1);
    if (operators.includes(lastChar)) {
      expression = expression.slice(0, -1) + op; // replace trailing operator
    } else {
      expression += op;
    }
    liveUpdate();
  }

  function clearAll() {
    expression = '';
    justEvaluated = false;
    updateDisplay();
  }

  function deleteLast() {
    if (justEvaluated) {
      clearAll();
      return;
    }
    expression = expression.slice(0, -1);
    liveUpdate();
  }

  function applyPercent() {
    const lastSeg = lastNumberSegment(expression);
    if (lastSeg === '' || lastSeg === '-') return;
    const value = (parseFloat(lastSeg) / 100).toString();
    expression = expression.slice(0, expression.length - lastSeg.length) + value;
    liveUpdate();
  }

  function liveUpdate() {
    const preview = safeEvaluate(expression);
    updateDisplay(preview !== null ? preview : undefined);
  }

  function evaluateExpression() {
    if (expression === '') return;
    const result = safeEvaluate(expression);
    if (result === null) return;
    historyEl.textContent = formatForDisplay(expression) + ' =';
    expression = String(result);
    currentEl.textContent = formatForDisplay(expression);
    justEvaluated = true;
  }

  document.querySelectorAll('.keys button').forEach(btn => {
    btn.addEventListener('click', () => {
      const val = btn.dataset.value;
      const action = btn.dataset.action;
      if (val !== undefined) {
        operators.includes(val) ? inputOperator(val) : inputDigit(val);
      } else if (action === 'clear') {
        clearAll();
      } else if (action === 'del') {
        deleteLast();
      } else if (action === 'percent') {
        applyPercent();
      } else if (action === 'equals') {
        evaluateExpression();
      }
    });
  });

  window.addEventListener('keydown', (e) => {
    const key = e.key;
    if (/^[0-9]$/.test(key)) { inputDigit(key); return; }
    if (key === '.') { inputDigit('.'); return; }
    if (['+', '-', '*', '/'].includes(key)) { inputOperator(key); return; }
    if (key === 'Enter' || key === '=') { e.preventDefault(); evaluateExpression(); return; }
    if (key === 'Escape') { clearAll(); return; }
    if (key === 'Backspace') { deleteLast(); return; }
    if (key === '%') { applyPercent(); return; }
  });

  updateDisplay();
</script>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculator</title>
<style>
  :root {
    --bg: #1b1d22;
    --panel: #24262d;
    --display-bg: #15161a;
    --key-bg: #2e3138;
    --key-hover: #3a3e47;
    --op-bg: #ff9f43;
    --op-hover: #ffb266;
    --equals-bg: #4cd9a8;
    --equals-hover: #6fe3ba;
    --clear-bg: #ff5c5c;
    --clear-hover: #ff7a7a;
    --text-main: #f3f4f6;
    --text-dim: #8a8d96;
    --font-display: "Space Mono", "Courier New", monospace;
    --font-ui: "Segoe UI", system-ui, sans-serif;
  }

  * { box-sizing: border-box; }

  body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: radial-gradient(circle at top, #2a2d35, #131418 70%);
    font-family: var(--font-ui);
  }

  .calculator {
    width: 340px;
    background: var(--panel);
    border-radius: 24px;
    padding: 22px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,255,0.04);
  }

  .display {
    background: var(--display-bg);
    border-radius: 16px;
    padding: 22px 18px 16px;
    margin-bottom: 18px;
    text-align: right;
    overflow: hidden;
    box-shadow: inset 0 2px 6px rgba(0,0,0,0.6);
  }

  .display .history {
    min-height: 20px;
    font-family: var(--font-display);
    font-size: 14px;
    color: var(--text-dim);
    white-space: nowrap;
    overflow-x: auto;
  }

  .display .current {
    font-family: var(--font-display);
    font-size: 40px;
    color: var(--text-main);
    white-space: nowrap;
    overflow-x: auto;
    margin-top: 4px;
    letter-spacing: 1px;
  }

  .keys {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
  }

  button {
    border: none;
    border-radius: 14px;
    padding: 18px 0;
    font-size: 20px;
    font-weight: 600;
    font-family: var(--font-ui);
    color: var(--text-main);
    background: var(--key-bg);
    cursor: pointer;
    transition: background 0.15s ease, transform 0.08s ease;
    user-select: none;
  }

  button:hover { background: var(--key-hover); }
  button:active { transform: scale(0.94); }

  button:focus-visible {
    outline: 2px solid var(--equals-bg);
    outline-offset: 2px;
  }

  .op {
    background: rgba(255,159,67,0.15);
    color: var(--op-bg);
  }
  .op:hover { background: rgba(255,159,67,0.28); }

  .equals {
    background: var(--equals-bg);
    color: #0d1a15;
    grid-row: span 2;
  }
  .equals:hover { background: var(--equals-hover); }

  .clear {
    background: rgba(255,92,92,0.15);
    color: var(--clear-bg);
  }
  .clear:hover { background: rgba(255,92,92,0.28); }

  .span-two { grid-column: span 2; }

  .keyboard-hint {
    text-align: center;
    color: var(--text-dim);
    font-size: 12px;
    margin-top: 16px;
    font-family: var(--font-ui);
  }
</style>
</head>
<body>

<div class="calculator">
  <div class="display">
    <div class="history" id="history"></div>
    <div class="current" id="current">0</div>
  </div>

  <div class="keys">
    <button class="clear" data-action="clear">AC</button>
    <button class="clear" data-action="del">⌫</button>
    <button class="op" data-action="percent">%</button>
    <button class="op" data-value="/">÷</button>

    <button data-value="7">7</button>
    <button data-value="8">8</button>
    <button data-value="9">9</button>
    <button class="op" data-value="*">×</button>

    <button data-value="4">4</button>
    <button data-value="5">5</button>
    <button data-value="6">6</button>
    <button class="op" data-value="-">−</button>

    <button data-value="1">1</button>
    <button data-value="2">2</button>
    <button data-value="3">3</button>
    <button class="op" data-value="+">+</button>

    <button class="span-two" data-value="0">0</button>
    <button data-value=".">.</button>
    <button class="equals" data-action="equals">=</button>
  </div>

  <div class="keyboard-hint">Keyboard: 0-9 · + − * / · Enter = · Esc clears · Backspace deletes</div>
</div>

<script>
  const historyEl = document.getElementById('history');
  const currentEl = document.getElementById('current');

  let expression = '';   // full expression being typed, e.g. "12+8"
  let justEvaluated = false;

  const operators = ['+', '-', '*', '/'];
  const opSymbols = { '+': '+', '-': '−', '*': '×', '/': '÷' };

  function formatForDisplay(expr) {
    // replace operators with display symbols for a nicer look
    let out = '';
    for (const ch of expr) {
      out += operators.includes(ch) ? opSymbols[ch] : ch;
    }
    return out;
  }

  function lastNumberSegment(expr) {
    const match = expr.match(/(-?\d*\.?\d*)$/);
    return match ? match[0] : '';
  }

  function updateDisplay(previewResult) {
    currentEl.textContent = expression === '' ? '0' : formatForDisplay(expression);
    historyEl.textContent = previewResult !== undefined && previewResult !== null
      ? formatForDisplay(expression) + ' = ' + previewResult
      : '';
  }

  function safeEvaluate(expr) {
    // strip a trailing operator before evaluating
    let clean = expr.replace(/[+\-*/.]$/, m => (m === '.' ? m : ''));
    if (/[+\-*/]$/.test(clean)) clean = clean.slice(0, -1);
    if (clean === '') return null;
    if (!/^[0-9+\-*/.]+$/.test(clean)) return null;
    try {
      // eslint-disable-next-line no-new-func
      const result = Function('"use strict"; return (' + clean + ')')();
      if (!isFinite(result)) return 'Error';
      return Math.round(result * 1e10) / 1e10;
    } catch (e) {
      return null;
    }
  }

  function inputDigit(d) {
    if (justEvaluated) {
      expression = '';
      justEvaluated = false;
    }
    const lastSeg = lastNumberSegment(expression);
    if (d === '.' && lastSeg.includes('.')) return; // no double decimals
    if (d === '0' && lastSeg === '0') return; // avoid leading extra zeros
    expression += d;
    liveUpdate();
  }

  function inputOperator(op) {
    if (expression === '' && op !== '-') return; // nothing to operate on yet
    justEvaluated = false;
    const lastChar = expression.slice(-1);
    if (operators.includes(lastChar)) {
      expression = expression.slice(0, -1) + op; // replace trailing operator
    } else {
      expression += op;
    }
    liveUpdate();
  }

  function clearAll() {
    expression = '';
    justEvaluated = false;
    updateDisplay();
  }

  function deleteLast() {
    if (justEvaluated) {
      clearAll();
      return;
    }
    expression = expression.slice(0, -1);
    liveUpdate();
  }

  function applyPercent() {
    const lastSeg = lastNumberSegment(expression);
    if (lastSeg === '' || lastSeg === '-') return;
    const value = (parseFloat(lastSeg) / 100).toString();
    expression = expression.slice(0, expression.length - lastSeg.length) + value;
    liveUpdate();
  }

  function liveUpdate() {
    const preview = safeEvaluate(expression);
    updateDisplay(preview !== null ? preview : undefined);
  }

  function evaluateExpression() {
    if (expression === '') return;
    const result = safeEvaluate(expression);
    if (result === null) return;
    historyEl.textContent = formatForDisplay(expression) + ' =';
    expression = String(result);
    currentEl.textContent = formatForDisplay(expression);
    justEvaluated = true;
  }

  document.querySelectorAll('.keys button').forEach(btn => {
    btn.addEventListener('click', () => {
      const val = btn.dataset.value;
      const action = btn.dataset.action;
      if (val !== undefined) {
        operators.includes(val) ? inputOperator(val) : inputDigit(val);
      } else if (action === 'clear') {
        clearAll();
      } else if (action === 'del') {
        deleteLast();
      } else if (action === 'percent') {
        applyPercent();
      } else if (action === 'equals') {
        evaluateExpression();
      }
    });
  });

  window.addEventListener('keydown', (e) => {
    const key = e.key;
    if (/^[0-9]$/.test(key)) { inputDigit(key); return; }
    if (key === '.') { inputDigit('.'); return; }
    if (['+', '-', '*', '/'].includes(key)) { inputOperator(key); return; }
    if (key === 'Enter' || key === '=') { e.preventDefault(); evaluateExpression(); return; }
    if (key === 'Escape') { clearAll(); return; }
    if (key === 'Backspace') { deleteLast(); return; }
    if (key === '%') { applyPercent(); return; }
  });

  updateDisplay();
</script>

</body>
</html>
