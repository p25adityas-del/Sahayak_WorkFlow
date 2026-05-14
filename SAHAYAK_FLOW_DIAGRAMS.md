# Sahayak System Flow Diagrams
## Visual Architecture & Process Flows

---

## 1. High-Level System Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        A[Chat Interface] --> B[ResultCard Dashboard]
        A --> C[Quick Reply Buttons]
        A --> D[Input Area]
    end
    
    subgraph "Application Logic Layer"
        B --> E[Calculation Engine]
        A --> F[Loss Analysis Engine]
        A --> G[Conversational AI Engine]
        A --> H[Priority Action Generator]
    end
    
    subgraph "Data Layer"
        E --> I[State Management]
        F --> I
        G --> I
        I --> J[API Client]
    end
    
    subgraph "Backend"
        J -->|HTTP| K[FastAPI Server]
        K --> L[Employee Database]
    end
    
    style A fill:#FFE6E6
    style B fill:#FFE6E6
    style E fill:#E6F3FF
    style F fill:#E6F3FF
    style G fill:#E6F3FF
    style K fill:#E6FFE6
```

---

## 2. Complete Application State Flow

```mermaid
stateDiagram-v2
    [*] --> Connecting: App Starts
    
    Connecting --> AskCode: API Healthy
    Connecting --> Error: API Failed
    
    AskCode --> Fetching: User Enters Code
    
    Fetching --> Calculating: Employee Found
    Fetching --> AskCode: Not Found (404)
    
    Calculating --> Chat: Calculation Complete
    
    Chat --> Chat: User Asks Question
    Chat --> Connecting: Reset Button
    
    Error --> Connecting: Retry/Refresh
    
    note right of Connecting
        Phase: "connecting"
        Shows: "Connecting..."
        Actions: Ping /api/status
    end note
    
    note right of AskCode
        Phase: "ask_code"
        Shows: Input prompt
        Actions: Wait for employee code
    end note
    
    note right of Chat
        Phase: "chat"
        Shows: Full dashboard + chat
        Actions: Answer questions,
                 Run scenarios
    end note
    
    note right of Error
        Phase: "error"
        Shows: Error message
        Actions: Display instructions
    end note
```

---

## 3. Employee Data Flow & Transformation

```mermaid
graph LR
    A[User Enters: 424908] --> B[API Request]
    B --> C[Backend Response]
    
    C --> D{Status?}
    D -->|200 OK| E[Raw API Data]
    D -->|404| F[Employee Not Found]
    D -->|500| G[Server Error]
    
    E --> H[apiToEmp Transform]
    
    subgraph "Transformation"
        H --> I[Normalize Fields]
        I --> J[Convert Percentages]
        J --> K[Clean Data Types]
    end
    
    K --> L[Employee Object]
    L --> M[runCalc Function]
    M --> N[Calculation Result]
    N --> O[Display ResultCard]
    
    style E fill:#E6FFE6
    style L fill:#FFE6E6
    style N fill:#E6F3FF
```

### Data Transformation Details

```mermaid
graph TD
    subgraph "API Response"
        A1[emp_code: '424908']
        A2[emp_name: 'Rahul Sharma']
        A3[vintage_months: 18]
        A4[persistency_pct: 0.82]
        A5[wfyp_achieved: 4200000]
    end
    
    subgraph "apiToEmp Transformation"
        B1[empCode: '424908']
        B2[empName: 'Rahul Sharma']
        B3[vintageMo: 18]
        B4[persPct: 82 ×100]
        B5[achieved: 4200000]
    end
    
    A1 --> B1
    A2 --> B2
    A3 --> B3
    A4 -->|×100| B4
    A5 --> B5
    
    style A1 fill:#FFE6E6
    style A4 fill:#FFE6E6
    style B4 fill:#E6FFE6
