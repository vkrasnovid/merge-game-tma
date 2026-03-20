# QA Report — Фрукт Merge (Suika-style Merge Game)
**File:** `index.html`
**Date:** 2026-03-20
**Reviewer:** QA Tester
**Engine:** Single-file vanilla JS + Canvas2D

---

## Severity Key
| Level | Meaning |
|-------|---------|
| 🔴 CRITICAL | Game-breaking — can corrupt state or crash |
| 🟠 HIGH | Significant gameplay defect affecting most users |
| 🟡 MEDIUM | Noticeable bug that doesn't break the game |
| 🟢 LOW | Minor polish / edge-case issue |
| ℹ️ INFO | Observation, performance note, or suggestion |

---

## 1. Physics Bugs

### 🟡 MEDIUM — Ball clipping at high velocity
**Location:** `physicsStep()` — wall/floor collision block
**Issue:** Collision resolution runs *after* position integration per substep. A fast-moving ball (e.g., level 10 ball with large radius boosted by chain-reaction impulse) can travel more than its diameter in one substep and pass through a wall before the check fires. `SUBSTEPS=4` mitigates but does not eliminate this.
**Repro:** Drop a large ball that collides with a high-speed rebound; watch it briefly clip the side wall.

### 🟡 MEDIUM — No velocity damping threshold for horizontal axis
**Location:** `physicsStep()` floor collision block
```js
if (Math.abs(b.vy) < 6) b.vy = 0;   // vy gets zeroed
// vx has no equivalent threshold
```
`b.vx` is never zeroed out — it only asymptotically decays via `FRICTION=0.82`. Balls resting on the floor can drift micro-distances indefinitely, causing false `dangerMap` entries if a ball slowly creeps back above the danger line.
**Fix:** Add `if (Math.abs(b.vx) < 1) b.vx = 0;` in the floor-contact block.

### 🟢 LOW — O(n²) collision detection, no spatial partitioning
**Location:** `physicsStep()` inner loop, rebuilt every substep
With many balls (30+), the inner double-loop runs `n²` checks × 4 substeps per frame. At ~50 balls this is 10 000 checks/frame at 60 fps = 600 000 iterations/sec. Canvas2D rendering will likely bottleneck first, but this will degrade on low-end Android.

### 🟢 LOW — `live` array allocated every substep
**Location:** `physicsStep()` line `const live = balls.filter(b => !b.dead);`
This fires 4 times per frame. Minor GC pressure. Cache outside the substep loop.

---

## 2. Merge Logic

### 🟠 HIGH — Chain reactions delayed by `MERGE_AGE`
**Location:** `physicsStep()` merge eligibility check
```js
a.age >= MERGE_AGE && be.age >= MERGE_AGE   // MERGE_AGE = 8 frames
```
Newly spawned merged balls have `age=0` and are ineligible for 8 physics frames (~2 game frames). Chain reactions that would feel instantaneous are instead visibly staggered. In Suika-style games players expect near-instant chains.

### 🟡 MEDIUM — Redundant flash object in `burst()`
**Location:** `burst()` function
```js
flashes.push(new Flash(x, y, BALL_DATA[Math.min(MAX_LEVEL, 0)].r * 2, color));
```
`Math.min(MAX_LEVEL, 0)` always evaluates to `0`, so this always creates a tiny cherry-sized flash (r=30). `doMerge()` *also* pushes a correctly-sized flash immediately after calling `burst()`. Every merge therefore produces two overlapping flashes. The first is always the wrong size. The expression should likely be `BALL_DATA[Math.min(nl, MAX_LEVEL)].r * 2` to match the merged fruit.

### ℹ️ INFO — Level 10 (⭐) balls are inert
By design (`a.level < MAX_LEVEL` guard). Consistent with Suika game behaviour. Confirmed intentional.

---

## 3. Game Over Detection

