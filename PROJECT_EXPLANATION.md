# ESG Narratives Generator - Project Explanation

## 🎯 Project Overview

**Purpose:** AI-powered platform that generates professional ESG (Environmental, Social, Governance) narratives for sustainable finance deals, helping banks assess and document green financing projects.

**Target User:** Head of Sustainable Finance / Corporate Banking at Bank of Ireland

**Problem Solved:** Manual creation of ESG narratives is time-consuming. This tool automates narrative generation, eligibility assessment, and compliance documentation.

---

## 📊 Data Sources & Architecture

### 1. **Projects Library** (`src/data/projectsLibrary.json`)

**What it is:** 32 synthetic (fake but realistic) sustainable finance projects

**Data Structure:**
```json
{
  "id": "PRJ001",
  "name": "Atlantic Wind Farm Phase 2",
  "sector": "Renewable Energy / Onshore Wind",
  "project_type": "Construction",
  "use_of_proceeds": "Build a 50MW onshore wind farm",
  "esg_kpis": {
    "projected_reduction_tCO2e": 55000,
    "annual_energy_output_MWh": 110000,
    "jobs_created": 42
  }
}
```

**Where data comes from:**
- **Manually created** synthetic data based on real-world sustainable finance projects
- Covers diverse sectors: Wind, Solar, Buildings, Transport, Agriculture, Waste Management
- Includes projects with varying eligibility levels (Excellent, Eligible, Minimum, Not Eligible)

**Why synthetic data:**
- Real bank data is confidential
- Demonstrates proof-of-concept without privacy concerns
- Allows testing all scenarios (good and bad projects)

---

### 2. **EU Taxonomy Database** (`server/index.js` - taxonomySnippets)

**What it is:** In-memory database of ESG framework references

**Data Structure:**
```javascript
{
  id: "eu_tx_01",
  text: "EU Taxonomy: Electricity generation from wind is eligible if lifecycle carbon intensity < 100g CO2e/kWh.",
  keywords: ["wind", "renewable", "electricity", "carbon"],
  categories: ["energy", "renewable"]
}
```