```

---

## 4. Calculation Engine Flow (Complete)

```mermaid
graph TB
    START[runCalc employee] --> V[Determine Vintage]
    V --> AP[Calculate Achievement %]
    
    AP --> SR[Get Slab Rate]
    SR --> PM[Calculate Persistency Mult]
    
    PM --> BASE[Calculate Base Incentive]
    BASE --> NOP[Calculate NOP Bonus]
    NOP --> ACT[Calculate Activation]
    ACT --> SMP[Calculate SMP Bonus]
    
    SMP --> GROSS[Sum = Gross]
    GROSS --> CAP[Apply ₹2L Cap]
    CAP --> LEAK[Calculate Leakage Docker]
    LEAK --> FINAL[Final Payout]
    
    FINAL --> LOSS[Loss Analysis]
    
    subgraph "Loss Detection"
        LOSS --> L1[Scan WFYP Slabs]
        LOSS --> L2[Check Persistency]
        LOSS --> L3[Check NOP Tiers]
        LOSS --> L4[Check SMP Criteria]
        LOSS --> L5[Check Activation]
        LOSS --> L6[Check Leakage]
    end
    
    L1 --> COMPILE[Compile Losses]
    L2 --> COMPILE
    L3 --> COMPILE
    L4 --> COMPILE
    L5 --> COMPILE
    L6 --> COMPILE
    
    COMPILE --> SORT[Sort by Priority]
    SORT --> RESULT[Return calc Object]
    
    style BASE fill:#FFE6E6
    style FINAL fill:#E6FFE6
    style LOSS fill:#E6F3FF
```

### Detailed Component Calculations

```mermaid
graph LR
    subgraph "Base Calculation"
        A[WFYP: ₹42L] --> B[Slab: 0.40%]
        A --> C[Persistency: 0.85×]
        B --> D[42L × 0.004]
        C --> D
        D --> E[Base: ₹14,280]
    end
    
    subgraph "NOP Calculation"
        F[Policies: 6] --> G{Vintage?}
        G -->|M13+| H[6 × ₹500]
        G -->|M4-M12| H
        G -->|M0-M3| H
        H --> I[NOP: ₹3,000]
    end
    
    subgraph "Activation Check"
        J[Branch: 1/2] --> K{Qualified?}
        L[SP: 5/4] --> K
        K -->|YES| M[Act: ₹2,000]
        K -->|NO| N[Act: ₹0]
    end
    
    subgraph "SMP Check"
        O[LCR: 68% ❌] --> P{All 3?}
        Q[NOP: 6 ✅] --> P
        R[Trad: 0 ❌] --> P
        P -->|YES| S[SMP: ₹1,500]
        P -->|NO| T[SMP: ₹0]
    end
    
    style E fill:#FFE6E6
    style I fill:#FFE6E6
    style M fill:#FFE6E6
    style T fill:#FFE6E6