### 🔴 CRITICAL — Stale `setTimeout` in `dropBall()` corrupts state on quick restart
**Location:** `dropBall()` / `startGame()`
```js
setTimeout(() => {
  dropping = false;
  curLevel  = nextLevel;   // ← writes to live game state
  nextLevel = rndLevel();
  drawPreview();
}, 420);
```
If the player triggers a restart (clicks "Play Again") within 420 ms of the last drop, `startGame()` resets all state but the pending `setTimeout` is never cleared. When it fires ~420 ms later it overwrites `curLevel` and `nextLevel` mid-game, causing the wrong ball type to be shown and dropped for the rest of the session.
**Fix:** Store the timeout handle (`let dropTimeout = 0`) and call `clearTimeout(dropTimeout)` at the start of `startGame()`.

### 🟠 HIGH — Every dropped ball immediately enters `dangerMap`
**Location:** `dropBall()` spawn position vs `checkDanger()`
Balls are spawned at `dangerY - def.r - 6`. The danger check fires when `b.y - b.r < dangerY`, i.e. when the ball's top edge is above the line. At spawn: `b.y - b.r = dangerY - 2r - 6`, which is always above `dangerY`. So every single dropped ball is registered in `dangerMap` from frame one. A ball that falls normally removes itself from `dangerMap` as it drops below the line, but during the brief airtime the 3-second timer has already started. Under heavy ball stacking this causes premature game-over because the accumulated time from multiple short danger visits is not what the timer measures — but a long-stacked ball will trip it correctly. The real risk is if a large ball (r≥42) falls slowly and its 3-second window begins at drop rather than when it first becomes "stuck."
This is a design ambiguity, but the UX implication is that the timer starts ticking from the moment of every drop, not only when balls are stuck.

### 🟡 MEDIUM — `dangerMap` cleanup depends on `.dead` pruning order
**Location:** `checkDanger()` — `liveIds` built from `balls`
`physicsStep()` only prunes dead balls when `merged.size > 0`: `if (merged.size) balls = balls.filter(b => !b.dead)`. If no merge happens in a substep but balls were somehow marked dead via another path (impossible in current code but fragile), dead balls would linger in `balls` and their IDs would stay in `liveIds`, preventing `dangerMap` cleanup.

---

## 4. Score Calculation

### ✅ Correct — Scoring logic is sound
Points are awarded as `BALL_DATA[newLevel].pts` on merge. Best score is persisted to `localStorage` and updated in real time. No issues found.

### 🟡 MEDIUM — `localStorage` access without try/catch
**Location:** Line `let bestScore = parseInt(localStorage.getItem(...) || '0');` and `localStorage.setItem(...)` in `doMerge()`
Telegram WebApp sandboxes may restrict `localStorage` in certain configurations. An uncaught `SecurityError` here would crash the score system and potentially the entire game loop since `doMerge()` calls it every merge.
**Fix:** Wrap both calls in `try/catch`.

---

## 5. Responsive Issues

### 🟠 HIGH — Ball positions not adjusted on canvas resize
**Location:** `window.addEventListener('resize', () => { sizeCanvas(); })`
`sizeCanvas()` updates `CW`/`CH` but does not reposition existing balls. After a resize (screen rotation, window resize, Telegram panel resize):
- Balls can end up outside the new canvas bounds.
- `dropX` is not re-clamped to the new width.
- The physics wall/floor constants (`LEFT`, `RIGHT`, `BOTTOM`) recompute correctly next step, but balls already OOB will be teleported to the wall by collision resolution, which looks like a jump.

### 🟡 MEDIUM — Fixed wall/floor pixel thickness doesn't scale
`WALL=8`, `FLOOR=10` are fixed pixels. On a 280px-wide screen (small Android) the inner playfield is 264px wide. A level 9 coconut (r=88, diameter 176px) nearly fills the entire playfield, making physics resolution degenerate.

### 🟢 LOW — No landscape mode guard
On a landscape phone (~360px tall), the canvas may be only ~280px tall. The danger line at 18% = ~50px from top, making the playfield effectively 50px tall. The game becomes unplayable but no warning is shown.

---

## 6. Touch vs Mouse Handling

