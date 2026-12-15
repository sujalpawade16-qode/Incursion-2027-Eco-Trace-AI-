🌱 EcoTrace AI — The Proof FactoryOthers detect trash. We manufacture trust.A computer-vision audit engine that watches waste sorting lines, converts brand counts into government-grade EPR weights, catches fraud in real time, and prints cryptographically verifiable Green Receipts.Explore the Architecture • Anti-Fraud & Security • Tech Stack • Quick Start📖 The Problem: A Messy Room with the Lights OffUnder EPR (Extended Producer Responsibility) mandates, FMCG and beverage companies must recover and recycle an equivalent tonnage of the plastic packaging they put into the market.However, the waste supply chain suffers from a massive trust gap:Brands need auditable, gram-accurate proof of recovery by plastic type and brand—not vague estimates.Informal Scrap Shops & Collectors sort thousands of items daily, but rely on handwritten logs that are easy to forge or miscalculate.The Result: Fake paperwork is cheap, real recycling looks identical to pretend recycling on paper, and greenwashing thrives.EcoTrace AI sits right in the middle of the sorting floor—turning physical waste sorting into tamper-proof, auditable digital evidence.💡 Our Big Idea: A Factory That Makes ProofEcoTrace AI is a dual-camera smart vision system deployed directly at waste sorting facilities (supporting both Conveyor Belt Mode and Sorting Tray/Chute Mode).Instead of just generating pretty charts, every sorting session produces one immutable Green Receipt backed by an evidence vault of timestamped photos and cryptographic hashes.✨ Four Pillars No Other System Combines🧾 The Green Receipt: An itemized, shop-style bill for collected waste showing brand breakdowns, exact weights, human-review percentages, tracking quality scores, and honest counts of "Others" and "Unclassifiable" items.🔍 The Public Checker (verify.ecotrace.ai): Zero blind trust. Anyone—auditors, regulators, or judges—can enter a Receipt ID on their phone to verify that every single photo's cryptographic fingerprint matches the immutable public log.🧠 Human-in-the-Loop Learning: Uncertain predictions are routed to a fast human review queue. Every correction automatically becomes training data, making the model smarter every day.📊 The Redesign Advisor: Actionable sustainability intelligence that tells brands which packaging SKU creates the most unrecyclable waste and how material changes reduce their EPR liability.⚙️ How It Works: The Proof Pipelinegraph LR
    A[Dual Cameras<br/>Top + Side Angle] --> B[Robot 1: YOLOv11<br/>Shape & Size Detection]
    B --> C[ByteTrack<br/>Sticky ID + Finish Line]
    C --> D[Robot 2: Brand Classifier<br/>+ EasyOCR Tiebreaker]
    D --> E{Confidence<br/>> 80%?}
    E -- Yes --> F[Weight Matrix<br/>Brand × Form × Size]
    E -- No --> G[Human Review Queue<br/>Active Learning Loop]
    G --> F
    F --> H[Green Receipt<br/>Provisional ➔ FINAL]
    H --> I[Evidence Vault<br/>SHA-256 Hashes to GitHub]
1. Foolproof Counting RulesA camera captures ~30 frames per second. To ensure a single bottle is never counted twice—and glitches never pollute the data—we enforce strict spatial rules:Invisible Finish Line: Using ByteTrack, each item receives a sticky ID and is counted at the exact frame its center crosses the trigger line.No Newborns at the Line: An item must be tracked for at least 8–10 consecutive frames before crossing to be valid (eliminating ghost IDs).One-Direction Enforcement: Any tracked object moving backward against the belt/chute flow is discarded as a tracking glitch.Self-Grading Quality: Every receipt prints its own Tracking Quality Score (e.g., ID mix-up rate: 0.4%).2. The Versioned Weight Matrix (Brand × Form × Size)Regulators measure EPR compliance in kilograms, not item counts. A 250 ml PET bottle (~18 g) weighs less than half of a 2 L bottle (~42 g), while glass bottles weigh ~380 g.EcoTrace AI calculates weight using a versioned lookup table calibrated from real physical weighings:
$$\text{Weight} = \text{Matrix}[\text{Brand}][\text{Form}][\text{Size}] \times \text{Count}$$On-Site Homework Check: Operators weigh a random 10% sample of sorted items on a standard platform scale during the session, printing the live margin of error directly onto the receipt.🛡️ Anti-Fraud & Tamper ResistanceA proof system must survive attempts to game it—both by bad actors on the floor and by operators trying to alter records later.Threat VectorHow EcoTrace AI Neutralizes ItThe Replay Attack(Running the same 200 bottles past the camera 5 times)1. Tamper-Evident Bins: Counted waste drops into bins sealed with numbered physical seals photographed into the vault.2. Total Scale Cap: Estimated session weight cannot exceed the incoming batch weight on the floor scale.3. Pattern Alarm: Triggers a live dashboard alert if brand/size distributions anomalously mirror a recent session.Post-Session Photo Edits(Altering evidence in the database)Upon session close, SHA-256 hashes of all item photos are automatically committed to an append-only public GitHub log and emailed to stakeholders. Editing a single pixel breaks the hash verification in the Public Checker.Timestamp ManipulationCameras sync via NTP (Network Time Protocol), anchored to daily cryptographic hash chains.Model Drift(Seasonal packaging redesigns)The Model Health Meter monitors "Unknown" rates and OCR fallback spikes, alerting operators when a brand redesign requires quick retraining.Data Privacy & Conflict of InterestSupabase Row-Level Security (RLS) ensures brands only see their own SKU data while municipal auditors see aggregated material totals.🧾 Sample Green Receipt Output====================================================================
                  ECOTRACE AI — GREEN RECEIPT
                  Status: FINAL | Site: Pune-01
