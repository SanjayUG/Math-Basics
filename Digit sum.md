# ⚡ FAST DIGIT SUM — CASTING OUT NINES

**🎯 Goal:** Reduce numbers to a single digit (**1–9**).

## 1. ⚡ Core Digit Sum Rules

| Rule | Action | Quick Example | 🎯 DS |
|---|---|---|---|
| **Cancel 9s & 0s** | Cross out **9s**, **0s** | `9,0,5,9,2` → `5+2` | **7** |
| **Pair to 9** | Cross out groups summing **9** | `1,6,2,5,5` → `5+5` | **1** |
| **Zero-Multiplier** | Anything × DS **9** = **9** | `16 × 81` → DS(`81`) | **9** |
| **Negative Result** | 🔄 Add **9** if negative | `2-7 = -5` → `-5+9` | **4** |
| **Mixed Fraction** | `(DS(A) × DS(C)) + DS(B)` | `44` $\frac{20}{29}$ → `(8×2)+2` | **9** |

## 2. 🔄 Division "Magic Partners"

**🎯 Goal: Make denominator DS = 1.**

| Bottom DS | Multiply Top & Bottom | Why | Status |
|---|---|---|---|
| **1** | × **1** | Already **1** | ✅ Direct |
| **2** or **5** | × **5** or **2** | `2×5 = 10 → 1` | ✅ Partner |
| **4** or **7** | × **7** or **4** | `4×7 = 28 → 1` | ✅ Partner |
| **8** | × **8** | `8×8 = 64 → 1` | ✅ Partner |
| **3, 6, 9** | Cancel common factors | Undefined division | ❌ Trap |

## 3. ⚠️ Limitations & Traps

| Trap / Limitation | Quick Example | What to Do |
|---|---|---|
| Same DS for two numbers | `125` and `152` → **8** | 🔄 Cannot distinguish; verify exact value |
| Rounded / Approximate values | `3.14 ≈ 3` | ❌ Avoid; use exact calculations |
| Denominator stays **3, 6, 9** | $\frac{1}{3}$ → Bottom DS **3** | ❌ Invalid method; calculate directly |

---

**Golden Rule:** Casting Out Nines checks divisibility and arithmetic consistency; it does not prove an answer is correct.