### 🔴 CRITICAL — `touchstart` not handled; tap-to-drop drops at wrong position
**Location:** Input section
```js
canvas.addEventListener('touchmove', e => { onMove(e.touches[0].clientX); }, ...);
canvas.addEventListener('touchend',  e => { onDrop(); }, ...);
// ← no touchstart handler
```
`dropX` is only updated on `touchmove`. If a user *taps* (touch-down then touch-up without moving), `touchmove` never fires. The ball drops at the **previous** `dropX`, not where the user tapped. On first game start, `dropX = CW/2` so the first tap goes to center — likely unexpected. Every subsequent stationary tap drops at the last moved position.
**Fix:** Add `canvas.addEventListener('touchstart', e => { e.preventDefault(); onMove(e.touches[0].clientX); }, { passive: false });`

### 🟡 MEDIUM — No `touchcancel` handler
If a phone call, notification, or OS gesture interrupts a touch, `touchcancel` fires but is unhandled. The `dropping` cooldown state may remain `true` indefinitely since the `touchend` callback never fires.
**Fix:** Mirror `touchend` logic in a `touchcancel` handler.

---

## 7. Telegram WebApp SDK Integration

### 🟡 MEDIUM — Share button uses incorrect API
**Location:** `share-btn` click handler
```js
tg.switchInlineQuery(msg, ['users','groups','channels']);
```
`switchInlineQuery` is for triggering inline bot queries in a chat, not for sharing arbitrary text. In a Mini App context opened directly (not via inline), this will silently fail or throw. The fallback `tg.sendData(...)` sends JSON to the bot backend — not a share to the user's contacts.
**Correct approach:** Use `tg.openTelegramLink('https://t.me/share/url?url=...&text=...')` or the Web Share API (already present as the tertiary fallback).

### 🟡 MEDIUM — No `disableVerticalSwipes()` call
**Location:** Telegram setup block
On iOS Telegram, vertical swipes close the Mini App. During gameplay, a downward swipe to aim and drop can accidentally close the app.
**Fix:** Add `try { tg.disableVerticalSwipes?.(); } catch(_) {}` after `tg.expand()`.

