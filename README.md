# Government Scheme & Loan Eligibility Guidance Module

A backend-only, rule-based advisory system that recommends relevant government schemes and loan options to farmers based on crop disease detection results and reported crop loss information.

## 🎯 Overview

This backend implements a rule-based eligibility advisory system that maps farmer-reported crop loss data to relevant government schemes and loan options using curated policy rules.

**Important:** This system provides guidance only and does not automate any application or approval process.

## ✨ Features

- ✅ Rule-based scheme and loan matching
- ✅ REST API endpoints for recommendations
- ✅ Input validation and sanitization
- ✅ Comprehensive government scheme database (PMFBY, PM-KISAN, Soil Health Card)
- ✅ Loan options (KCC, MISS, Term Loans)
- ✅ State-specific crop loss compensation schemes
- ✅ Detailed eligibility explanations
- ✅ No personal data collection (Aadhaar, bank accounts, biometrics)

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the server:**
   ```bash
   npm start
   ```

3. **For development (with auto-restart):**
   ```bash
   npm run dev
   ```

The server will start on `http://localhost:3000`

## 📡 API Endpoints

### Health Check
```http
GET /
```

Returns API information and available endpoints.

### Recommend Schemes
```http
POST /api/recommend/schemes
```

**Request Body:**
```json
{
  "cropType": "Rice",
  "detectedDisease": "Blast disease",
  "lossType": "disease",
  "lossSeverity": "high",
  "state": "Andhra Pradesh",
  "landholdingCategory": "small"
}
```

**Response:**
```json
{
  "success": true,
  "farmerInput": {
    "cropType": "Rice",
    "detectedDisease": "Blast disease",
    "lossType": "disease",
    "lossSeverity": "high",
    "state": "Andhra Pradesh",
    "landholdingCategory": "small"
  },
  "totalRecommendations": 4,
  "recommendations": [
    {
      "schemeName": "Pradhan Mantri Fasal Bima Yojana (PMFBY)",
      "schemeId": "pmfby",
      "category": "crop_insurance",
      "reason": "Covers disease loss. Applicable for high severity losses...",
      "eligibilitySummary": "Eligible for: disease, pest, flood, drought losses...",
      "benefits": "Coverage against crop loss due to natural calamities...",
      "requiredDocuments": [...],
      "applicationChannel": "Banks / Common Service Centers (CSC) / Insurance companies",
      "officialLink": "https://pmfby.gov.in/",
      "disclaimer": "Final eligibility and approval depend on government authorities..."
    }
  ],
  "systemDisclaimer": "This is an advisory system only...",
  "note": "This system does not collect Aadhaar, bank account numbers..."
}
```

### Recommend Loans
```http
POST /api/recommend/loans
```

**Request Body:** (Same as schemes endpoint)

**Response:** (Similar structure with loan-specific details including interest rates, loan amounts, and repayment periods)

## 📋 Input Parameters

| Parameter | Type | Required | Values | Description |
|-----------|------|----------|--------|-------------|
| `cropType` | string | Yes | Any crop name | Type of crop affected |
| `detectedDisease` | string | No | Disease name | Detected disease from image analysis |
| `lossType` | string | Yes | `disease`, `pest`, `flood`, `drought` | Type of crop loss |
| `lossSeverity` | string | Yes | `low`, `medium`, `high` | Severity of loss |
| `state` | string | Yes | State name | State or region of farmer |
| `landholdingCategory` | string | No | `small`, `marginal`, `others` | Size of landholding |

## 🏛️ Included Schemes & Loans

### Government Schemes
1. **Pradhan Mantri Fasal Bima Yojana (PMFBY)** - Crop insurance
2. **PM-KISAN** - Direct income support
3. **Soil Health Card Scheme** - Soil testing and advisory
4. **State Crop Loss Compensation Schemes** - State-specific relief (Andhra Pradesh, Punjab, Maharashtra, Karnataka, Telangana)

### Loan & Credit Support
1. **Kisan Credit Card (KCC)** - Flexible credit facility
2. **Modified Interest Subvention Scheme (MISS)** - Interest subsidy
3. **Agriculture Term Loan** - Long-term recovery loans

## 🛡️ Security & Compliance

### Data Protection
- ❌ No Aadhaar collection
- ❌ No bank account numbers
- ❌ No biometric data
- ❌ No personal identifiers stored
- ✅ Input validation and sanitization
- ✅ Advisory-only system

### Restrictions
The system does NOT:
- Submit or process applications
- Perform identity verification
- Scrape government websites
- Use real-time government APIs
- Store chat, voice, or image files

## 🔧 Project Structure

