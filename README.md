[tezos_baker_blokes_eater_readme_test_build.md](https://github.com/user-attachments/files/36059675/tezos_baker_blokes_eater_readme_test_build.md)
# TEZOS BAKER : BLOKES EATER (`TEST BUILD`)

> **ブロック捕食機 // 非線形構文**
>
> A single-screen experimental sound and visual terminal that ingests Tezos blocks as raw "meat" (Raw Data), turning meaningless data into audible tension, grid digestion, and non-semantic verse.
>
> Tezosのブロックを生データ（Raw Data）として喰らい、無意味な情報を音・格子トポロジー・非線形構文へと噛み砕くシングルスクリーン実験端末。
>
> Directed by **Yagyu Ranzou** · **TOKYO / TAIPEI**

## Overview / 概要

**TEZOS BAKER : BLOKES EATER** is a zero-scroll (`100vw × 100vh`, `overflow: hidden`), single-file web prototype built with HTML, CSS, JavaScript, Web Audio API, and the TzKT API.

Instead of treating blockchain data as a conventional note or melody generator, this machine flips the hierarchy:

1. **Eat Blocks, Eat Meat / ブロックを喰らう**: Raw Tezos block slices are treated as material to be ingested, digested, and degraded into sonic texture and structural behavior.

2. **Anti-Conductor / 指揮者の不在**: Live chain data drives sound effects (`03 / BAKER`) and non-semantic verse tempo (`05 / TARTULUS`) rather than dictating a clean musical scale.

3. **Blind Pitch Drift / 盲目的なピッチドリフト**: `01 / STAKER` intentionally omits visual pitch and step indicators, pushing the operator to feel out probability weights and `⊢_DRIFT`.

4. **Snake Eater Lineage / 『Snake Eater』の系譜**: Inspired by Hideo Kojima's *Metal Gear Solid 3: Snake Eater*—surviving by consuming what surrounds you—replacing jungle rations with Tezos blocks.

## Modules & Controls / 各モジュールと操作

### Top Bar / ヘッダー

* **Title & JP Tag / タイトル・日文註記**: `TEZOS BAKER : BLOKES EATER` with `ブロック捕食機 // 非線形構文`.

* **Telemetry / テレメトリ**:

  * `SYS`: Sequencer state (`STANDBY`, `RUNNING`, `HALTED`).

  * `NET`: Feed state (`WAITING`, `CONNECTED`, `EATEN`, `FALLBACK`, `SIM_FEED`).

  * `MODE`: Fixed to `⊢_DRIFT`.

### `01 / STAKER` (`確率場` // `⊢_DRIFT`) — Left Top / 左上

Weight-driven sequencer with `square`, `triangle`, and `sawtooth` oscillators and blind pitch drift.

* **Buttons / ボタン**: `RUN` (start audio & loop), `HALT` (stop loop/step), `MUTATE` (generate & play new sequence), `ECHO` (replay last sequence).

* **Sliders (`0–100`) / スライダー**: `SELF STAKE`, `DELEGATED STAKE`, `SELECTION BIAS`, `REPEAT PENALTY`, `STEP DENSITY`, `PITCH DRIFT` (`⊢_DRIFT`).

* **Selectors / セレクター**: `STEPS` (`8 STEP` / `16 STEP`), `CLOCK` (`SLOW: 180ms`, `MED: 120ms`, `FAST: 75ms`).

### `05 / TARTULUS` (`無意味詩` // `⊗_STREAM`) — Left Bottom / 左下

Non-semantic verse generator using Tartulus-style operators (`⊗`, `⇅`, `⊥`, `𝗊`, `⨀`, `§`, `⌬`, `⧗`, `Ø`, `Θ`, `ʘ`, `∫`, `∏`), glyphs/waves (`∿∿∿`, `⚡⚡⚡`, `•。•。`, `··· ·· ····`, `░▒▓`, `ΞΞΞ`, `ΣΩₙ`, `⨈_∞`), and `[[ ... ]]` blocks.

* **Dynamic Cadence / 脈動連動**: Refresh interval scales dynamically with incoming TzKT `OPS` and block delta (`ΔT`), displaying pulse speed and volume tags (`VOL.IX // Ø`, etc.).

### `02 / MONOGRID` (`消化観測`) — Center / 中央

Monochrome (`#030503` / `#020302` ground, `#a7ff4f` phosphor green) rectangular partition and parallel micro-mutation monitor.

* **Seed Partitioning / シード分割**: Each ingested block derives a seed from its `hash` (or `level`) to split the canvas into rectangles with local phase, spacing, and fill behaviors.

* **Status Footer / ステータス表示**: Shows ingestion state (`IDLE`, `INGESTED`, `SIM_INGESTED`), active block level, ingested count (`INGESTED: n`), and hex seed (`SEED: 0x...`).

### `OPERATOR ID` (`識別端末`) — Right Top / 右上

Local operator badge with 12 selectable symmetric pixel avatars (`FACE [01]`–`FACE [12]`), handle input (`OK` or `Enter`), and deterministic title generation.

### `03 / BAKER` (`変調炉` // `CHAIN_FX`) — Right Middle / 右中

Web Audio effects chain (`BiquadFilterNode` lowpass, `WaveShaperNode` saturation, `DelayNode` + feedback loop, and master gain) controlled via `BLOCK IMPACT → FILTER`, `OPS LOAD → DRIVE`, `HASH ENTROPY → MOD`, and `DIGESTION → DELAY`.

### `04 / RAW INTAKE` (`生データ`) — Right Bottom / 右下

Displays parsed TzKT block fields (`LEVEL`, `BAKER`, `HASH`, `OPS / ΔT`, `TIME`), live **DSP MAPPING LOGIC** readouts, `POLL TZKT` (manual trigger + 10s interval), and `FREEZE CRT` (toggle canvas redraw).

### Footer / フッター

`DIRECTED BY YAGYU RANZOU` · `無意味・非線形 // NO BLOCK, NO FOOD.` · `TOKYO / TAIPEI`

## Japanese Annotations / 日本語標註一覧

| Location / 位置 | JP Tag / 標註 | Role / 役割 | 
| ----- | ----- | ----- | 
| Header / ヘッダー | `ブロック捕食機 // 非線形構文` | Block predator & non-linear syntax framing | 
| `01 / STAKER` | `確率場` | Probability field & blind weight control | 
| `02 / MONOGRID` | `消化観測` | Digestion & parallel grid observation | 
| `03 / BAKER` | `変調炉` | Modulation / DSP processing furnace | 
| `04 / RAW INTAKE` | `生データ` | Unprocessed raw block data stream | 
| `05 / TARTULUS` | `無意味詩` | Non-semantic symbol verse stream | 
| `OPERATOR ID` | `識別端末` | Operator identification terminal | 
| Footer / フッター | `無意味・非線形 // NO BLOCK, NO FOOD.` | Non-semantic / non-linear system line | 

## Test Build Notes / テスト版メモ

* **Fallback Simulation / フォールバック模擬流**: If `https://api.tzkt.io/v1/head` times out, fails, or is blocked, the test build automatically falls back to simulated blocks (`FALLBACK` / `SIM_FEED`) so audio, visuals, and Tartulus verse remain active.

* **Audio Unlock / オーディオ起動**: Browser autoplay policies require a user gesture (such as clicking `RUN`, `MUTATE`, or `ECHO`) to start or resume the `AudioContext`.

## Links & References / 関連リンク

* **TzKT API**: https://api.tzkt.io/
* **Tartulus Whitepaper / Tartulusホワイトペーパー**: https://docs.google.com/document/d/e/2PACX-1vSy_Ecv42GYFdUgnlFvYOOCk5uICh_XE4J6z0f7TWFMgcUHBSL8-U16DaSZxMhRuYtPHlJdlr_et6bc/pub)