```

---

## 5. Loss Analysis Decision Tree

```mermaid
graph TD
    START[Start Loss Analysis] --> CHECK1{Slab Gap?}
    
    CHECK1 -->|Yes| CRITICAL1{M13+ <70%?}
    CRITICAL1 -->|Yes| CRIT1[Priority: CRITICAL<br/>Base = ₹0]
    CRITICAL1 -->|No| MED1[Priority: MEDIUM<br/>Calculate lift]
    
    CHECK1 -->|No| CHECK2{Persistency <1.0?}
    
    CHECK2 -->|Yes| M0M3{M0-M3?}
    M0M3 -->|Yes| CHECK3
    M0M3 -->|No| MED2[Priority: MEDIUM<br/>Calculate penalty]
    
    CHECK2 -->|No| CHECK3{NOP Gap?}
    
    CHECK3 -->|Yes| NOP78{NOP = 7?}
    NOP78 -->|Yes| HIGH1[Priority: HIGH<br/>₹1,300 jump]
    NOP78 -->|No| GAP1{Gap = 1?}
    GAP1 -->|Yes| HIGH2[Priority: HIGH<br/>Close to tier]
    GAP1 -->|No| MED3[Priority: MEDIUM]
    
    CHECK3 -->|No| CHECK4{SMP = 0?}
    
    CHECK4 -->|Yes| SMPMET{Criteria met?}
    SMPMET -->|2/3| HIGH3[Priority: HIGH<br/>1 item away]
    SMPMET -->|1/3| MED4[Priority: MEDIUM]
    SMPMET -->|0/3| MED5[Priority: MEDIUM]
    
    CHECK4 -->|No| CHECK5{Activation?}
    
    CHECK5 -->|Not Qualified| ACTSTEP{Steps away?}
    ACTSTEP -->|1 step| HIGH4[Priority: HIGH]
    ACTSTEP -->|2+ steps| MED6[Priority: MEDIUM]
    
    CHECK5 -->|Qualified| CHECK6{Leakage?}
    
    CHECK6 -->|>0| LEAKAGE{Leak ≥20%?}
    LEAKAGE -->|Yes| CRIT2[Priority: CRITICAL]
    LEAKAGE -->|No| HIGH5[Priority: HIGH]
    
    CHECK6 -->|0| DONE[Analysis Complete]
    
    CRIT1 --> COMPILE[Compile All Losses]
    CRIT2 --> COMPILE
    HIGH1 --> COMPILE
    HIGH2 --> COMPILE
    HIGH3 --> COMPILE
    HIGH4 --> COMPILE
    HIGH5 --> COMPILE
    MED1 --> COMPILE
    MED2 --> COMPILE
    MED3 --> COMPILE
    MED4 --> COMPILE
    MED5 --> COMPILE
    MED6 --> COMPILE
    
    COMPILE --> SORT[Sort: Priority → Amount]
    SORT --> RESULT[losses Array]
    
    style CRIT1 fill:#FFE6E6
    style CRIT2 fill:#FFE6E6
    style HIGH1 fill:#FFE6CC
    style HIGH2 fill:#FFE6CC
    style HIGH3 fill:#FFE6CC
    style RESULT fill:#E6FFE6