====================================================================
Session ID   : ECO-2026-0894-PNQ
Timestamp    : 2026-12-15 14:00:00 IST -> 16:30:00 IST
Mode         : Tray Chute (Dual-Cam) | Weight Matrix: v4.0
--------------------------------------------------------------------
BRAND          COUNT    VERIFICATION METHOD              WEIGHT
--------------------------------------------------------------------
Coca-Cola        200    AI + Human Checked (10% rev)     5.60 kg
Sprite           300    AI Verified (>80% conf)          8.40 kg
Lay's            150    AI + Human Checked (6% rev)      0.60 kg
--------------------------------------------------------------------
CLIENT TOTAL     650    Billable EPR Weight             14.60 kg
--------------------------------------------------------------------
HONESTY & AUDIT METRICS:
• Others (Non-client brands)     : 342 items (Logged, unbilled)
• Unclassifiable (Hidden labels) :   8 items (Counted by shape)
• Tracking Quality               : 0.4% ID mix-up rate (EXCELLENT)
• Sample Scale Verification      : 65 items weighed (4.1% variance)
• Tamper Seal ID                 : #SEAL-88412 (Photo Verified)
--------------------------------------------------------------------
Verify Cryptographic Hashes: https://verify.ecotrace.ai/ECO-2026-0894
====================================================================
🛠️ Tech StackDesigned to run offline-first on a single standard laptop (no expensive cloud GPUs required at the sorting site), syncing seamlessly when connectivity returns.Frontend & Public Checker: Next.js, React, Tailwind CSS (Operator Console, Client Analytics Dashboard, and Mobile Public Verifier)Backend & Session Engine: FastAPI, Python (Counting rules, anti-fraud heuristics, review queue, hash publisher)Computer Vision & Tracking: YOLOv11 + ByteTrack (Multi-angle shape detection, bounding-box size calibration, sticky ID tracking)Brand Classification & OCR: MobileNetV3 / Roboflow + EasyOCR (Swappable classifier slot with OCR text tiebreaking for crushed cans/bottles)Database & Auth: Supabase (PostgreSQL with Row-Level Security, Storage for evidence thumbnails)Immutable Audit Anchor: GitHub REST API (Automated append-only hash commits)Reporting: ReportLab (Offline-capable, one-click PDF Green Receipts & Excel audit exports)📂 Repository Structureecotrace-ai/
├── backend/                  # FastAPI server, session state machine & fraud detection
│   ├── vision/               # YOLOv11 + ByteTrack finish-line & direction logic
│   ├── classifiers/          # Brand classifier + EasyOCR tiebreaker pipeline
│   ├── audit/                # SHA-256 evidence hashing & GitHub log publisher
│   └── matrix/               # Versioned Brand × Form × Size weight tables
├── frontend/                 # Next.js web application
│   ├── app/operator/         # Live sorting floor camera & session UI
│   ├── app/review/           # Human-in-the-loop rapid verification queue
│   ├── app/dashboard/        # Brand EPR analytics, climate metrics & Redesign Advisor
│   └── app/verify/           # Public Checker (zero-login receipt verification)
├── models/                   # Local weights for YOLOv11 & brand classifiers
└── docs/                     # Solution architecture & calibration guides
🚀 Getting StartedPrerequisitesPython 3.10+Node.js 18+A Supabase project & a GitHub Personal Access Token (for public hash logging)1 or 2 USB Webcams (for Belt or Tray mode)1. Clone the Repositorygit clone https://github.com/your-username/ecotrace-ai.git
cd ecotrace-ai
2. Backend Setup (FastAPI + Vision Engine)cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
# Add SUPABASE_URL, SUPABASE_KEY, and GITHUB_AUDIT_REPO_TOKEN

uvicorn main:app --reload --port 8000
3. Frontend Setup (Next.js Dashboard & Public Checker)cd ../frontend
npm install

# Configure environment variables
cp .env.local.example .env.local
# Add NEXT_PUBLIC_API_URL=http://localhost:8000 and Supabase keys

npm run dev
Open http://localhost:3000/operator to start a sorting session, or visit http://localhost:3000/verify to test the Public Receipt Checker.🗺️ Roadmap & Known BoundariesWe believe radical honesty builds lasting trust:Current Scope: Calibrated for 6 high-volume packaging brands (Coca-Cola, Sprite, Pepsi, Amul, Lay's, Maggi) across PET, HDPE/MLP pouches, glass, and aluminum cans.Weight Estimation vs. Scale Weighing: Receipt weights are calibrated statistical estimates validated by a 10% physical sample check—clearly disclosed on every receipt.End-of-Line Boundary: EcoTrace AI proves waste was genuinely collected, sorted, and weighed at the recovery facility. Future versions will introduce QR-linked Recycler Hand-offs to track material all the way into the recycling furnace.Built for a transparent Circular Economy. What gets measured gets managed.
