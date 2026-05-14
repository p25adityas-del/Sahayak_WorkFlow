# Sahayak - HDFC × ABSLI Incentive Assistant
## Complete System Documentation

---

## Table of Contents

1. [System Overview](#system-overview)
2. [Architecture](#architecture)
3. [Data Flow](#data-flow)
4. [Calculation Engine](#calculation-engine)
5. [Loss Analysis Engine](#loss-analysis-engine)
6. [Priority Action System](#priority-action-system)
7. [Conversational AI Engine](#conversational-ai-engine)
8. [UI Components](#ui-components)
9. [State Management](#state-management)
10. [API Integration](#api-integration)

---

## System Overview

### Purpose
Sahayak is an intelligent conversational assistant that helps HDFC Branch Banking employees understand their ABSLI incentive structure for April 2026. It calculates payouts, identifies missed opportunities, and provides actionable recommendations.

### Key Features
- **Real-time Incentive Calculation**: Computes complete payout breakdown
- **Loss Detection**: Identifies 6 types of recoverable income gaps
- **Priority Actions**: Generates ranked, actionable steps
- **Hypothetical Scenarios**: "What if" analysis for decision-making
- **Bilingual Support**: English + Hinglish with auto-detection
- **Conversational AI**: Natural language understanding with 15+ intents

### Technology Stack
- **Frontend**: React 18 with Hooks
- **Backend**: Python FastAPI (localhost:8000)
- **Styling**: Inline CSS-in-JS
- **State**: React useState/useEffect
- **Language**: JavaScript/JSX

---

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER                       │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Header    │  │  ResultCard  │  │  Chat Interface  │  │
│  │ (Language)  │  │ (Dashboard)  │  │   (Messages)     │  │
│  └─────────────┘  └──────────────┘  └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                     APPLICATION LAYER                        │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │  Calculation │  │ Loss Analysis│  │  Conversational │  │
│  │    Engine    │  │    Engine    │  │   AI Engine     │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                        DATA LAYER                            │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │
│  │ API Client   │  │ State Mgmt   │  │  Data Transform │  │
│  │(fetch calls) │  │(React State) │  │  (apiToEmp)     │  │
│  └──────────────┘  └──────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                            ↕
                  ┌──────────────────┐
                  │   Backend API    │
                  │ (localhost:8000) │
                  └──────────────────┘
```

### Component Hierarchy

```
App (Root)
├── Header
│   ├── Avatar (Sahayak)
│   ├── Language Toggle (EN/HI)
│   └── Reset Button
├── Chat Container (scrollable)
│   ├── Bubble (Bot Message)
│   │   └── Fmt (Markdown formatter)
│   ├── Bubble (User Message)
│   ├── ResultCard (Special)
│   │   ├── Employee Header
│   │   ├── KPI Snapshot (WFYP Progress)
│   │   ├── KPI Grid (6 metrics)
│   │   ├── Payout Display
│   │   ├── Component Breakdown
│   │   ├── Recovery Opportunities
│   │   ├── Priority Actions
│   │   ├── Strengths
│   │   ├── Quick Questions
│   │   └── Boost Buttons
│   └── Typing Indicator
├── Quick Reply Bar
│   └── Button Array (context-aware)
└── Input Area
    ├── Textarea (auto-expanding)
    └── Send Button
```

---

## Data Flow

### Application State Flow Diagram

```
┌──────────────┐
│ APP STARTUP  │
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│  phase: "connecting" │
│  messages: []        │
│  employee: null      │
│  calc: null          │
└──────┬───────────────┘
       │
       │ initConnect()
       ▼
┌────────────────────────────┐
│ Fetch: /api/status         │
└──────┬────────────┬────────┘
       │            │
   SUCCESS       FAILURE
       │            │
       ▼            ▼
┌──────────────┐  ┌──────────────┐
│ phase:       │  │ phase:       │
│ "ask_code"   │  │ "error"      │
│              │  │              │
│ Show: Enter  │  │ Show: Start  │
│ Emp Code     │  │ API Server   │
└──────┬───────┘  └──────────────┘
       │
       │ User enters "424908"
       ▼
┌────────────────────────────────┐
│ handleCode("424908")           │
└──────┬─────────────────────────┘
       │
       │ Fetch: /api/employee/424908
       ▼
┌────────────────────────────────┐
│ Response: {                    │
│   emp_code: "424908",          │
│   emp_name: "Rahul Sharma",    │
│   wfyp_achieved: 4200000,      │
│   ... (20+ fields)             │
│ }                              │
└──────┬─────────────────────────┘
       │
       │ apiToEmp(data)
       ▼
┌────────────────────────────────┐
│ employee: {                    │
│   empCode: "424908",           │
│   empName: "Rahul Sharma",     │
│   achieved: 4200000,           │
│   tgt: 5000000,                │
│   ... (cleaned fields)         │
│ }                              │
└──────┬─────────────────────────┘
       │
       │ runCalc(employee)
       ▼
┌────────────────────────────────┐
│ calc: {                        │
│   vintage: "M13+",             │
│   achPct: 84,                  │
│   slab: 0.40,                  │
│   pm: 0.85,                    │
│   base: 14280,                 │
│   nopB: 3000,                  │
│   act: 2000,                   │
│   smp: 0,                      │
│   gross: 19280,                │
│   final: 17352,                │
│   losses: [... 6 items],       │
│   totalLoss: 15843             │
│ }                              │
└──────┬─────────────────────────┘
       │
       │ addCard(employee, calc)
       ▼
┌────────────────────────────────┐
│ phase: "chat"                  │
│                                │
│ messages: [                    │
│   { role: "bot", text: "..." },│
│   { role: "user", text: "..." },│
│   { type: "card", emp, calc }, │
│   { role: "bot", text: "hook" }│
│ ]                              │
└──────┬─────────────────────────┘
       │
       │ User: "What should I fix first?"
       ▼
┌────────────────────────────────┐
│ handleChat(question)           │
│   ↓                            │
│ answerQuestion()               │
│   ↓                            │
│ Intent: "fix_priority"         │
│   ↓                            │
│ Generate: Priority Action Plan │
└──────┬─────────────────────────┘
       │
       ▼
┌────────────────────────────────┐
│ addBot(response)               │
│                                │
│ messages: [                    │
│   ... previous,                │
│   { role: "bot", text:         │
│     "**Priority Actions...**"  │
│   }                            │
│ ]                              │
└────────────────────────────────┘
```

### Employee Data Transformation

```
API Response                    Internal Format (apiToEmp)
─────────────                   ──────────────────────────
{                               {
  emp_code: "424908"     →        empCode: "424908"
  emp_name: "Rahul"      →        empName: "Rahul Sharma"
  vintage_months: 18     →        vintageMo: 18
  wfyp_target: 5000000   →        tgt: 5000000
  wfyp_achieved: 4200000 →        achieved: 4200000
  nop: 6                 →        nop: 6
  branch_act: 1          →        brAct: 1
  sp_act: 5              →        spAct: 5
  persistency_pct: 0.82  →        persPct: 82  (×100)
  persistency_target: 0.86→       persTarget: 86 (×100)
  leakage_pct: 12.5      →        leak: 12.5
  lcr_pct: 68            →        lcr: 68
  lcr_lead: 50           →        lcrLead: 50
  lcr_positive_closure:34→        lcrClosure: 34
  updated_trad_nop: 0    →        trad: 0
  nop_target: 8          →        nopTarget: 8
  region: "Mumbai West"  →        region: "Mumbai West"
}                               }
```

---

## Calculation Engine

### Core Calculation Flow

```
┌─────────────────────────────────────────────────────────────┐
│                    runCalc(employee)                        │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐   ┌──────────────┐   ┌──────────────┐
│ Step 1:       │   │ Step 2:      │   │ Step 3:      │
│ Determine     │   │ Calculate    │   │ Get Slab     │
│ Vintage       │   │ Achievement  │   │ Rate         │
│               │   │ Percentage   │   │              │
│ vintageMo=18  │   │              │   │ achPct=84%   │
│ → "M13+"      │   │ 4.2M / 5M    │   │ vintage=M13+ │
│               │   │ = 84%        │   │ → 0.40%      │
└───────────────┘   └──────────────┘   └──────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
                  ┌──────────────────┐
                  │ Step 4:          │
                  │ Persistency      │
                  │ Multiplier       │
                  │                  │
                  │ persPct=82%      │
                  │ target=86%       │
                  │ → 0.85× (−15%)   │
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │ Step 5:          │
                  │ Calculate Base   │
                  │                  │
                  │ 4.2M × 0.40%     │
                  │    × 0.85        │
                  │ = ₹14,280        │
                  └────────┬─────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Step 6:      │  │ Step 7:      │  │ Step 8:      │
│ NOP Bonus    │  │ Activation   │  │ SMP Bonus    │
│              │  │ Bonus        │  │              │
│ nop=6        │  │ brAct=1      │  │ lcr: 68% ❌  │
│ tier: ×500   │  │ spAct=5 ✓    │  │ nop: 6 ✓     │
│ = ₹3,000     │  │ = ₹2,000     │  │ trad: 0 ❌   │
│              │  │              │  │ = ₹0 (2/3)   │
└──────────────┘  └──────────────┘  └──────────────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           ▼
                  ┌──────────────────┐
                  │ Step 9:          │
                  │ Calculate Gross  │
                  │                  │
                  │ 14,280 + 3,000   │
                  │ + 2,000 + 0      │
                  │ = ₹19,280        │
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │ Step 10:         │
                  │ Apply Cap        │
                  │                  │
                  │ min(19280,200K)  │
                  │ = ₹19,280        │
                  │ (not capped)     │
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │ Step 11:         │
                  │ Leakage Docker   │
                  │                  │
                  │ leak=12.5%       │
                  │ rate=10%         │
                  │ docker=₹1,928    │
                  └────────┬─────────┘
                           │
                           ▼
                  ┌──────────────────┐
                  │ Step 12:         │
                  │ Final Payout     │
                  │                  │
                  │ 19,280 - 1,928   │
                  │ = ₹17,352        │
                  └──────────────────┘
```

### Detailed Calculation Formulas

#### 1. Vintage Determination
```javascript
if (vintageMo <= 3)  → "M0-M3"
if (vintageMo <= 12) → "M4-M12"
else                 → "M13+"
```

#### 2. Achievement Percentage
```
achPct = (achieved / target) × 100
       = (4,200,000 / 5,000,000) × 100
       = 84%
```

#### 3. Slab Rate Matrix

**M13+ Vintage:**
```
Achievement     Rate      Example Base (on 4.2M)
─────────────────────────────────────────────────
< 70%           0.00%     ₹0         ⚠️ CRITICAL
70-84%          0.40%     ₹16,800
85-99%          0.60%     ₹25,200
100-124%        1.00%     ₹42,000
125-149%        1.10%     ₹46,200
150-199%        1.20%     ₹50,400
200-299%        1.30%     ₹54,600
300%+           1.50%     ₹63,000
```

**M0-M3 & M4-M12 Vintage:**
```
Achievement     Rate      
─────────────────────────
< 60%           0.00%     
60-84%          0.40%     
85-99%          0.60%     
100-124%        1.00%     
125-149%        1.10%     
150-199%        1.20%     
200-299%        1.30%     
300%+           1.50%     
```

#### 4. Persistency Multiplier

**M0-M3 Vintage:** Always 1.00× (no penalty/bonus)

**M4-M12 & M13+ Vintage:**
```
Persistency          Multiplier    Impact on Base
──────────────────────────────────────────────────
< 76%                0.50×         −50% (severe)
76-80%               0.70×         −30%
81-85%               0.85×         −15%
86-89% (target±3)    1.00×         No change
90-91%               1.10×         +10%
92%+                 1.15×         +15% (bonus)
```

Example:
```
Base without persistency: 4.2M × 0.40% × 1.00 = ₹16,800
Base with 82% persistency: 4.2M × 0.40% × 0.85 = ₹14,280
Penalty: ₹2,520/month (₹30,240/year)
```

#### 5. NOP Bonus Tiers

```
Policies    M0-M3      M4-M12     M13+       Notes
────────────────────────────────────────────────────────
0-1         ₹0         ₹0         ₹0         
2           ₹1,000     ₹0         ₹0         
3           ₹1,500     ₹1,500     ₹0         
4           ₹2,000     ₹2,000     ₹2,000     ← SMP threshold
5           ₹2,500     ₹2,500     ₹2,500     Rate: ×₹500
6           ₹3,000     ₹3,000     ₹3,000     Rate: ×₹500
7           ₹3,500     ₹3,500     ₹3,500     Rate: ×₹500
8+          NOP×₹600   NOP×₹600   NOP×₹600   RETROACTIVE!
```

**Key Insight: 7→8 Jump**
```
At 7 policies: 7 × ₹500 = ₹3,500
At 8 policies: 8 × ₹600 = ₹4,800
────────────────────────────────
Gain from 1 policy: ₹1,300 (37% increase!)
Annual value: ₹15,600

This is the HIGHEST single-policy ROI in the structure.
```

#### 6. Activation Bonus

**OR Logic (Either path qualifies):**
```
Path 1: Branch Activations ≥ 2    → ₹2,000/month
        OR
Path 2: SP Activations ≥ 4        → ₹2,000/month

Note: Both paths = still ₹2,000 (not additive)
```

Example:
```
brAct = 1, spAct = 5
→ Branch: 1 < 2 (NO)
→ SP: 5 ≥ 4 (YES) ✓
→ Qualified: ₹2,000
```

#### 7. SMP Bonus

**AND Logic (ALL criteria required):**
```
Criterion 1: LCR ≥ 75%              ← Lead Conversion Rate
    AND
Criterion 2: NOP ≥ 4 policies       ← Number of Policies
    AND
Criterion 3: Traditional ≥ 1        ← Traditional product sale

If ALL three met → ₹1,500/month (₹18,000/year)
If 2/3 met      → ₹0 (nothing)
If 1/3 met      → ₹0 (nothing)
```

Example:
```
lcr = 68%  → NO (need 75%)
nop = 6    → YES (≥4) ✓
trad = 0   → NO (need 1)
────────────────────────
Result: 2/3 met → ₹0
```

**LCR Calculation:**
```
LCR = (Positive Closures / Total Leads) × 100
    = (34 / 50) × 100
    = 68%

Gap to 75%:
Need closures: ceil(50 × 0.75) = 38
Current: 34
Gap: 4 more lead conversions needed
```

#### 8. Gross Calculation
```
Gross = Base + NOP + Activation + SMP
      = 14,280 + 3,000 + 2,000 + 0
      = ₹19,280
```

#### 9. Cap Application
```
Capped = min(Gross, 200,000)
       = min(19,280, 200,000)
       = ₹19,280

wasCapped = (Gross > 200,000)
          = false
```

**Cap Hit Scenario:**
```
If Gross = ₹235,000
→ Capped = ₹200,000
→ wasCapped = true
→ Loss = ₹35,000 unearned
```

#### 10. Leakage Docker

**Docker Rate Bands:**
```
Leakage %       Docker Rate    Example (on ₹19,280)
────────────────────────────────────────────────────
0-4.9%          0%             ₹0
5-9.9%          5%             ₹964
10-14.9%        10%            ₹1,928
15-19.9%        15%            ₹2,892
20-29.9%        20%            ₹3,856
30-39.9%        30%            ₹5,784
40-49.9%        40%            ₹7,712
50%+            50%            ₹9,640
```

Example:
```
leak = 12.5%
→ Falls in 10-14.9% band
→ Docker rate = 10%
→ Docker amount = ₹19,280 × 0.10 = ₹1,928
```

**Leakage Definition:**
```
Leakage = Proposals submitted but not issued
        = (Pending + Lost) / Total Proposals × 100

Common causes:
- Medical delays
- Document incomplete
- Customer dropout
- Underwriting stuck
```

#### 11. Final Payout
```
Final = Capped - Docker
      = 19,280 - 1,928
      = ₹17,352 per month
      
Annual = ₹17,352 × 12 = ₹208,224
```

### Complete Calculation Summary Table

```
╔═══════════════════════════════════════════════════════════╗
║            APRIL 2026 INCENTIVE BREAKDOWN                 ║
╠═══════════════════════════════════════════════════════════╣
║ EMPLOYEE: Rahul Sharma (424908)                          ║
║ VINTAGE: M13+ (18 months)                                ║
║ REGION: Mumbai West                                      ║
╠═══════════════════════════════════════════════════════════╣
║ WFYP ACHIEVEMENT                                         ║
║ ─────────────────────────────────────────────────────── ║
║ Target:           ₹50,00,000                             ║
║ Achieved:         ₹42,00,000                             ║
║ Percentage:       84%                                    ║
║ Slab Rate:        0.40% (70-84% band)                    ║
╠═══════════════════════════════════════════════════════════╣
║ PERSISTENCY                                              ║
║ ─────────────────────────────────────────────────────── ║
║ Actual:           82%                                    ║
║ Target:           86%                                    ║
║ Multiplier:       0.85× (−15% penalty)                   ║
╠═══════════════════════════════════════════════════════════╣
║ INCENTIVE COMPONENTS                                     ║
║ ─────────────────────────────────────────────────────── ║
║ Base Incentive:   ₹14,280                                ║
║   (42L × 0.40% × 0.85)                                   ║
║                                                          ║
║ NOP Bonus:        ₹3,000                                 ║
║   (6 policies × ₹500)                                    ║
║                                                          ║
║ Activation:       ₹2,000                                 ║
║   (SP 5/4 qualified ✓)                                   ║
║                                                          ║
║ SMP Bonus:        ₹0                                     ║
║   (2/3 criteria met ❌)                                  ║
║   ├─ LCR: 68% ❌ (need 75%)                             ║
║   ├─ NOP: 6 ✓ (≥4)                                      ║
║   └─ Trad: 0 ❌ (need 1)                                ║
╠═══════════════════════════════════════════════════════════╣
║ GROSS:            ₹19,280                                ║
║ Cap Adjustment:   ₹0 (below ₹2L)                         ║
║ Leakage Docker:   −₹1,928 (10% on 12.5% leakage)        ║
╠═══════════════════════════════════════════════════════════╣
║ FINAL PAYOUT:     ₹17,352 /month                         ║
║ ANNUAL:           ₹2,08,224 /year                        ║
╚═══════════════════════════════════════════════════════════╝
```

---

## Loss Analysis Engine

### Loss Detection Flow

```
┌─────────────────────────────────────────────────────────────┐
│              Loss Analysis: runCalc() Part 2                │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐   ┌──────────────┐   ┌──────────────┐
│ LOSS TYPE 1:  │   │ LOSS TYPE 2: │   │ LOSS TYPE 3: │
│ WFYP Slab Gap │   │ Persistency  │   │ NOP Tier Gap │
│               │   │ Penalty      │   │              │
│ Check: Is     │   │              │   │ Check: Next  │
│ there a       │   │ Check: pm<1? │   │ tier within  │
│ higher slab   │   │ AND not M0-M3│   │ reach?       │
│ within reach? │   │              │   │              │
└───────┬───────┘   └──────┬───────┘   └──────┬───────┘
        │                  │                  │
    [ANALYZE]          [ANALYZE]          [ANALYZE]
        │                  │                  │
        ▼                  ▼                  ▼
┌───────────────┐   ┌──────────────┐   ┌──────────────┐
│ Gap: ₹50K     │   │ Gap: 4%      │   │ Gap: 1 policy│
│ Lift: ₹7,395  │   │ Loss: ₹2,520 │   │ Gain: ₹500   │
│ Est: 1 policy │   │ Cause: 4 lap │   │ 6→7 tier     │
│ Priority:     │   │ Priority:    │   │ Priority:    │
│ MEDIUM        │   │ MEDIUM       │   │ HIGH (near)  │
└───────────────┘   └──────────────┘   └──────────────┘

        │                  │                  │
        └──────────────────┼──────────────────┘
                           ▼
                  ┌────────────────┐
                  │ Continue scan  │
                  │ for 3 more...  │
                  └────────┬───────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌───────────────┐   ┌──────────────┐   ┌──────────────┐
│ LOSS TYPE 4:  │   │ LOSS TYPE 5: │   │ LOSS TYPE 6: │
│ SMP Missed    │   │ Activation   │   │ Leakage      │
│               │   │ Missed       │   │ Docker       │
│ Check: smp=0? │   │              │   │              │
│ How many met? │   │ Check: not   │   │ Check:       │
│               │   │ qualified?   │   │ docker > 0?  │
└───────┬───────┘   └──────┬───────┘   └──────┬───────┘
        │                  │                  │
    [ANALYZE]          [ANALYZE]          [ANALYZE]
        │                  │                  │
        ▼                  ▼                  ▼
┌───────────────┐   ┌──────────────┐   ┌──────────────┐
│ 2/3 met       │   │ Br: 1/2      │   │ Current: 10% │
│ Missing: LCR  │   │ SP: 3/4      │   │ Next: <10%   │
│ + Traditional │   │ Gap: 1 step  │   │ Saving: ₹964 │
│ Gain: ₹1,500  │   │ Gain: ₹2,000 │   │ Loss: ₹1,928 │
│ Priority:     │   │ Priority:    │   │ Priority:    │
│ HIGH (2/3)    │   │ HIGH (near)  │   │ HIGH (10%)   │
└───────────────┘   └──────────────┘   └──────────────┘

        │                  │                  │
        └──────────────────┼──────────────────┘
                           ▼
                  ┌────────────────────┐
                  │ Compile all losses │
                  │ into losses[]      │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │ Sort by:           │
                  │ 1. Priority level  │
                  │ 2. Amount (desc)   │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │ losses = [         │
                  │   { id: "smp",     │
                  │     amt: 1500,     │
                  │     pri: "high"},  │
                  │   { id: "act",     │
                  │     amt: 2000,     │
                  │     pri: "high"},  │
                  │   ...              │
                  │ ]                  │
                  │                    │
                  │ totalLoss: ₹15,843 │
                  └────────────────────┘
```

### Loss Type Details

#### 1. WFYP Slab Gap

**Detection Logic:**
```javascript
for (const nextSlab of slabThresholds) {
  if (achPct < nextSlab.percentage && nextSlab.rate > currentSlab) {
    // Found a higher slab we haven't reached
    
    // Calculate gap
    const needWfyp = (nextSlab.percentage / 100) * target;
    const gap = needWfyp - achieved;
    
    // Calculate lift
    const newBase = needWfyp * (nextSlab.rate / 100) * pm;
    const lift = newBase - currentBase;
    
    // Estimate policies
    const avgPremium = achieved / nop;
    const estPolicies = Math.ceil(gap / avgPremium);
    
    // Determine priority
    const isCritical = (vintage === "M13+" && achPct < 70);
    const priority = isCritical ? "critical" : "medium";
    
    losses.push({ id: "slab", amount: lift, priority, ... });
    break; // Only show next slab
  }
}
```

**Example:**
```
Current:    84% → 0.40% slab → Base ₹14,280
Next:       85% → 0.60% slab → Base ₹21,675
─────────────────────────────────────────────
Gap:        ₹50,000 WFYP
Lift:       ₹7,395/month (₹88,740/year)
Estimate:   1 policy @ ₹700K avg premium
Priority:   MEDIUM (not critical since >70%)
```

**M13+ Critical Case:**
```
Current:    65% → 0.00% slab → Base ₹0  ⚠️
Next:       70% → 0.40% slab → Base ₹16,800
─────────────────────────────────────────────
Gap:        ₹250,000 WFYP
Lift:       ₹16,800/month (from ZERO!)
Estimate:   ~2 policies needed
Priority:   CRITICAL (base completely zeroed)

Message: "M13+ — at 65%, base earns ZERO below 70%. 
         Everything else secondary until this crosses."
```

#### 2. Persistency Penalty

**Detection Logic:**
```javascript
if (pm < 1.00 && vintage !== "M0-M3" && slab > 0) {
  // There's a persistency penalty
  
  const fullBase = achieved * (slab / 100); // Without penalty
  const persLoss = fullBase - currentBase;
  
  const gap = targetPersistency - actualPersistency;
  const nextBand = determineNextBand(actualPersistency);
  
  const estLapsed = Math.round((100 - actualPersistency) / 5);
  
  const priority = persLoss > 2000 ? "high" : "medium";
  
  losses.push({ id: "persistency", amount: persLoss, priority, ... });
}
```

**Example:**
```
Full base (1.00×):     ₹16,800
Current base (0.85×):  ₹14,280
─────────────────────────────────
Loss:                  ₹2,520/month (₹30,240/year)
Cause:                 82% vs 86% target (−4% points)
Est. lapsed:           ~4 policies
Next band:             86% → 1.00× (no penalty)
Potential gain:        ₹2,520/month if fixed
Priority:              MEDIUM
```

**Band-by-band impact:**
```
Current State: 82% → 0.85× → ₹14,280

If reach 86%:  86% → 1.00× → ₹16,800  (+₹2,520)
If reach 90%:  90% → 1.10× → ₹18,480  (+₹4,200)
If reach 92%:  92% → 1.15× → ₹19,320  (+₹5,040)
```

#### 3. NOP Tier Gap

**Detection Logic:**
```javascript
if (nop < 8) {
  const nopTiers = [
    { nop: 2, bonus: vintageBonus(2) },
    { nop: 3, bonus: vintageBonus(3) },
    { nop: 4, bonus: 2000 },
    { nop: 5, bonus: 2500 },
    { nop: 7, bonus: 3500 },
    { nop: 8, bonus: 4800 }, // Retroactive
  ];
  
  const nextTier = nopTiers.find(t => t.nop > currentNop && t.bonus > currentBonus);
  
  if (nextTier) {
    const gain = nextTier.bonus - currentBonus;
    const gap = nextTier.nop - currentNop;
    
    const priority = (gap === 1) ? "high" : "medium";
    
    // Special: 7→8 is always HIGH
    if (currentNop === 7) priority = "high";
    
    losses.push({ id: "nop", amount: gain, priority, ... });
  }
}
```

**Example: 6→7 Jump**
```
Current:      6 policies → ₹3,000 (6 × ₹500)
Next tier:    7 policies → ₹3,500 (7 × ₹500)
─────────────────────────────────────────────
Gap:          1 policy
Gain:         ₹500/month (₹6,000/year)
Priority:     HIGH (only 1 away)
```

**Special Case: 7→8 Jump**
```
Current:      7 policies → ₹3,500 (7 × ₹500)
Next tier:    8 policies → ₹4,800 (8 × ₹600 RETROACTIVE)
─────────────────────────────────────────────────────────
Gap:          1 policy
Gain:         ₹1,300/month (₹15,600/year)
Priority:     HIGH (biggest single-policy ROI)

Message: "7 policies — just 1 more! Rate ₹500→₹600 
         retroactive: ₹3,500→₹4,800. One policy = 
         +₹1,300/month. Highest ROI move right now."
```

#### 4. SMP Bonus Gap

**Detection Logic:**
```javascript
if (smp === 0) {
  const criteria = {
    lcr: (lcr >= 75),
    nop: (nop >= 4),
    trad: (trad >= 1)
  };
  
  const metCount = Object.values(criteria).filter(Boolean).length;
  
  const unmet = [];
  if (!criteria.lcr) {
    const lcrGap = Math.ceil(lcrLead * 0.75) - lcrClosure;
    unmet.push(`LCR ${lcr}%→75% (${lcrGap} more conversions)`);
  }
  if (!criteria.nop) {
    unmet.push(`NOP ${nop}→4 (${4-nop} more policies)`);
  }
  if (!criteria.trad) {
    unmet.push(`1 Traditional policy`);
  }
  
  const priority = (metCount >= 2) ? "high" : "medium";
  
  losses.push({ 
    id: "smp", 
    amount: 1500, 
    priority, 
    meta: { metCount, unmet }
  });
}
```

**Example: 2/3 Met (High Priority)**
```
✅ LCR:        68% ❌ → Need 75% (4 more lead conversions)
✅ NOP:        6 ✓  → Already ≥4
❌ Traditional: 0 ❌ → Need 1 sale
────────────────────────────────────────────────────────
Status:       2/3 criteria met
Current:      ₹0
Potential:    ₹1,500/month (₹18,000/year)
Priority:     HIGH (only 2 missing items)

Message: "2/3 criteria met (NOP ✅). Only LCR 68%→75% 
         + 1 Traditional policy left — fix it, 
         ₹1,500/month + ₹18,000/year unlocked."
```

**Example: 1/3 Met (Medium Priority)**
```
❌ LCR:        68% → Need 75%
✅ NOP:        6 ✓
❌ Traditional: 0 → Need 1
────────────────────────────────────
Status:       1/3 criteria met
Priority:     MEDIUM (need 2 fixes)

Message: "1/3 criteria met. Need: LCR 68%→75% + 
         1 Traditional policy. All 3 must be met together."
```

#### 5. Activation Gap

**Detection Logic:**
```javascript
if (!actQual) {
  const brGap = Math.max(0, 2 - brAct);
  const spGap = Math.max(0, 4 - spAct);
  
  // Determine easiest path
  const path = (brGap <= spGap) ? "branch" : "sp";
  const gap = Math.min(brGap, spGap);
  
  // Special: 1 away on either = HIGH
  const priority = (brAct === 1 || spAct >= 3) ? "high" : "medium";
  
  losses.push({ 
    id: "activation", 
    amount: 2000, 
    priority,
    meta: { brGap, spGap, path }
  });
}
```

**Example: Both Paths Close**
```
Branch:       1/2 (need 1 more)
SP:           3/4 (need 1 more)
──────────────────────────────────────
Either path:  ₹2,000/month
Priority:     HIGH (1 step on either)

Message: "Branch 1/2 and SP 3/4 — either path, 
         1 step = ₹2,000/month. Whichever comes first."
```

**Example: Branch Path Easier**
```
Branch:       0/2 (need 2)
SP:           1/4 (need 3)
──────────────────────────────────────
Best path:    Branch (only 2 vs 3)
Priority:     MEDIUM (not 1-away)

Message: "Branch 0/2, SP 1/4. 2 branch activations → 
         ₹2,000/month. Call 2 inactive branch RMs."
```

#### 6. Leakage Docker

**Detection Logic:**
```javascript
if (leakDock > 0) {
  // Find next lower band
  const nextBand = getNextLowerBand(currentLeakage);
  const nextRate = leakRate(nextBand - 1);
  
  const saving = capped * (currentRate - nextRate);
  
  const estLeakPols = Math.round(nop * leakage / 100);
  
  const priority = (leakage >= 20) ? "critical" : "high";
  
  losses.push({
    id: "leakage",
    amount: leakDock, // Current loss
    priority,
    meta: { nextBand, saving, estLeakPols }
  });
}
```

**Example: 12.5% Leakage**
```
Current:      12.5% leakage → 10% docker → −₹1,928/month
Next band:    <10% leakage → 5% docker → −₹964/month
─────────────────────────────────────────────────────────
Current loss: ₹1,928/month (₹23,136/year)
Saving:       ₹964/month if below 10%
Est. pending: ~1 proposal stuck
Priority:     HIGH (10% docker)

Message: "12.5% leakage — 10% docker cuts ₹1,928/month. 
         ~1 pending proposal not issued. Get below 10% = 
         save ₹964/month."
```

**Critical Case: 25% Leakage**
```
Current:      25% leakage → 20% docker → −₹3,856/month
Next band:    <20% leakage → 15% docker → −₹2,892/month
─────────────────────────────────────────────────────────
Current loss: ₹3,856/month (₹46,272/year)
Saving:       ₹964/month if below 20%
Est. pending: ~2-3 proposals
Priority:     CRITICAL (>20% docker)

Message: "25% leakage — 20% docker cuts ₹3,856/month. 
         ~3 pending proposals not issued. Follow up TODAY."
```

### Loss Prioritization Algorithm

```javascript
// Priority order mapping
const priorityOrder = {
  critical: 0,
  high: 1,
  medium: 2
};

// Sort losses
losses.sort((a, b) => {
  // First by priority level
  const priDiff = priorityOrder[a.priority] - priorityOrder[b.priority];
  if (priDiff !== 0) return priDiff;
  
  // Then by amount (descending)
  return b.amount - a.amount;
});

// Calculate total
const totalLoss = losses.reduce((sum, loss) => sum + loss.amount, 0);
```

**Result:**
```
losses = [
  { id: "smp", amount: 1500, priority: "high", annual: 18000 },
  { id: "activation", amount: 2000, priority: "high", annual: 24000 },
  { id: "leakage", amount: 1928, priority: "high", annual: 23136 },
  { id: "nop", amount: 500, priority: "high", annual: 6000 },
  { id: "slab", amount: 7395, priority: "medium", annual: 88740 },
  { id: "persistency", amount: 2520, priority: "medium", annual: 30240 }
]

totalLoss = 15,843 /month
totalAnnual = 190,116 /year
```

---

## Priority Action System

### Action Generation Flow

```
┌─────────────────────────────────────────────────────────────┐
│          Priority Action Generation Algorithm               │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │ Scan current state │
                  │ + loss analysis    │
                  └─────────┬──────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐   ┌──────────────┐   ┌──────────────┐
│ RULE 1:       │   │ RULE 2:      │   │ RULE 3:      │
│ M13+ <70%?    │   │ Leakage ≥20%?│   │ SMP 2/3 met? │
│               │   │              │   │              │
│ ⚠️ CRITICAL   │   │ 🔴 CRITICAL  │   │ 🟠 HIGH      │
│ pri: 1        │   │ pri: 3       │   │ pri: 4       │
└───────────────┘   └──────────────┘   └──────────────┘

        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
                  ┌────────────────────┐
                  │ Continue checking  │
                  │ more conditions... │
                  └─────────┬──────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌───────────────┐   ┌──────────────┐   ┌──────────────┐
│ RULE 4:       │   │ RULE 5:      │   │ RULE 6:      │
│ Activation    │   │ NOP gap = 1? │   │ Persistency  │
│ 1 step away?  │   │              │   │ <0.85?       │
│               │   │ Esp. 7→8     │   │              │
│ 🟠 HIGH       │   │ 🟠 HIGH      │   │ 🟡 MEDIUM    │
│ pri: 5        │   │ pri: 6       │   │ pri: 7       │
└───────────────┘   └──────────────┘   └──────────────┘

        │                   │                   │
        └───────────────────┼───────────────────┘
                            ▼
                  ┌────────────────────┐
                  │ Sort by priority   │
                  │ number (1-10)      │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │ actions = [        │
                  │   {p:"🔴", t:"...", │
                  │    pri:1},         │
                  │   {p:"🟠", t:"...", │
                  │    pri:4},         │
                  │   ...              │
                  │ ]                  │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │ Display top 5      │
                  │ in ResultCard      │
                  └────────────────────┘
```

### Priority Rules (Complete List)

```javascript
const actions = [];

// ═══════════════════════════════════════════════════════════
// CRITICAL RULES (pri: 1-3)
// ═══════════════════════════════════════════════════════════

// RULE 1: M13+ below 70% (Base = ₹0)
if (vintage === "M13+" && achPct < 70) {
  const gap = Math.ceil(tgt * 0.70) - achieved;
  const estPols = Math.ceil(gap / avgPrem);
  
  actions.push({
    p: "🔴",
    t: `M13+ CRITICAL: Base = ZERO right now. Cross ${inr(tgt*0.70)} 
        WFYP (gap: ~${estPols} policies). Everything else is secondary.`,
    pri: 1
  });
}

// RULE 2: M13+ in 70-85% band (need slab upgrade)
else if (vintage === "M13+" && achPct < 85) {
  const gap = Math.ceil(tgt * 0.85) - achieved;
  const estPols = Math.ceil(gap / avgPrem);
  const slabGain = losses.find(l => l.id === "slab")?.amount || 0;
  
  actions.push({
    p: "🔴",
    t: `Slab upgrade: ${pct(achPct)} → 85% needs ~${estPols} more 
        policies. Rate doubles 0.40%→0.60% = +${inr(slabGain)}/month.`,
    pri: 2
  });
}

// RULE 3: High leakage (≥20%)
if (leakDock > 0 && leak >= 20) {
  const leakMeta = losses.find(x => x.id === "leakage")?.meta;
  
  actions.push({
    p: "🔴",
    t: `High leakage: ${pct(leak)} cutting ${inr(leakDock)}/month. 
        Follow up ~${leakMeta?.estLeakPols} pending proposals today.`,
    pri: 3
  });
}

// ═══════════════════════════════════════════════════════════
// HIGH PRIORITY RULES (pri: 4-6)
// ═══════════════════════════════════════════════════════════

// RULE 4: SMP 2/3 met
const smpMet = [smpD.lcr, smpD.nop, smpD.trad].filter(Boolean).length;
if (smpMet === 2 && smp === 0) {
  const missing = !smpD.lcr ? `LCR needs ${(75-lcr).toFixed(1)}% more` :
                  !smpD.trad ? `1 Traditional policy` :
                  `NOP ${nop}→4`;
  
  actions.push({
    p: "🟠",
    t: `SMP: 2/3 done. Only ${missing} left = ₹1,500/month. 
        Fix this week = ₹18,000/year locked.`,
    pri: 4
  });
}

// RULE 5: Activation 1 step away
if (!actQual && (brAct === 1 || spAct >= 3)) {
  const tip = brAct === 1 && spAct >= 3 ?
              "1 branch OR 1 SP — whichever first" :
              brAct === 1 ?
              "1 more branch (call inactive RM, co-close 1 policy)" :
              `${4-spAct} more SP (share warm leads)`;
  
  actions.push({
    p: "🟠",
    t: `Activation 1 step away: ${tip} = ₹2,000/month.`,
    pri: 5
  });
}

// RULE 6: NOP gap = 1 (especially 7→8)
const nopLoss = losses.find(x => x.id === "nop");
if (nopLoss?.meta?.nopGap === 1) {
  const msg = nop === 7 ?
              `NOP: 7→8 is ₹1,300 for ONE policy (rate upgrade 
               retroactive on all 8). Biggest single-policy ROI.` :
              `NOP ${nop}→${nopLoss.meta.nextTier?.nop}: just 1 policy = 
               +${inr(nopLoss.amount)}/month (${inr(nopLoss.amount*12)}/year).`;
  
  actions.push({
    p: "🟠",
    t: msg,
    pri: 6
  });
}

// ═══════════════════════════════════════════════════════════
// MEDIUM PRIORITY RULES (pri: 7-10)
// ═══════════════════════════════════════════════════════════

// RULE 7: Persistency penalty
if (pm < 0.85 && vintage !== "M0-M3") {
  const persLoss = losses.find(x => x.id === "persistency");
  
  actions.push({
    p: "🟡",
    t: `Persistency ${pct(persPct)}: ${Math.round((1-pm)*100)}% 
        penalty = −${inr(persLoss?.amount)}/month. Pull lapsed list, 
        call for revivals.`,
    pri: 7
  });
}

// RULE 8: Activation unclaimed (not 1-away)
if (!actQual && brAct === 0 && spAct < 3) {
  actions.push({
    p: "🟡",
    t: `Activation unclaimed: Br ${brAct}/2, SP ${spAct}/4. 
        Coordinate with 1 branch RM or 3+ SPs this week.`,
    pri: 8
  });
}

// RULE 9: Leakage <20% (still costing money)
if (leakDock > 0 && leak < 20) {
  const leakMeta = losses.find(x => x.id === "leakage")?.meta;
  
  actions.push({
    p: "🟡",
    t: `Leakage ${pct(leak)}: −${inr(leakDock)}/month. Follow up 
        ~${leakMeta?.estLeakPols} pending proposals → save 
        ${inr(leakMeta?.leakSaving)}/month.`,
    pri: 9
  });
}

// RULE 10: SMP 0-1 criteria met
if (smpMet < 2 && smp === 0) {
  const unmet = [];
  if (!smpD.lcr) unmet.push(`LCR→75%`);
  if (!smpD.nop) unmet.push(`NOP→4`);
  if (!smpD.trad) unmet.push(`1 Trad policy`);
  
  actions.push({
    p: "🟢",
    t: `SMP ${smpMet}/3: Need ${unmet.join(", ")} — all 3 together = 
        ₹1,500/month.`,
    pri: 10
  });
}

// RULE 11: Next slab within reach (not M13+ <70%)
if (vintage !== "M13+" || achPct >= 70) {
  for (const ns of [{ p: 100, r: 1.00 }, { p: 125, r: 1.10 }, { p: 150, r: 1.20 }]) {
    if (achPct < ns.p && achPct >= ns.p - 25 && ns.r > slab) {
      const gap = Math.ceil((ns.p / 100) * tgt) - achieved;
      const estPols = Math.ceil(gap / avgPrem);
      const slabGain = losses.find(l => l.id === "slab")?.amount || 0;
      
      if (slabGain > 0 && gap > 0) {
        actions.push({
          p: "🟢",
          t: `Next slab: ~${estPols} more policies to cross ${ns.p}% = 
              rate ${slab}%→${ns.r}% = +${inr(slabGain)}/month.`,
          pri: 11
        });
        break;
      }
    }
  }
}

// Sort and return top 5
actions.sort((a, b) => a.pri - b.pri);
return actions.slice(0, 5);
```

### Action Examples by Scenario

#### Scenario A: High Performer (90%+ achievement)
```
Priority Actions:

🟠 NOP 7→8: 1 policy = +₹1,300/month retroactive upgrade
🟠 Persistency 88%: Just 2% to 90% = 1.00× → 1.10× (+₹4,200)
🟡 Leakage 8%: ~1 pending proposal → save ₹964/month
🟢 Next slab: ~3 policies to 125% = 1.00%→1.10% rate
```

#### Scenario B: Struggling (M13+ at 65%)
```
Priority Actions:

🔴 M13+ CRITICAL: Base = ZERO. Cross 70% (gap: ₹250K = ~2 policies)
    Everything else is secondary until this crosses.

(Other actions hidden until critical issue resolved)
```

#### Scenario C: Middle Performer (80%)
```
Priority Actions:

🟠 SMP: 2/3 done. Only Traditional policy left = ₹1,500/month
🟠 Activation 1 step: Branch 1/2 or SP 3/4 = ₹2,000/month
🟠 NOP 6→7: Just 1 policy = +₹500/month
🟡 Persistency 78%: 0.70× penalty = −₹5,040/month
🟡 Leakage 15%: Follow up 2 proposals → save ₹1,928/month
```

---

## Conversational AI Engine

### Natural Language Understanding (NLU) Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                  User Input Processing                       │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
        ┌───────────────────────────────────────┐
        │ "Mera payout kitna hai aur kaise      │
        │  increase kar sakta hoon 3000 rupees?"│
        └───────────────┬───────────────────────┘
                        │
        ┌───────────────┴───────────────┐
        ▼                               ▼
┌────────────────────┐     ┌──────────────────────┐
│ STEP 1:            │     │ STEP 2:              │
│ Language Detection │     │ Normalize & Clean    │
│                    │     │                      │
│ Scan for markers:  │     │ Lowercase            │
│ ['mera','kitna',   │     │ Trim spaces          │
│  'kaise','hai']    │     │ Remove punctuation   │
│                    │     │                      │
│ Count: 4 markers   │     │ Result:              │
│ → hinglish ✓       │     │ "mera payout kitna   │
│                    │     │  hai aur kaise       │
│                    │     │  increase kar sakta  │
│                    │     │  hoon 3000 rupees"   │
└────────────────────┘     └──────────────────────┘
        │                               │
        └───────────────┬───────────────┘
                        ▼
        ┌──────────────────────────────────┐
        │ STEP 3:                          │
        │ Extract Entities                 │
        │                                  │
        │ Numbers:    [3000]               │
        │ Percentages: []                  │
        │ Keywords:   ['payout','increase']│
        └──────────────┬───────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────┐
        │ STEP 4:                          │
        │ Intent Classification             │
        │                                  │
        │ Scan 15+ intent patterns...     │
        │                                  │
        │ Match: "boost"                   │
        │ Trigger: contains 'increase' +   │
        │          number 3000             │
        │ Confidence: HIGH (10 + 2 = 12)   │
        └──────────────┬───────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────┐
        │ STEP 5:                          │
        │ Route to Handler                 │
        │                                  │
        │ Intent: "boost"                  │
        │ Params: { amount: 3000,          │
        │           language: "hinglish" } │
        │                                  │
        │ Call: buildBoostPlan(3000, ...)  │
        └──────────────┬───────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────┐
        │ STEP 6:                          │
        │ Generate Response                │
        │                                  │
        │ **Rahul ka Plan: +₹3,000/month** │
        │ Current: ₹17,352 → ₹20,352       │
        │                                  │
        │ ✅ Is month ho sakta hai:        │
        │                                  │
        │ **Step 1: Activation Bonus**     │
        │ • Branch 1 aur chahiye...        │
        │                                  │
        │ **Step 2: SMP Bonus**            │
        │ • LCR 4 aur convert...           │
        └──────────────┬───────────────────┘
                       │
                       ▼
        ┌──────────────────────────────────┐
        │ STEP 7:                          │
        │ Format & Display                 │
        │                                  │
        │ Parse markdown                   │
        │ Apply styling                    │
        │ Render in Bubble component       │
        └──────────────────────────────────┘
```

### Intent Classification System

```javascript
const intents = {
  // ───────────────────────────────────────────────────────────
  // PERSONAL CONTEXT INTENTS
  // ───────────────────────────────────────────────────────────
  
  boost: {
    keywords: ['increase', 'boost', 'improve', 'raise', 'badhao', 'zyada'],
    triggers: (q) => {
      if (q.includes('how can i') || q.includes('kaise')) {
        // Extract amount from query
        const amount = numbers.find(n => n >= 1000 && n <= 100000);
        if (amount) return amount; // Return target amount
      }
      return null;
    },
    handler: (amount, emp, calc, lang) => buildBoostPlan(amount, emp, calc, lang)
  },
  
  current_payout: {
    keywords: ['my', 'mera', 'current', 'abhi', 'payout', 'incentive', 'kitna'],
    triggers: (q) => {
      return (q.includes('my') || q.includes('mera')) && 
             (q.includes('current') || q.includes('abhi')) &&
             (q.includes('payout') || q.includes('incentive') || q.includes('kitna'));
    },
    handler: (emp, calc, lang) => {
      const isHin = lang === "hinglish";
      const H = (en, hi) => isHin ? hi : en;
      
      return H(
        `Your current April 2026 payout is **${inr(calc.final)}/month**.

Breakdown: Base ${inr(calc.base)} + NOP ${inr(calc.nopB)} + 
Activation ${inr(calc.act)} + SMP ${inr(calc.smp)}${
  calc.leakDock > 0 ? ` - Docker ${inr(calc.leakDock)}` : ""
}

${calc.totalLoss > 0 ? 
  `💡 You can recover **${inr(calc.totalLoss)}/month** by fixing gaps.` : 
  "✅ Fully optimized!"
}`,
        `Aapka April 2026 payout **${inr(calc.final)}/month** hai.

Breakdown: Base ${inr(calc.base)} + NOP ${inr(calc.nopB)} + 
Activation ${inr(calc.act)} + SMP ${inr(calc.smp)}${
  calc.leakDock > 0 ? ` - Docker ${inr(calc.leakDock)}` : ""
}

${calc.totalLoss > 0 ? 
  `💡 **${inr(calc.totalLoss)}/month** recover ho sakta hai.` : 
  "✅ Fully optimized!"
}`
      );
    }
  },
  
  who_am_i: {
    keywords: ['who', 'kaun', 'am i', 'hoon main', 'my name', 'mera naam'],
    triggers: (q) => {
      return q.match(/\b(who|kaun)\s+(am i|hu main|hoon main)\b/) || 
             q === 'who am i' || 
             q === 'kaun hoon main' ||
             q.includes('my name') || 
             q.includes('mera naam');
    },
    handler: (emp, calc, lang) => {
      const isHin = lang === "hinglish";
      const H = (en, hi) => isHin ? hi : en;
      
      return H(
        `You are **${emp.empName}** (${emp.empCode}), working in ${emp.region || "your region"}.

**Your April 2026 Performance:**
• WFYP: ${inr(emp.achieved)} (${pct(calc.achPct)} of target)
• NOP: ${emp.nop} policies
• Vintage: ${calc.vintage}
• Final Payout: **${inr(calc.final)}**`,
        `Aap **${emp.empName}** ho (${emp.empCode}), ${emp.region || "apne region"} mein kaam karte ho.

**April 2026 Performance:**
• WFYP: ${inr(emp.achieved)} (${pct(calc.achPct)} target ka)
• NOP: ${emp.nop} policies
• Vintage: ${calc.vintage}
• Final Payout: **${inr(calc.final)}**`
      );
    }
  },
  
  // ───────────────────────────────────────────────────────────
  // HYPOTHETICAL SCENARIO INTENTS
  // ───────────────────────────────────────────────────────────
  
  what_if_percentage: {
    keywords: ['what if', 'agar', 'if i', 'reach', 'achieve', 'wfyp'],
    triggers: (q) => {
      return (q.includes('what if') || q.includes('agar') || q.includes('if i')) &&
             percentValue && 
             (q.includes('reach') || q.includes('achieve') || q.includes('hit') || 
              q.includes('wfyp') || q.includes('target'));
    },
    handler: (targetPct, emp, calc, lang) => {
      // Calculate hypothetical scenario
      const hypotheticalAch = (targetPct / 100) * emp.tgt;
      const hypotheticalSlab = slabRate(targetPct, calc.vintage);
      const hypotheticalBase = Math.round(hypotheticalAch * (hypotheticalSlab / 100) * calc.pm);
      const hypotheticalGross = hypotheticalBase + calc.nopB + calc.act + calc.smp;
      const hypotheticalCapped = Math.min(hypotheticalGross, 200000);
      const hypotheticalFinal = hypotheticalCapped - Math.round(hypotheticalCapped * calc.dkRate);
      
      const gain = hypotheticalFinal - calc.final;
      const wfypGap = Math.max(0, hypotheticalAch - emp.achieved);
      const estPols = calc.avgPrem > 0 ? Math.ceil(wfypGap / calc.avgPrem) : "?";
      
      const isHin = lang === "hinglish";
      const H = (en, hi) => isHin ? hi : en;
      
      return H(
        `**If ${firstName(emp.empName)} Reaches ${targetPct}% WFYP:**

Current: ${pct(calc.achPct)} (${inr(emp.achieved)})
At ${targetPct}%: ${inr(hypotheticalAch)} WFYP
Gap: ${inr(wfypGap)} = ~${estPols} policies at avg ${inr(calc.avgPrem)}

**Payout Breakdown:**
• Base: ${inr(hypotheticalBase)} (${hypotheticalSlab}% slab × ${Math.round(calc.pm*100)}% pers)
• Bonuses: ${inr(calc.nopB + calc.act + calc.smp)}
• After docker: **${inr(hypotheticalFinal)}**

**Gain vs current: ${gain >= 0 ? `+${inr(gain)}` : inr(gain)}/month** (${gain >= 0 ? `+${inr(gain*12)}` : inr(gain*12)}/year)`,
        
        `**Agar ${firstName(emp.empName)} ${targetPct}% WFYP Achieve Kare:**

Abhi: ${pct(calc.achPct)} (${inr(emp.achieved)})
${targetPct}% pe: ${inr(hypotheticalAch)} WFYP
Gap: ${inr(wfypGap)} = ~${estPols} policies (avg ${inr(calc.avgPrem)})

**Payout Breakdown:**
• Base: ${inr(hypotheticalBase)} (${hypotheticalSlab}% slab × ${Math.round(calc.pm*100)}% pers)
• Bonuses: ${inr(calc.nopB + calc.act + calc.smp)}
• Docker ke baad: **${inr(hypotheticalFinal)}**

**Current se farak: ${gain >= 0 ? `+${inr(gain)}` : inr(gain)}/month** (${gain >= 0 ? `+${inr(gain*12)}` : inr(gain*12)}/year)`
      );
    }
  },
  
  what_if_policies: {
    keywords: ['what if', 'agar', 'if i', 'close', 'sell', 'policies', 'nop'],
    triggers: (q) => {
      return (q.includes('what if') || q.includes('agar') || q.includes('if i')) &&
             numbers.length > 0 &&
             (q.includes('close') || q.includes('sell') || q.includes('policies') || 
              q.includes('policy') || q.includes('nop') || q.includes('bech'));
    },
    handler: (morePolicies, emp, calc, lang) => {
      // Calculate new state with more policies
      const newNop = emp.nop + morePolicies;
      const newNopBonus = nopBonus(newNop, calc.vintage);
      const newWfyp = emp.achieved + (morePolicies * calc.avgPrem);
      const newAchPct = (newWfyp / emp.tgt) * 100;
      const newSlab = slabRate(newAchPct, calc.vintage);
      const newBase = Math.round(newWfyp * (newSlab / 100) * calc.pm);
      
      // Check SMP unlock
      const newSmpNop = newNop >= 4;
      const newSmp = (calc.smpD.lcr && newSmpNop && calc.smpD.trad) ? 1500 : calc.smp;
      
      const newGross = newBase + newNopBonus + calc.act + newSmp;
      const newCapped = Math.min(newGross, 200000);
      const newFinal = newCapped - Math.round(newCapped * calc.dkRate);
      const totalGain = newFinal - calc.final;
      
      const isHin = lang === "hinglish";
      const H = (en, hi) => isHin ? hi : en;
      
      return H(
        `**If ${firstName(emp.empName)} Closes ${morePolicies} More Polic${morePolicies === 1 ? 'y' : 'ies'}:**

**Changes:**
• NOP: ${emp.nop} → ${newNop} policies = ${inr(calc.nopB)} → ${inr(newNopBonus)}
• WFYP: ${inr(emp.achieved)} → ${inr(newWfyp)} (${pct(calc.achPct)} → ${pct(newAchPct)})
• Slab Rate: ${calc.slab}% → ${newSlab}%
• Base: ${inr(calc.base)} → ${inr(newBase)}
${newSmp > calc.smp ? `• SMP: ${inr(calc.smp)} → ${inr(newSmp)} ✅ (NOP 4 unlocked!)\n` : ''}
**New Payout: ${inr(newFinal)}**
**Total Gain: +${inr(totalGain)}/month** (+${inr(totalGain*12)}/year)`,
        
        `**Agar ${firstName(emp.empName)} ${morePolicies} Aur Polic${morePolicies === 1 ? 'y' : 'ies'} Close Kare:**

**Changes:**
• NOP: ${emp.nop} → ${newNop} policies = ${inr(calc.nopB)} → ${inr(newNopBonus)}
• WFYP: ${inr(emp.achieved)} → ${inr(newWfyp)} (${pct(calc.achPct)} → ${pct(newAchPct)})
• Slab Rate: ${calc.slab}% → ${newSlab}%
• Base: ${inr(calc.base)} → ${inr(newBase)}
${newSmp > calc.smp ? `• SMP: ${inr(calc.smp)} → ${inr(newSmp)} ✅ (NOP 4 unlock!)\n` : ''}
**Naya Payout: ${inr(newFinal)}**
**Total Gain: +${inr(totalGain)}/month** (+${inr(totalGain*12)}/year)`
      );
    }
  },
  
  // ───────────────────────────────────────────────────────────
  // COMPONENT EXPLANATION INTENTS
  // ───────────────────────────────────────────────────────────
  
  why_amount: {
    keywords: ['why', 'reason', 'explain', 'breakdown', 'kyun', 'kyon'],
    triggers: (q) => {
      return q.includes('why') && 
             (q.includes('amount') || q.includes('payout') || 
              q.includes('incentive') || q.includes('itna'));
    },
    handler: (emp, calc, lang) => {
      // Generate detailed breakdown
      // (See full implementation in previous section)
    }
  },
  
  fix_priority: {
    keywords: ['fix', 'priority', 'action', 'focus', 'pehle', 'kya karna'],
    triggers: (q) => {
      return q.includes('fix') || q.includes('priority') || 
             q.includes('what should') || q.includes('action') ||
             q.includes('focus') || q.includes('pehle') ||
             (q.includes('kya') && q.includes('karna'));
    },
    handler: (emp, calc, lang) => {
      // Generate priority action plan
      // (See full implementation in previous section)
    }
  },
  
  smp: {
    keywords: ['smp', 'smart monthly premium', 'teeno criteria'],
    triggers: (q) => {
      return q.includes('smp') || 
             (q.includes('smart') && q.includes('monthly')) ||
             (q.includes('bonus') && q.includes('1500'));
    },
    handler: (emp, calc, lang) => {
      // Explain SMP criteria
      // (See full implementation in previous section)
    }
  },
  
  persistency: {
    keywords: ['persistency', 'retention', 'lapse', 'multiplier'],
    triggers: (q) => {
      return q.includes('persist') || q.includes('retention') || 
             q.includes('lapse') || q.includes('renewal');
    },
    handler: (emp, calc, lang) => {
      // Explain persistency impact
      // (See full implementation in previous section)
    }
  },
  
  leakage: {
    keywords: ['leakage', 'leak', 'docker', 'deduction', 'penalty'],
    triggers: (q) => {
      return q.includes('leak') || q.includes('docker') ||
             (q.includes('deduction') && !q.includes('tax'));
    },
    handler: (emp, calc, lang) => {
      // Explain leakage docker
      // (See full implementation in previous section)
    }
  },
  
  // ... 10+ more intents for nop, activation, slab, annual, etc.
};
```

### Intent Matching Algorithm

```javascript
function answerQuestion(question, emp, calc, language = "english") {
  const q = question.toLowerCase().trim();
  
  // ──────────────────────────────────────────────────────────
  // STEP 1: Auto-detect language
  // ──────────────────────────────────────────────────────────
  const hinglishMarkers = [
    'kya', 'hai', 'kaise', 'kyun', 'kyon', 'mera', 'meri', 
    'ka', 'ki', 'ko', 'se', 'me', 'pe', 'aur', 'kitna', 
    'kitni', 'chahiye', 'milega', 'hoga', 'badhao', 'badha', 
    'karo', 'samjhao', 'batao', 'dikhao'
  ];
  
  const hinglishScore = hinglishMarkers.filter(m => q.includes(m)).length;
  const detectedLang = hinglishScore >= 2 ? "hinglish" : "english";
  
  // ──────────────────────────────────────────────────────────
  // STEP 2: Extract entities
  // ──────────────────────────────────────────────────────────
  const numberMatch = q.match(/(\d+[,\d]*)/g);
  const numbers = numberMatch ? 
                  numberMatch.map(n => parseInt(n.replace(/,/g, ''))) : 
                  [];
  
  const percentMatch = q.match(/(\d+)%/);
  const percentValue = percentMatch ? parseInt(percentMatch[1]) : null;
  
  // ──────────────────────────────────────────────────────────
  // STEP 3: Check boost intent first (special handling)
  // ──────────────────────────────────────────────────────────
  const boostAmount = intents.boost.triggers(q);
  if (boostAmount) {
    return intents.boost.handler(boostAmount, emp, calc, detectedLang);
  }
  
  // ──────────────────────────────────────────────────────────
  // STEP 4: Score all other intents
  // ──────────────────────────────────────────────────────────
  let matchedIntent = null;
  let maxScore = 0;
  
  for (const [intentName, intentData] of Object.entries(intents)) {
    if (intentName === 'boost') continue; // Already checked
    
    let score = 0;
    
    // Check trigger function (higher weight)
    if (intentData.triggers && intentData.triggers(q)) {
      score += 10;
    }
    
    // Count keyword matches
    const keywordMatches = intentData.keywords.filter(kw => q.includes(kw)).length;
    score += keywordMatches;
    
    // Update best match
    if (score > maxScore) {
      maxScore = score;
      matchedIntent = intentName;
    }
  }
  
  // ──────────────────────────────────────────────────────────
  // STEP 5: Execute matched intent handler
  // ──────────────────────────────────────────────────────────
  if (matchedIntent && maxScore >= 1) { // Threshold: at least 1 match
    const intent = intents[matchedIntent];
    return intent.handler(emp, calc, detectedLang);
  }
  
  // ──────────────────────────────────────────────────────────
  // STEP 6: Default fallback with contextual suggestions
  // ──────────────────────────────────────────────────────────
  return generateFallbackResponse(emp, calc, detectedLang);
}
```

### Fallback Response Generator

```javascript
function generateFallbackResponse(emp, calc, language) {
  const contextualSuggestions = [];
  const isHin = language === "hinglish";
  const H = (en, hi) => isHin ? hi : en;
  
  // Add suggestions based on current state
  if (calc.totalLoss > 0) {
    contextualSuggestions.push(
      H("*What should I fix first?*", "*Pehle kya fix karoon?*"),
      H(`*How can I increase by ₹${Math.min(calc.totalLoss, 3000)}?*`, 
        `*₹${Math.min(calc.totalLoss, 3000)} kaise badhayein?*`)
    );
  }
  
  if (calc.smp === 0) {
    contextualSuggestions.push(
      H("*SMP bonus details*", "*SMP bonus kya hai?*")
    );
  }
  
  if (calc.leakDock > 0) {
    contextualSuggestions.push(
      H("*Leakage docker details*", "*Leakage docker kya hai?*")
    );
  }
  
  if (!calc.actQual) {
    contextualSuggestions.push(
      H("*Activation bonus details*", "*Activation bonus kya hai?*")
    );
  }
  
  // Add general suggestions
  contextualSuggestions.push(
    H("*What if I reach 150% WFYP?*", "*Agar 150% WFYP ho jaaye?*"),
    H("*What if I close 3 more policies?*", "*Agar 3 aur policies close karoon?*"),
    H("*Annual impact*", "*Saal mein kitna?*")
  );
  
  return H(
    `I can help you with detailed questions about ${firstName(emp.empName)}'s incentive. Try asking:

${contextualSuggestions.slice(0, 6).join("\n")}

Or ask me anything about your performance, bonuses, targets, or hypothetical scenarios!`,
    
    `${firstName(emp.empName)} ke incentive ke baare mein kuch bhi poocho:

${contextualSuggestions.slice(0, 6).join("\n")}

Ya apne performance, bonuses, targets ke baare mein — ya koi bhi 'what if' scenario!`
  );
}
```

### Boost Plan Generator

```javascript
function buildBoostPlan(targetIncrease, emp, calc, language = "english") {
  const options = [];
  const isHin = language === "hinglish";
  const H = (en, hi) => isHin ? hi : en;
  
  // ──────────────────────────────────────────────────────────
  // Option 1: SMP (if 2/3 met)
  // ──────────────────────────────────────────────────────────
  if (calc.smp === 0) {
    const smpMet = [calc.smpD.lcr, calc.smpD.nop, calc.smpD.trad]
                   .filter(Boolean).length;
    
    if (smpMet >= 2) {
      const steps = [];
      
      if (!calc.smpD.lcr) {
        const lcrGap = Math.max(1, Math.ceil(emp.lcrLead * 0.75) - emp.lcrClosure);
        steps.push(H(
          `LCR: ${emp.lcrClosure}/${emp.lcrLead} leads converted (${pct(emp.lcr)}). Need ${lcrGap} more to cross 75%.`,
          `LCR: ${emp.lcrClosure}/${emp.lcrLead} leads convert hue (${pct(emp.lcr)}). ${lcrGap} aur convert karo — 75% ho jaega.`
        ));
        steps.push(H(
          `Call unconverted leads: "Your policy file is ready — when can I collect the documents?"`,
          `Remaining leads ko call karo: "Policy file ready hai — documents kab de sakte ho?"`
        ));
      }
      
      if (!calc.smpD.nop) {
        steps.push(H(
          `NOP: Close ${4 - emp.nop} more ${4 - emp.nop === 1 ? "policy" : "policies"} to reach NOP 4 (now at ${emp.nop}).`,
          `NOP: ${4 - emp.nop} aur polic${4-emp.nop===1?"y":"ies"} chahiye NOP 4 ke liye (abhi ${emp.nop} hai).`
        ));
      }
      
      if (!calc.smpD.trad) {
        steps.push(H(
          `Traditional: Pitch ABSLI Assured Savings Plan at next 2-3 meetings. Script: "Guaranteed returns + life cover + tax savings — want to see numbers?"`,
          `Traditional: Agli 2-3 meetings mein ABSLI Assured Savings Plan pitch karo. Bol: "Guaranteed return, life cover, tax bhi bachega — numbers dekhoge?"`
        ));
      }
      
      steps.push(H(
        `Once all 3 met: ₹1,500/month unlocked — ${inr(18000)}/year.`,
        `Teeno ho gaye to: ₹1,500/month pakka — ${inr(18000)}/year.`
      ));
      
      options.push({
        label: H("Unlock SMP Bonus", "SMP Bonus Unlock Karo"),
        gain: 1500,
        steps,
        effort: "low"
      });
    }
  }
  
  // ──────────────────────────────────────────────────────────
  // Option 2: Activation (if 1-2 steps away)
  // ──────────────────────────────────────────────────────────
  if (!calc.actQual) {
    const brGap = 2 - emp.brAct;
    const spGap = 4 - emp.spAct;
    const steps = [];
    
    if (brGap <= spGap && brGap > 0) {
      steps.push(H(
        `Branch: Need ${brGap} more activation. Currently ${emp.brAct}/2.`,
        `Branch: ${brGap} aur activation chahiye. Abhi ${emp.brAct}/2 hai.`
      ));
      steps.push(H(
        `Call inactive branch RM: "I have 2-3 ready customers — can we close together at your branch this week?"`,
        `Inactive branch RM ko call karo: "Mere paas 2-3 ready customers hain — is hafte aapke branch mein close karein?"`
      ));
    } else if (spGap > 0) {
      steps.push(H(
        `SP: Need ${spGap} more active SP. Currently ${emp.spAct}/4.`,
        `SP: ${spGap} aur SP active chahiye. Abhi ${emp.spAct}/4 hai.`
      ));
      steps.push(H(
        `WhatsApp dormant SPs: "I have 3 warm leads for you — let's close together this week."`,
        `Dormant SPs ko WhatsApp karo: "Mere paas 3 warm leads hain — is hafte saath close karein?"`
      ));
    }
    
    steps.push(H(
      `Result: ₹2,000/month = ₹24,000/year.`,
      `₹2,000/month = ₹24,000/year pakka.`
    ));
    
    options.push({
      label: H("Earn Activation Bonus", "Activation Bonus Kamao"),
      gain: 2000,
      steps,
      effort: (emp.brAct === 1 || emp.spAct >= 3) ? "low" : "medium"
    });
  }
  
  // ──────────────────────────────────────────────────────────
  // Option 3: Leakage reduction
  // ──────────────────────────────────────────────────────────
  if (calc.leakDock > 0) {
    const leakLoss = calc.losses.find(x => x.id === "leakage");
    if (leakLoss?.meta?.leakSaving > 0) {
      const steps = [
        H(`Pull all pending proposals. Call each: "Your policy is almost done — what's the last step needed?"`,
          `Saare pending proposals pull karo. Har customer ko call: "Policy almost ready hai — ek step baaki hai, kya issue hai?"`),
        H(`Medical cases: book the appointment proactively — don't wait for customer.`,
          `Medical cases: khud appointment book karo — customer ka wait mat karo.`),
        H(`Files stuck >7 days with underwriting: escalate with a specific ask — "What exactly is missing? I'll get it today."`,
          `7 din se zyada stuck files: underwriting ko directly poocho — "Kya missing hai? Main aaj le aata hoon."`),
        H(`Goal: get below ${leakLoss.meta.nextLeakBand}% → save ${inr(leakLoss.meta.leakSaving)}/month.`,
          `Goal: ${leakLoss.meta.nextLeakBand}% se neeche aao → ${inr(leakLoss.meta.leakSaving)}/month bachega.`),
      ];
      
      options.push({
        label: H(`Cut Leakage Below ${leakLoss.meta.nextLeakBand}%`, 
                 `Leakage ${leakLoss.meta.nextLeakBand}% Se Neeche Laao`),
        gain: leakLoss.meta.leakSaving,
        steps,
        effort: "medium"
      });
    }
  }
  
  // ──────────────────────────────────────────────────────────
  // Option 4: NOP tier jump
  // ──────────────────────────────────────────────────────────
  const nopLoss = calc.losses.find(x => x.id === "nop");
  if (nopLoss && nopLoss.amount > 0) {
    const gap = nopLoss.meta.nopGap;
    const nextTier = nopLoss.meta.nextTier;
    
    const steps = emp.nop === 7 ? [
      H(`7 policies — 1 more triggers retroactive upgrade: ₹3,500 → ₹4,800. Highest ROI move right now.`,
        `7 policies hain — 1 aur: rate ₹500→₹600 retroactive ho jaata hai. ₹3,500→₹4,800. Sabse bada ROI move abhi.`),
      H(`Pull top warm lead and call: "Your policy is ready — 15 minutes to complete paperwork."`,
        `Top warm lead ko call karo: "Policy ready hai — 15 minute mein documents complete kar lete hain."`),
    ] : [
      H(`Need ${gap} more ${gap===1?"policy":"policies"} to reach NOP ${nextTier.nop} (currently at ${emp.nop}).`,
        `${gap} aur polic${gap===1?"y":"ies"} chahiye NOP ${nextTier.nop} ke liye (abhi ${emp.nop} hai).`),
      H(`Focus on existing customers for top-ups — fastest path to NOP count.`,
        `Existing customers se top-ups lo — sabse jaldi NOP badhega.`),
    ];
    
    if (!calc.smpD.nop && nextTier.nop >= 4) {
      steps.push(H(
        `NOP 4 also clears SMP condition — one closure, two bonuses.`,
        `NOP 4 se SMP bhi clear ho jaega — ek policy, do bonuses!`
      ));
    }
    
    options.push({
      label: H(`NOP ${emp.nop} → ${nextTier.nop}`, `NOP ${emp.nop} → ${nextTier.nop}`),
      gain: nopLoss.amount,
      steps,
      effort: gap === 1 ? "low" : "medium"
    });
  }
  
  // ──────────────────────────────────────────────────────────
  // Sort by effort (low first), then gain
  // ──────────────────────────────────────────────────────────
  const effortOrder = { low: 0, medium: 1, high: 2 };
  options.sort((a, b) => 
    effortOrder[a.effort] - effortOrder[b.effort] || 
    b.gain - a.gain
  );
  
  // ──────────────────────────────────────────────────────────
  // Select options until target is met
  // ──────────────────────────────────────────────────────────
  let accumulated = 0;
  const selected = [];
  
  for (const opt of options) {
    if (accumulated >= targetIncrease) break;
    selected.push(opt);
    accumulated += opt.gain;
  }
  
  const achievable = accumulated >= targetIncrease;
  const actualGain = Math.min(accumulated, targetIncrease);
  
  // ──────────────────────────────────────────────────────────
  // Format response
  // ──────────────────────────────────────────────────────────
  const fn = firstName(emp.empName);
  const title = H(
    `**${fn}'s Plan: +${inr(targetIncrease)}/month**`,
    `**${fn} ka Plan: +${inr(targetIncrease)}/month**`
  );
  
  let ans = `${title}\nCurrent: ${inr(calc.final)} → Target: ${inr(calc.final + targetIncrease)}\n`;
  
  ans += achievable ?
    H(`✅ Achievable this month:\n\n`, `✅ Is month ho sakta hai:\n\n`) :
    H(`⚠️ Max from bonuses: ~${inr(accumulated)} — balance needs more WFYP sales.\n\n`,
      `⚠️ Bonuses se max: ~${inr(accumulated)} — baaki ke liye WFYP sales chahiye.\n\n`);
  
  selected.forEach((opt, i) => {
    ans += `**Step ${i + 1}: ${opt.label} → +${inr(opt.gain)}/month**\n`;
    opt.steps.forEach(s => { ans += `• ${s}\n`; });
    ans += "\n";
  });
  
  ans += H(
    `**Result:** Complete all steps → +${inr(actualGain)}/month | New payout: ${inr(calc.final + actualGain)} | Annual: +${inr(actualGain * 12)}`,
    `**Result:** Sab karo → +${inr(actualGain)}/month | Naya payout: ${inr(calc.final + actualGain)} | Saal mein: +${inr(actualGain * 12)}`
  );
  
  return ans;
}
```

---

*This documentation continues in the next file with UI Components, State Management, and API Integration sections...*