```

---

## 6. Priority Action Generation Flow

```mermaid
graph TB
    START[Generate Priority Actions] --> SCAN[Scan Employee State]
    
    SCAN --> R1{M13+ <70%?}
    R1 -->|Yes| A1[🔴 CRITICAL<br/>Base = ZERO<br/>pri: 1]
    R1 -->|No| R2
    
    R2{M13+ 70-85%?} -->|Yes| A2[🔴 Slab Upgrade<br/>pri: 2]
    R2 -->|No| R3
    
    R3{Leak ≥20%?} -->|Yes| A3[🔴 High Leakage<br/>pri: 3]
    R3 -->|No| R4
    
    R4{SMP 2/3?} -->|Yes| A4[🟠 SMP Close<br/>pri: 4]
    R4 -->|No| R5
    
    R5{Act 1 away?} -->|Yes| A5[🟠 Activation<br/>pri: 5]
    R5 -->|No| R6
    
    R6{NOP gap=1?} -->|Yes| A6[🟠 NOP Tier<br/>pri: 6]
    R6 -->|No| R7
    
    R7{Pers <0.85?} -->|Yes| A7[🟡 Persistency<br/>pri: 7]
    R7 -->|No| R8
    
    R8{More rules...} --> A8[🟡 Other<br/>pri: 8-11]
    
    A1 --> COLLECT[Collect All Actions]
    A2 --> COLLECT
    A3 --> COLLECT
    A4 --> COLLECT
    A5 --> COLLECT
    A6 --> COLLECT
    A7 --> COLLECT
    A8 --> COLLECT
    
    COLLECT --> SORT[Sort by Priority #]
    SORT --> TOP5[Take Top 5]
    TOP5 --> DISPLAY[Display in ResultCard]
    
    style A1 fill:#FFE6E6
    style A2 fill:#FFE6E6
    style A3 fill:#FFE6E6
    style A4 fill:#FFE6CC
    style DISPLAY fill:#E6FFE6
```

---

## 7. Conversational AI Processing Pipeline

```mermaid
graph TB
    START[User Question] --> CLEAN[Normalize & Clean]
    CLEAN --> DETECT[Language Detection]
    
    DETECT --> COUNT[Count Hinglish Markers]
    COUNT --> LANG{Score ≥2?}
    LANG -->|Yes| HIN[Language: hinglish]
    LANG -->|No| ENG[Language: english]
    
    HIN --> EXTRACT
    ENG --> EXTRACT[Extract Entities]
    
    EXTRACT --> NUMBERS[Find Numbers]
    EXTRACT --> PERCENT[Find Percentages]
    EXTRACT --> KEYWORDS[Extract Keywords]
    
    NUMBERS --> INTENT[Intent Classification]
    PERCENT --> INTENT
    KEYWORDS --> INTENT
    
    subgraph "Intent Matching"
        INTENT --> BOOST{Boost Intent?}
        BOOST -->|Yes| H1[buildBoostPlan]
        BOOST -->|No| SCORE[Score All Intents]
        
        SCORE --> TRIG[Check Triggers: +10]
        SCORE --> KEYS[Count Keywords: +1 each]
        
        TRIG --> BEST[Find Best Match]
        KEYS --> BEST
        
        BEST --> MATCH{Score ≥1?}
        MATCH -->|Yes| H2[Route to Handler]
        MATCH -->|No| FALLBACK[Generate Fallback]
    end
    
    H1 --> FORMAT[Format Response]
    H2 --> FORMAT
    FALLBACK --> FORMAT
    
    FORMAT --> MARKDOWN[Parse Markdown]
    MARKDOWN --> RENDER[Render in Chat]
    
    style START fill:#E6F3FF
    style INTENT fill:#FFE6CC
    style FORMAT fill:#E6FFE6
```

### Intent Classification Details

```mermaid
graph LR
    subgraph "Intent: boost"
        A1[Keywords: increase, boost, badhao] --> A2[Trigger: has 'kaise' + number]
        A2 --> A3[Extract: 3000]
        A3 --> A4[Call: buildBoostPlan 3000]
    end
    
    subgraph "Intent: why_amount"
        B1[Keywords: why, reason, kyun] --> B2[Trigger: 'why' + 'payout']
        B2 --> B3[Score: 10 + 2 = 12]
        B3 --> B4[Call: explainPayout]
    end
    
    subgraph "Intent: what_if"
        C1[Keywords: what if, agar] --> C2[Trigger: has percentage]
        C2 --> C3[Extract: 150%]
        C3 --> C4[Call: hypotheticalScenario]
    end
    
    subgraph "Intent: fix_priority"
        D1[Keywords: fix, priority, pehle] --> D2[Trigger: 'what should']
        D2 --> D3[Score: 10 + 3 = 13]
        D3 --> D4[Call: generatePriorityPlan]
    end
    
    style A4 fill:#E6FFE6
    style B4 fill:#E6FFE6
    style C4 fill:#E6FFE6
    style D4 fill:#E6FFE6
```

---

## 8. Boost Plan Generation Algorithm

```mermaid
graph TB
    START[buildBoostPlan targetIncrease] --> OPTS[options = []]
    
    OPTS --> O1{SMP = 0?}
    O1 -->|Yes| CHECK1{2/3 met?}
    CHECK1 -->|Yes| ADD1[Add: SMP Unlock<br/>gain: 1500<br/>effort: low]
    CHECK1 -->|No| O2
    O1 -->|No| O2
    
    O2{Act not qual?} -->|Yes| CHECK2{1 step?}
    CHECK2 -->|Yes| ADD2[Add: Activation<br/>gain: 2000<br/>effort: low]
    CHECK2 -->|No| ADD3[Add: Activation<br/>gain: 2000<br/>effort: medium]
    O2 -->|No| O3
    
    O3{Leak > 0?} -->|Yes| ADD4[Add: Cut Leakage<br/>gain: saving<br/>effort: medium]
    O3 -->|No| O4
    
    O4{NOP gap?} -->|Yes| CHECK3{Gap = 1?}
    CHECK3 -->|Yes| ADD5[Add: NOP Tier<br/>gain: amount<br/>effort: low]
    CHECK3 -->|No| ADD6[Add: NOP Tier<br/>gain: amount<br/>effort: medium]
    O4 -->|No| COLLECTED
    
    ADD1 --> COLLECTED[All Options Collected]
    ADD2 --> COLLECTED
    ADD3 --> COLLECTED
    ADD4 --> COLLECTED
    ADD5 --> COLLECTED
    ADD6 --> COLLECTED
    
    COLLECTED --> SORT[Sort: effort ASC,<br/>then gain DESC]
    
    SORT --> SELECT[accumulated = 0<br/>selected = []]
    
    SELECT --> LOOP{accumulated<br/>< target?}
    LOOP -->|Yes| NEXT[Add next option]
    NEXT --> ACC[accumulated += gain]
    ACC --> LOOP
    
    LOOP -->|No| CHECK4{accumulated<br/>≥ target?}
    CHECK4 -->|Yes| ACH[achievable = true]
    CHECK4 -->|No| PARTIAL[achievable = false]
    
    ACH --> FORMAT[Format Steps]
    PARTIAL --> FORMAT
    
    FORMAT --> RESP[Generate Response]
    RESP --> RETURN[Return Plan Text]
    
    style ADD1 fill:#E6FFE6
    style ADD2 fill:#E6FFE6
    style SORT fill:#FFE6CC
    style RETURN fill:#E6F3FF
```

---

## 9. UI Component Hierarchy

```mermaid
graph TB
    APP[App Root Component]
    
    APP --> HEADER[Header]
    APP --> CHAT[Chat Container]
    APP --> QR[Quick Reply Bar]
    APP --> INPUT[Input Area]
    
    HEADER --> LOGO[Avatar Sahayak]
    HEADER --> LANG[Language Toggle]
    HEADER --> RESET[Reset Button]
    HEADER --> STATUS[Employee Status]
    
    CHAT --> SCROLL[Scrollable Messages]
    
    SCROLL --> BUBBLE1[Bubble Bot Message]
    SCROLL --> BUBBLE2[Bubble User Message]
    SCROLL --> CARD[ResultCard ⭐]
    SCROLL --> TYPING[Typing Indicator]
    SCROLL --> REF[Bottom Ref]
    
    BUBBLE1 --> FMT1[Fmt Formatter]
    FMT1 --> MD1[Parse **bold**]
    FMT1 --> MD2[Parse *italic*]
    
    CARD --> C1[Employee Header]
    CARD --> C2[KPI Snapshot]
    CARD --> C3[KPI Grid x6]
    CARD --> C4[Payout Display]
    CARD --> C5[Component Breakdown]
    CARD --> C6[Recovery Opportunities]
    CARD --> C7[Priority Actions]
    CARD --> C8[Strengths]
    CARD --> C9[Quick Questions]
    CARD --> C10[Boost Buttons]
    
    C2 --> PROG[Progress Bar]
    C3 --> METRIC1[Persistency Card]
    C3 --> METRIC2[NOP Card]
    C3 --> METRIC3[LCR Card]
    C3 --> METRIC4[Leakage Card]
    C3 --> METRIC5[Branch Act Card]
    C3 --> METRIC6[SP Act Card]
    
    C6 --> LOSS1[Loss Item 1]
    C6 --> LOSS2[Loss Item 2]
    C6 --> LOSSN[Loss Item N]
    
    QR --> BTN1[Quick Button 1]
    QR --> BTN2[Quick Button 2]
    QR --> BTNN[Quick Button N]
    
    INPUT --> TEXTAREA[Auto-expanding Textarea]
    INPUT --> SEND[Send Button]
    
    style APP fill:#E6F3FF
    style CARD fill:#FFE6E6
    style C6 fill:#FFE6CC
```

---

## 10. Message Flow & Auto-scroll Logic

```mermaid
sequenceDiagram
    participant User
    participant Input
    participant State
    participant Handler
    participant Messages
    participant UI
    
    User->>Input: Types "424908"
    Input->>State: setInput("424908")
    User->>Input: Presses Enter
    
    Input->>State: setMessages([..., {role:"user", text:"424908"}])
    Input->>State: setIsTyping(true)
    
    State->>UI: Re-render with user message
    UI->>UI: Auto-scroll to bottom
    
    Input->>Handler: handleCode("424908")
    Handler->>Handler: Fetch API
    Handler->>Handler: Transform data
    Handler->>Handler: runCalc()
    
    Handler->>State: setEmployee(emp)
    Handler->>State: setCalc(calc)
    Handler->>State: addCard(emp, calc)
    Handler->>State: setIsTyping(false)
    
    State->>UI: Re-render with card
    UI->>UI: Wait 200ms
    UI->>UI: Scroll to card top
    
    Handler->>State: addBot("Hook message...")
    State->>UI: Re-render with bot message
    UI->>UI: Auto-scroll to bottom
    
    Note over State,UI: Phase changes to "chat"
    
    User->>Input: Types "What should I fix?"
    Input->>State: setMessages([..., {role:"user", text:"..."}])
    Input->>State: setIsTyping(true)
    
    State->>UI: Show typing indicator
    UI->>UI: Auto-scroll to typing
    
    Input->>Handler: handleChat("What should I fix?")
    Handler->>Handler: answerQuestion()
    Handler->>Handler: Intent: fix_priority
    Handler->>Handler: Generate response
    
    Handler->>State: addBot(response)
    Handler->>State: setIsTyping(false)
    
    State->>UI: Re-render with answer
    UI->>UI: Auto-scroll to bottom
```

---

## 11. State Management Flow

```mermaid
graph TB
    subgraph "React State"
        S1[phase: string]
        S2[messages: Array]
        S3[input: string]
        S4[isTyping: boolean]
        S5[employee: Object]
        S6[calc: Object]
        S7[apiStatus: Object]
        S8[language: string]
    end
    
    subgraph "State Updates"
        U1[setPhase] --> S1
        U2[setMessages] --> S2
        U3[setInput] --> S3
        U4[setIsTyping] --> S4
        U5[setEmployee] --> S5
        U6[setCalc] --> S6
        U7[setApiStatus] --> S7
        U8[setLanguage] --> S8
    end
    
    subgraph "Helper Functions"
        H1[addBot] --> U2
        H2[addCard] --> U2
        H1 --> APPEND[Append bot message]
        H2 --> APPEND2[Append card message]
    end
    
    subgraph "Effects"
        E1[useEffect messages] --> AUTO[Auto-scroll logic]
        E2[useEffect language] --> RECALC[Recalculate if emp exists]
        E3[useEffect mount] --> INIT[initConnect]
    end
    
    S2 -.->|Watch| E1
    S8 -.->|Watch| E2
    
    AUTO --> SCROLL1[Scroll to card top]
    AUTO --> SCROLL2[Scroll to bottom]
    
    style S5 fill:#FFE6E6
    style S6 fill:#E6FFE6
    style AUTO fill:#E6F3FF
```

---

## 12. Error Handling & Edge Cases

```mermaid
graph TB
    START[User Action] --> TRY{Try Operation}
    
    TRY -->|API Call| API[fetch request]
    API --> APIERR{Status?}
    APIERR -->|200| SUCCESS[Parse Response]
    APIERR -->|404| E404[Employee Not Found]
    APIERR -->|500| E500[Server Error]
    APIERR -->|Network| ENET[Network Error]
    
    TRY -->|Calculation| CALC[runCalc]
    CALC --> CALCERR{Valid Data?}
    CALCERR -->|Yes| SUCCESS
    CALCERR -->|No| EDATA[Invalid Data]
    
    TRY -->|User Input| INPUT[Handle Input]
    INPUT --> INPUTERR{Valid?}
    INPUTERR -->|Yes| SUCCESS
    INPUTERR -->|Empty| EEMPTY[Ignore]
    INPUTERR -->|Invalid Chars| EINVAL[Sanitize]
    
    E404 --> MSG1[Show: Code not found]
    E500 --> MSG2[Show: Server error]
    ENET --> MSG3[Show: Connection failed]
    EDATA --> MSG4[Show: Data error]
    EEMPTY --> IGNORE[Do nothing]
    EINVAL --> CLEAN[Clean & retry]
    
    SUCCESS --> NEXT[Continue Flow]
    MSG1 --> RETRY1[Allow retry]
    MSG2 --> RETRY1
    MSG3 --> RETRY1
    MSG4 --> RETRY1
    
    RETRY1 --> START
    IGNORE --> START
    CLEAN --> START
    
    style E404 fill:#FFE6E6
    style E500 fill:#FFE6E6
    style ENET fill:#FFE6E6
    style SUCCESS fill:#E6FFE6
```

---

## 13. Complete User Journey (End-to-End)

```mermaid
journey
    title User Journey: From Launch to Action Plan
    section App Launch
      Open app: 5: User
      See welcome: 5: Bot
      Wait for connection: 3: User
    section Authentication
      Enter employee code: 4: User
      Fetch from API: 3: System
      Show employee found: 5: Bot
    section Calculation
      Run calculations: 5: System
      Display dashboard: 5: System
      Show KPIs: 4: User
      See payout: 5: User
    section Exploration
      Read recovery gaps: 4: User
      See priority actions: 5: User
      Click quick question: 5: User
    section Conversation
      Ask "What should I fix first?": 5: User
      Get detailed plan: 5: Bot
      Ask "How to increase ₹3000?": 5: User
      Get boost plan: 5: Bot
    section Action
      Review step-by-step: 5: User
      Save plan: 5: User
      Implement actions: 5: User
```

---

## 14. Slab Rate Decision Tree

```mermaid
graph TB
    START[Achievement %] --> VINT{Vintage?}
    
    VINT -->|M13+| M13
    VINT -->|M4-M12| M4
    VINT -->|M0-M3| M0
    
    subgraph "M13+ Flow"
        M13 --> M13_70{< 70%?}
        M13_70 -->|Yes| R0[0.00% ⚠️]
        M13_70 -->|No| M13_85{< 85%?}
        M13_85 -->|Yes| R040[0.40%]
        M13_85 -->|No| M13_100{< 100%?}
        M13_100 -->|Yes| R060[0.60%]
        M13_100 -->|No| M13_125{< 125%?}
        M13_125 -->|Yes| R100[1.00%]
        M13_125 -->|No| M13_150{< 150%?}
        M13_150 -->|Yes| R110[1.10%]
        M13_150 -->|No| M13_200{< 200%?}
        M13_200 -->|Yes| R120[1.20%]
        M13_200 -->|No| M13_300{< 300%?}
        M13_300 -->|Yes| R130[1.30%]
        M13_300 -->|No| R150[1.50%]
    end
    
    subgraph "M4-M12 & M0-M3 Flow"
        M4 --> M4_60{< 60%?}
        M0 --> M4_60
        M4_60 -->|Yes| R0B[0.00%]
        M4_60 -->|No| M4_85{< 85%?}
        M4_85 -->|Yes| R040B[0.40%]
        M4_85 -->|No| M4_100{< 100%?}
        M4_100 -->|Yes| R060B[0.60%]
        M4_100 -->|No| M4_REST[...continues<br/>same as M13+]
    end
    
    style R0 fill:#FFE6E6
    style R040 fill:#FFE6CC
    style R150 fill:#E6FFE6
```

---

## 15. Persistency Multiplier Decision Tree

```mermaid
graph TB
    START[Persistency %] --> VINT{Vintage?}
    
    VINT -->|M0-M3| M0[Always 1.00×]
    VINT -->|M4-M12| CALC
    VINT -->|M13+| CALC[Calculate Multiplier]
    
    CALC --> TARGET{Get Target}
    TARGET --> T86[Target: 86%]
    
    T86 --> CHECK1{≥ target+4?}
    CHECK1 -->|Yes ≥90%| M115[1.15× +15%]
    CHECK1 -->|No| CHECK2{≥ target+2?}
    
    CHECK2 -->|Yes ≥88%| M110[1.10× +10%]
    CHECK2 -->|No| CHECK3{≥ target?}
    
    CHECK3 -->|Yes ≥86%| M100[1.00× Target]
    CHECK3 -->|No| CHECK4{≥ target-5?}
    
    CHECK4 -->|Yes ≥81%| M085[0.85× -15%]
    CHECK4 -->|No| CHECK5{≥ target-10?}
    
    CHECK5 -->|Yes ≥76%| M070[0.70× -30%]
    CHECK5 -->|No| M050[0.50× -50%]
    
    style M0 fill:#E6FFE6
    style M115 fill:#E6FFE6
    style M100 fill:#E6FFE6
    style M050 fill:#FFE6E6
```

---

## 16. Language Detection & Response Flow

```mermaid
graph TB
    START[User Input] --> LOWER[Convert to lowercase]
    LOWER --> SCAN[Scan for markers]
    
    SCAN --> COUNT[Count hinglish words]
    
    subgraph "Markers"
        M1[kya, hai, kaise]
        M2[kyun, mera, ka]
        M3[kitna, chahiye]
        M4[badhao, karo]
    end
    
    COUNT --> SCORE{Score ≥ 2?}
    SCORE -->|Yes| LANG1[Language: hinglish]
    SCORE -->|No| LANG2[Language: english]
    
    LANG1 --> PROCESS[Process Intent]
    LANG2 --> PROCESS
    
    PROCESS --> HANDLER[Call Handler]
    HANDLER --> H{H function}
    
    H --> HCHECK{Language?}
    HCHECK -->|hinglish| RESP1[Return Hinglish text]
    HCHECK -->|english| RESP2[Return English text]
    
    RESP1 --> FORMAT[Format Response]
    RESP2 --> FORMAT
    
    FORMAT --> DISPLAY[Display to User]
    
    style LANG1 fill:#FFE6CC
    style LANG2 fill:#E6F3FF
    style DISPLAY fill:#E6FFE6
```

---

## 17. Memory & Performance Optimization

```mermaid
graph LR
    subgraph "Memoization"
        A1[runCalc] --> A2{employee changed?}
        A2 -->|No| A3[Return cached]
        A2 -->|Yes| A4[Recalculate]
    end
    
    subgraph "Lazy Loading"
        B1[Messages] --> B2[Render visible only]
        B2 --> B3[Virtualize scroll]
    end
    
    subgraph "Debouncing"
        C1[User typing] --> C2[Wait 300ms]
        C2 --> C3[Process input]
    end
    
    subgraph "State Updates"
        D1[Batch updates] --> D2[Single re-render]
    end
    
    A4 --> PERF[Optimized App]
    B3 --> PERF
    C3 --> PERF
    D2 --> PERF
    
    style PERF fill:#E6FFE6
```

---

This completes the comprehensive flow diagram documentation for the Sahayak system!