### 🟢 LOW — No back-button handler
`tg.BackButton` is not shown or handled. Pressing the Telegram back gesture has no effect (falls through to Telegram's default, which may close the app mid-game without warning).

### ℹ️ INFO — `tg.ready()` / `tg.expand()` order is correct
SDK is initialised before game setup. Color theming calls are correctly guarded with try/catch. `tg?.HapticFeedback?.impactOccurred` uses optional chaining safely.

---

## 8. Memory Leaks

### 🔴 CRITICAL — `setTimeout` handle never cancelled (see §3 CRITICAL above)
Already detailed under Game Over Detection. This is also a logical leak: the callback closes over the outer game state and will write to it after the game has logically ended.

### 🟡 MEDIUM — Game loop started twice at page load
**Location:** Lines 882–886
```js
sizeCanvas();
updateHUD();
drawPreview();
lastTime = performance.now();
raf = requestAnimationFrame(loop);   // ← initial loop
```
Then `startGame()` also calls `raf = requestAnimationFrame(loop)` (after cancelling the first one). The initial loop runs the `render()` path with `running=false`, which is intentional for drawing the start screen. However if `startGame()` is called synchronously before the first RAF fires (theoretically impossible in browser event model, but worth noting), the cancel would cancel a not-yet-fired handle. In practice harmless but confusing.

### 🟢 LOW — Event listeners never removed
All `canvas.addEventListener` calls are permanent for the page lifetime. Since the canvas element is never destroyed, this is not a true leak. However if the game were ever embedded in a SPA and the container torn down without a full page unload, the listeners would dangle.

### ℹ️ INFO — `particles` and `flashes` arrays are self-pruning
Both are cleaned up in `render()` by splicing expired entries. Combined with `startGame()` resetting them to `[]`, no accumulation occurs across sessions.

---

## 9. Edge Cases

### 🔴 CRITICAL — Quick restart during drop cooldown (see §3 CRITICAL)
Already detailed. Stale `setTimeout` corrupts `curLevel`/`nextLevel` after restart.

### 🟠 HIGH — Rapid tap on mobile drops at stale position (see §6 CRITICAL)
Already detailed. Related edge case: a user holding their finger still and tapping repeatedly only drops at one fixed position because `touchmove` never fires.

### 🟡 MEDIUM — `dropX` not re-clamped after resize
If the canvas narrows (e.g., device rotation), `dropX` may exceed `CW - WALL - r - 2`. The next `clampDropX` call will correct it, but only on the next pointer event. Until then the ghost indicator renders outside the playfield.

### 🟢 LOW — First `dt` value after tab re-focus
`Math.min((ts - lastTime) / 1000, 0.05)` caps `dt` at 50ms. If the tab is hidden and then restored, `dt` snaps to 50ms, giving one large physics step. With `SUBSTEPS=4` each substep gets 12.5ms, during which GRAVITY=900 adds 11.25 px/s of velocity — acceptable, but could cause a visible "lurch" on high-level balls.

### 🟢 LOW — `uid` counter never reset across `startGame()` calls
This is intentional (prevents ID collision in `dangerMap`), but it means IDs grow unboundedly across sessions in the same page load. No practical issue.

### ℹ️ INFO — Level 0 balls (`🍒`, r=15) can be positioned within `WALL+r+2` = 25px of edges
`clampDropX` correctly enforces this. No issue.

---

## Summary Table

| # | Area | Severity | Issue |
|---|------|----------|-------|
| 1 | Game Over / Memory | 🔴 CRITICAL | Stale `setTimeout` corrupts state on quick restart |
| 2 | Touch Input | 🔴 CRITICAL | No `touchstart` handler — tap drops at wrong position |
| 3 | Physics | 🟠 HIGH | Chain reactions artificially delayed by `MERGE_AGE` |
| 4 | Responsive | 🟠 HIGH | Ball positions not adjusted on canvas resize |
| 5 | Game Over | 🟠 HIGH | Every dropped ball immediately starts danger timer |
| 6 | Telegram SDK | 🟡 MEDIUM | Share button uses wrong API (`switchInlineQuery`) |
| 7 | Telegram SDK | 🟡 MEDIUM | No `disableVerticalSwipes()` — swipe may close app |
| 8 | Score | 🟡 MEDIUM | `localStorage` not guarded with try/catch |
| 9 | Physics | 🟡 MEDIUM | No horizontal velocity cutoff — micro-drift on floor |
| 10 | Merge | 🟡 MEDIUM | `burst()` always uses wrong (level-0) flash radius |
| 11 | Touch Input | 🟡 MEDIUM | No `touchcancel` handler — `dropping` may lock up |
| 12 | Responsive | 🟡 MEDIUM | Fixed wall pixel thickness breaks on narrow screens |
| 13 | Physics | 🟡 MEDIUM | Balls can clip walls at high velocity |
| 14 | Game Over | 🟡 MEDIUM | `dangerMap` cleanup is fragile under dead-ball ordering |
| 15 | Responsive | 🟢 LOW | No landscape mode warning |
| 16 | Telegram SDK | 🟢 LOW | No back-button handler |
| 17 | Edge Cases | 🟢 LOW | `dropX` not re-clamped after resize |
| 18 | Physics | 🟢 LOW | O(n²) collision + per-substep array allocation |
| 19 | Memory | 🟢 LOW | Event listeners never removed (minor) |
| 20 | Edge Cases | 🟢 LOW | First frame after tab restore causes physics lurch |

---

## Recommended Fix Priority

1. **Immediately:** Store and cancel the `dropBall` `setTimeout` handle in `startGame()` (CRITICAL state corruption).
2. **Immediately:** Add `touchstart` handler to update `dropX` before drop.
3. **Before release:** Guard `localStorage` with try/catch.
4. **Before release:** Replace `tg.switchInlineQuery` with correct share API.
5. **Before release:** Add `disableVerticalSwipes()` Telegram call.
6. **Before release:** Re-clamp `dropX` and optionally nudge ball positions on resize.
7. **Polish:** Fix `burst()` flash size, add `touchcancel`, add `vx` cutoff.