**Where data comes from:**
- **Public ESG frameworks:**
  - EU Taxonomy (European Union's green classification system)
  - ICMA Green Bond Principles
  - TCFD (Task Force on Climate-related Financial Disclosures)
- Simplified and summarized for prototype purposes

**How it works:**
- **RAG (Retrieval-Augmented Generation):** When a project is submitted, the system searches for relevant taxonomy snippets based on sector and keywords
- **Category-based matching:** Projects are matched to appropriate framework references
- **Citation:** Narratives include references like `[eu_tx_01]` to show which standards were used

---

## 🔄 How the System Works (Step-by-Step)

### **Step 1: Project Selection**
**Component:** `ProjectsLibrary.jsx`

1. User opens the app → Projects Library page loads
2. 32 projects displayed in grid format with:
   - Project name and sector
   - Status badge (Excellent/Eligible/Minimum/Not Eligible)
   - Key metrics (CO2, Jobs)
3. User clicks a project → Data auto-fills Deal Input form

**Data Flow:**
```
projectsLibrary.json → ProjectsLibrary component → handleSelectProject() → DealInputForm
```

---

### **Step 2: Deal Input**
**Component:** `DealInputForm.jsx`

**User can:**
- Use pre-filled data from library
- Manually enter new project data
- Upload JSON file

**Data Captured:**
- Sector (e.g., "Renewable Energy / Wind")
- Project Type (e.g., "Construction")
- Use of Proceeds (e.g., "Build 50MW wind farm")
- ESG KPIs:
  - CO2 Reduction (tCO2e/year)
  - Energy Output (MWh/year)
  - Jobs Created

---

### **Step 3: Backend Processing**
**File:** `server/index.js`

When user clicks "Generate Narratives":

#### **3.1 Taxonomy Retrieval (RAG)**
```javascript
// Function: queryTaxonomy()
1. Analyze project sector and text
2. Detect category (energy, buildings, transport, etc.)
3. Search taxonomy database for relevant snippets
4. Return top 3 matching references
```

**Example:**
- Input: "Renewable Energy / Wind"
- Detected Category: "energy"
- Retrieved: `[eu_tx_01]`, `[icma_gbp_02]`

#### **3.2 Eligibility Assessment**
```javascript
// Function: assessDeal()
1. Calculate project score (0-100) based on:
   - Environmental Metrics (40 points): CO2 + Energy
   - Social Metrics (15 points): Jobs
   - Project Information (20 points): Completeness
   - Taxonomy Alignment (15 points): Framework references
   - Narrative Quality (10 points): Auto-generated = full points

2. Determine eligibility:
   - ≥80 points = Fully Eligible ✅
   - 60-79 points = Conditionally Eligible ⚠️
   - <60 points = Not Eligible ❌
```

**Thresholds Used:**
```javascript
CO2 Reduction:
- Excellent: ≥50,000 tCO2e
- Good: ≥20,000 tCO2e
- Acceptable: ≥5,000 tCO2e
- Minimum: ≥1,000 tCO2e

Energy Output:
- Excellent: ≥100,000 MWh
- Good: ≥50,000 MWh
- Acceptable: ≥10,000 MWh
- Minimum: ≥1,000 MWh
```

#### **3.3 Narrative Generation**
```javascript
// Function: generateNarratives()
1. Determine eligibility level (excellent/eligible/minimum/not_eligible)
2. Generate customized narrative based on level:
   - Excellent: Positive tone, no red flags
   - Eligible: Meets baseline, opportunities for improvement
   - Minimum: Caution warnings, marginal eligibility
   - Not Eligible: Clear rejection, what's needed to qualify

3. Include:
   - Deal Summary
   - ESG Alignment
   - Key Sustainability Impacts
   - Key ESG Risks
   - Mitigants
   - Monitoring Plan
   - Items for Risk Committee Attention
```

#### **3.4 Realistic Recommendations**
```javascript
// Function: generateRealisticRecommendations()
1. Only for projects scoring <80
2. Identify specific issues (low CO2, low energy, low social impact)
3. Generate sector-specific recommendations:
   - Renewable Energy: Add turbines, battery storage, green hydrogen
   - Buildings: Heat pumps, solar PV, insulation upgrades
   - Transport: Expand EV network, renewable energy, transit integration
   - Agriculture: Regenerative practices, on-farm renewables

4. Each recommendation includes:
   - Issue identification
   - Why it matters for sustainable finance
   - 2-3 concrete actions with implementation details
   - ESG benefits
   - Estimated impact
```

---

### **Step 4: Frontend Display**

#### **Assessment Page** (`ReviewPanel.jsx`)
**Displays:**
- Overall score (0-100) with color coding
- Score breakdown by category
- Eligibility status with thresholds
- Critical issues and recommendations
- **Realistic ESG Advisory Recommendations** (orange section)
- Data provenance (taxonomy references used)

#### **Narratives Page** (`NarrativeDisplay.jsx`)
**Displays:**
- Internal risk narrative (for risk committees)
- External sustainability snippet (for investors/reports)
- Formatted for easy reading

#### **ESG Dashboard** (`ESGDashboard.jsx`)
**Displays:**
- Visual metrics with icons
- CO2 reduction chart
- Energy output chart
- Jobs created
- Sector and project type

#### **Taxonomy Page** (`TaxonomyPanel.jsx`)
**Displays:**
- Relevant taxonomy snippets used
- Framework references (EU Taxonomy, ICMA, TCFD)
- RAG metadata (how snippets were retrieved)

#### **Export Page** (`ExportView.jsx`)
**Allows:**
- Download as TXT (plain text)
- Download as PDF (formatted document)
- Download as JSON (structured data)
- Copy to clipboard

---

## 🔧 Technical Stack

### **Frontend**
- **React** - UI framework
- **Vite** - Build tool (fast development)
- **Tailwind CSS** - Styling
- **jsPDF** - PDF generation

### **Backend**
- **Node.js + Express** - Server
- **In-memory RAG** - Taxonomy retrieval (no external database needed)

### **Data Storage**
- **JSON files** - Projects library and taxonomy data
- **No database** - Everything runs locally for prototype

---

## 📈 Key Features

### 1. **Smart Scoring System**
- Objective 0-100 score based on measurable criteria
- Transparent breakdown showing exactly where points come from
- Aligned with real EU Taxonomy thresholds

### 2. **Realistic Recommendations**
- Not just "add more CO2 reduction"
- Sector-specific, actionable improvements
- Implementation paths explained
- ESG benefits clearly stated

### 3. **Multiple Eligibility Levels**
- Different narratives for different project quality
- Helps banks understand risk levels
- Clear guidance on what's needed to improve

### 4. **Data Provenance**
- Every assessment shows which frameworks were used
- Transparent about synthetic data
- Citations included in narratives

### 5. **Professional Export**
- Multiple formats for different use cases
- Ready for reports, presentations, documentation

---

## 🎓 Demo Flow Example

**Scenario: Testing "Organic Farm Expansion" (Not Eligible)**

1. **Select Project:** Click "Organic Farm Expansion" in Projects Library
2. **View Data:** See it has only 3,200 tCO2e (below 5,000 minimum)
3. **Generate:** Click "Generate Narratives"
4. **Assessment:** Score = ~35/100 (Not Eligible)
5. **Recommendations:** See agriculture-specific advice:
   - Implement regenerative agriculture practices
   - Install on-farm renewable energy
   - With detailed implementation steps
6. **Narrative:** Read "❌ NOT ELIGIBLE" narrative explaining why
7. **Export:** Download PDF for documentation

---

## 💡 Value Proposition

**For Banks:**
- ⏱️ **Time Savings:** Minutes instead of hours per deal
- 📊 **Consistency:** Standardized assessment criteria
- ✅ **Compliance:** Aligned with EU Taxonomy and ICMA standards
- 🤝 **Collaboration:** Better communication between risk, business, and sustainability teams

**For This Prototype:**
- Demonstrates AI capability in sustainable finance
- Shows practical application of RAG (Retrieval-Augmented Generation)
- Proves concept without requiring real confidential data
- Ready to integrate with actual AI model

---

## 🔮 Future Enhancements

1. **Real AI Integration:** Replace simulated narratives with actual AI model
2. **Live Database:** Connect to real taxonomy databases with updates
3. **User Authentication:** Multi-user support with role-based access
4. **Version History:** Track changes to assessments over time
5. **Batch Processing:** Assess multiple deals simultaneously
6. **Custom Thresholds:** Allow banks to set their own criteria

---

## 📝 Summary

This project demonstrates how AI can transform sustainable finance operations by:
- Automating tedious narrative writing
- Providing objective, consistent assessments
- Offering actionable improvement recommendations
- Maintaining transparency and compliance

All using synthetic data and public frameworks, making it a perfect proof-of-concept for Bank of Ireland's sustainable finance initiative.