```
govtschemes/
├── src/
│   ├── data/
│   │   ├── schemes.js          # Government schemes database
│   │   └── loans.js            # Loan options database
│   ├── services/
│   │   ├── schemeMatchingEngine.js   # Rule-based scheme matching
│   │   └── loanMatchingEngine.js     # Rule-based loan matching
│   ├── routes/
│   │   ├── schemeRoutes.js     # Scheme API endpoints
│   │   └── loanRoutes.js       # Loan API endpoints
│   ├── utils/
│   │   └── validator.js        # Input validation
│   └── server.js               # Express server
├── package.json
└── README.md
```

## 📖 Example Usage

### Using cURL

**Get Scheme Recommendations:**
```bash
curl -X POST http://localhost:3000/api/recommend/schemes \
  -H "Content-Type: application/json" \
  -d '{
    "cropType": "Wheat",
    "lossType": "drought",
    "lossSeverity": "high",
    "state": "Punjab"
  }'
```

**Get Loan Recommendations:**
```bash
curl -X POST http://localhost:3000/api/recommend/loans \
  -H "Content-Type: application/json" \
  -d '{
    "cropType": "Cotton",
    "lossType": "pest",
    "lossSeverity": "medium",
    "state": "Maharashtra",
    "landholdingCategory": "small"
  }'
```

### Using JavaScript (Fetch API)

```javascript
const getFarmerRecommendations = async () => {
  const farmerData = {
    cropType: "Rice",
    detectedDisease: "Bacterial leaf blight",
    lossType: "disease",
    lossSeverity: "medium",
    state: "Karnataka",
    landholdingCategory: "marginal"
  };

  // Get scheme recommendations
  const schemesResponse = await fetch('http://localhost:3000/api/recommend/schemes', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(farmerData)
  });
  const schemes = await schemesResponse.json();
  console.log('Schemes:', schemes);

  // Get loan recommendations
  const loansResponse = await fetch('http://localhost:3000/api/recommend/loans', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(farmerData)
  });
  const loans = await loansResponse.json();
  console.log('Loans:', loans);
};

getFarmerRecommendations();
```

### Using Python (requests)

```python
import requests
import json

farmer_data = {
    "cropType": "Sugarcane",
    "lossType": "flood",
    "lossSeverity": "high",
    "state": "Andhra Pradesh",
    "landholdingCategory": "others"
}

# Get scheme recommendations
schemes_response = requests.post(
    'http://localhost:3000/api/recommend/schemes',
    json=farmer_data
)
print("Schemes:", json.dumps(schemes_response.json(), indent=2))

# Get loan recommendations
loans_response = requests.post(
    'http://localhost:3000/api/recommend/loans',
    json=farmer_data
)
print("Loans:", json.dumps(loans_response.json(), indent=2))
```

## 🧪 Testing

### Test with sample data:

```bash
# Test scheme recommendations
curl -X POST http://localhost:3000/api/recommend/schemes \
  -H "Content-Type: application/json" \
  -d '{
    "cropType": "Rice",
    "detectedDisease": "Brown spot",
    "lossType": "disease",
    "lossSeverity": "high",
    "state": "Telangana",
    "landholdingCategory": "small"
  }'

# Test loan recommendations
curl -X POST http://localhost:3000/api/recommend/loans \
  -H "Content-Type: application/json" \
  -d '{
    "cropType": "Maize",
    "lossType": "drought",
    "lossSeverity": "medium",
    "state": "Maharashtra"
  }'
```

## 🔍 Rule-Based Matching Logic

The system uses deterministic IF-ELSE logic to match schemes and loans:

1. **Loss Type Match:** Checks if the scheme/loan covers the reported loss type
2. **Severity Check:** Validates loss severity against scheme eligibility
3. **Geographic Match:** Matches state/region with scheme availability
4. **Landholding Category:** Filters based on farmer category (if provided)
5. **Crop Type:** Ensures crop compatibility
6. **Priority Scoring:** Ranks recommendations by relevance

## ⚠️ Disclaimer

**This is an advisory system only.**

- Final eligibility and approval depend on government authorities and financial institutions
- Farmers must verify current scheme details from official government portals before applying
- The system does not submit or process applications
- Interest rates, loan amounts, and scheme benefits may vary
- Farmers should visit banks or government offices for actual application procedures

## 📚 Data Sources

All scheme and loan information is sourced from official government portals:
- PMFBY: https://pmfby.gov.in/
- PM-KISAN: https://pmkisan.gov.in/
- Soil Health Card: https://soilhealth.dac.gov.in/
- NABARD: https://www.nabard.org/

## 🤝 Contributing

This is a static, curated system. To add new schemes or loans:

1. Research official government portals
2. Add entries to `src/data/schemes.js` or `src/data/loans.js`
3. Update matching logic in service files if needed
4. Test thoroughly with various input combinations

## 📄 License

ISC

## 📞 Support

For technical issues or questions about the API, please refer to the API documentation or check the official government scheme websites for scheme-specific queries.

---

**Built for farmers. Powered by policy rules. Focused on guidance.**
