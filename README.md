# autoplace-docs

# Drivado Places Search — Complete System Documentation

**Service:** Places Search API (Bun + Elasticsearch)
**Purpose:** Autocomplete search for chauffeur service pickup/dropoff locations
**Data:** 1.3M+ places (1.29M hotels + 16K airports) in 3 languages (EN, AR, ES)

---

## 1. The Big Picture

```
 USER TYPES IN SEARCH BOX
          │
          ▼
 ┌──────────────────────┐
 │   Places Search API   │  ← Bun server
 │   (our service)       │
 └──────────┬───────────┘
            │
            ▼
 ┌──────────────────────┐     ┌──────────────────────┐
 │   Elasticsearch       │     │   Google Places API   │
 │   (our database)      │     │   (external, costs $) │
 │   1.3M places         │     │   only when needed    │
 └──────────────────────┘     └──────────────────────┘
            │                            │
            └──────────┬─────────────────┘
                       ▼
              RESULTS SENT TO USER
                       │
                       ▼
            USER SELECTS A PLACE
                       │
                       ▼
 ┌──────────────────────┐
 │   Place Save Service  │  ← If from Google, save to our ES
 │   (cache + dedup)     │     so next time we don't need Google
 └──────────────────────┘
```

**Key principle:** Use our own Elasticsearch data first. Only call Google when ES can't find a good match. Every Google result gets saved back to ES, so the database grows smarter over time.

---

## 2. Where Data Lives

### 2.1 Elasticsearch Index

**Index name:** `places`
**Servers:** Primary (5.9.12.217) + Replica (144.76.166.214)

Each place is a JSON document:

```
┌──────────────────────────────────────────────────────────────────┐
│  placeId        "Drv_1770203124754_mu0g101"  ← unique ID        │
│  placenameEN    "Hilton Munich Airport,Munich,Germany"           │
│  placenameAR    "هيلتون ميونخ إيربورت، ميونخ، ألمانيا"            │
│  placenameES    "Hilton Munich Airport, Múnich, Alemania"        │
│  type           "hotel"  (or "airport")                          │
│  iata           null     (or "LHR", "JFK" for airports)         │
│  lat            48.353   (latitude)                              │
│  lng            11.786   (longitude)                             │
│  postcode       "85356"                                          │
│  location       { lat: 48.353, lon: 11.786 }  ← for geo queries │
│  source         "dmaps"  (or "external")                         │
└──────────────────────────────────────────────────────────────────┘
```

**Two types of data:**

| Type | Count | Has IATA | Example |
|------|-------|----------|---------|
| airport | 16,035 | Yes (LHR, JFK, BOM) | London Heathrow Airport,London,United Kingdom |
| hotel | 1,298,120 | Always null | Hilton Munich Airport,Munich,Germany |

**How names are stored:** `"Hotel Name,City,Country"` — comma-separated. This matters for query logic.

### 2.2 Data Sources

```
 ┌──────────────────┐
 │  Bulk Import      │ → 1.3M airports/hotels loaded at setup
 │  (one-time)       │   Source field = "dmaps"
 └──────────────────┘

 ┌──────────────────┐
 │  Google Places    │ → When user selects a Google result,
 │  (ongoing)        │   it gets saved to ES with source = "dmaps"
 └──────────────────┘   PlaceId prefix: "Drv_" (after save) or "ChIJ..." (Google raw)
```

---

## 3. Search Flow — Step by Step

When a user types something in the search box, here's exactly what happens:

### 3.1 Entry Point

```
User types "hilton munich airport"
    │
    ▼
Controller receives GET /api/v1/search?q=hilton+munich+airport&limit=10
    │
    ▼
Calls smartSearch("hilton munich airport", 10) in decision-engine.js
    │
    ▼
First thing: detectQueryType() in search.js figures out WHAT KIND of query this is
```

### 3.2 Query Type Detection (detectQueryType)

This is the brain of the system. It looks at the words and classifies the query.

**What it checks:**

```
Input: "hilton munich airport"
    │
    ├── Has comma?  → NO  (if yes → "exact_name" type)
    │
    ├── Has airport keyword?  → YES ("airport" found)
    │   Airport keywords: airport, airports, airpor, airprot, aiport,
    │                     aeropuerto, airpo, aeroport
    │
    ├── Has hotel indicator?  → YES ("hilton" is a hotel brand)
    │   Hotel indicators include:
    │   • Brands: hilton, marriott, hyatt, sheraton, westin, sofitel...
    │   • Generic: hotel, resort, inn, motel, lodge, hostel, villa...
    │   • Typo detection: "mariot" → detected as "marriott"
    │   • Compound brands: "double tree" → detected as "doubletree"
    │
    ├── Both airport keyword AND hotel indicator?  → YES
    │   
    └── Result: searchType = "hotel_near_airport"
```

**All 7 query types:**

```
┌─────────────────────┬───────────────────────────────┬──────────────────────────┐
│ Type                │ Example Queries               │ What Triggers It         │
├─────────────────────┼───────────────────────────────┼──────────────────────────┤
│ exact_name          │ "Holiday Inn, Kolkata, India"  │ Query has commas         │
│                     │                               │ (copy-paste from list)   │
├─────────────────────┼───────────────────────────────┼──────────────────────────┤
│ hotel_near_airport  │ "Hilton Munich Airport"        │ Has airport keyword      │
│                     │ "mariot airport mumbai"        │ AND hotel indicator      │
│                     │ "double tree london airport"   │ (brand, generic, typo,   │
│                     │                               │  or compound brand)      │
├─────────────────────┼───────────────────────────────┼──────────────────────────┤
│ iata                │ "LHR"                          │ Exactly 3 letters,       │
│                     │ "jfk"                          │ no airport keyword       │
├─────────────────────┼───────────────────────────────┼──────────────────────────┤
│ iata_airport        │ "LHR airport"                  │ 3 letters + airport      │
│                     │ "jfk airport"                  │ keyword                  │
├─────────────────────┼───────────────────────────────┼──────────────────────────┤
│ name_airport        │ "london airport"               │ Has airport keyword,     │
│                     │ "mumbai airport"               │ NO hotel indicator       │
├─────────────────────┼───────────────────────────────┼──────────────────────────┤
│ single_word         │ "hilton"                       │ One word, no airport     │
│                     │ "london"                       │ keyword                  │
├─────────────────────┼───────────────────────────────┼──────────────────────────┤
│ multi_word          │ "grand hyatt mumbai"           │ Multiple words, no       │
│                     │ "sofitel london heathrow"      │ airport keyword          │
└─────────────────────┴───────────────────────────────┴──────────────────────────┘
```

**Detection also produces:**

```javascript
{
  originalQuery: "hilton munich airport",        // what user typed
  cleanQuery: "hilton munich",                   // airport keyword removed
  correctedBrand: null,                          // or "marriott" if typo detected
  hasAirportKeyword: true,
  hasHotelIndicator: true,
  searchType: "hotel_near_airport"
}
```

### 3.3 Hotel Brand Typo Detection (checkHotelIndicator)

Users make typos. The system catches them in 3 steps:

```
User types "mariot"
    │
    ├── Step 1: Exact match in HOTEL_INDICATORS set?
    │   "mariot" → NO (set has "marriott", not "mariot")
    │
    ├── Step 2: Exact match in HOTEL_BRAND_TYPOS map?
    │   "mariot" → YES → maps to "marriott"
    │   (map has ~30 common misspellings)
    │
    └── Step 3: (only if Steps 1-2 fail)
        Levenshtein distance ≤ 2 against brand list?
        "marrott" vs "marriott" → distance = 1 → YES
        (catches unknown typos, only for words ≥ 4 chars)
```

**Compound brand detection** runs before individual word check:

```
"double tree london airport"
    │
    ├── Check word pairs: "double tree" → found in COMPOUND_BRANDS map
    │   Maps to "doubletree"
    │
    └── Result: hasHotelIndicator = true, correctedBrand = "doubletree"
```

---

## 4. Decision Engine (smartSearch)

After detection, the decision engine decides HOW to search and WHETHER to call Google.

### 4.1 Complete Flow

```
smartSearch("hilton munich airport", 10)
    │
    ▼
detectQueryType() → "hotel_near_airport"
    │
    │  ┌─────────────────────────────────────────────────────────┐
    │  │  ROUTING BASED ON QUERY TYPE                            │
    │  │                                                         │
    │  │  exact_name ──────────→ ES exact match path             │
    │  │  iata ────────────────→ ES only (airports)              │
    │  │  iata_airport ────────→ ES only (airports)              │
    │  │  name_airport ────────→ ES only (airports)              │
    │  │  hotel_near_airport ──→ ES both types, then evaluate    │
    │  │  single_word ─────────→ ES advanced, then evaluate      │
    │  │  multi_word ──────────→ ES advanced, then evaluate      │
    │  └─────────────────────────────────────────────────────────┘
    │
    ▼
```

### 4.2 Airport-Only Path (iata, iata_airport, name_airport)

```
"london airport" → name_airport
    │
    ▼
ES search with filter: type = "airport" ONLY
    │
    ▼
Return results. NEVER call Google for airports.
```

**Why never Google for airports?** We have all 16K airports in ES. Google adds no value and costs money.

### 4.3 Hotel-Near-Airport Path

```
"Hilton Munich Airport" → hotel_near_airport
    │
    ▼
ES search with NO type filter (both hotels and airports)
    │
    ▼
ES naturally ranks by word match:
  • "Hilton Munich Airport" hotel → 3/3 words match → HIGH score
  • "Munich Airport" airport → 2/3 words match → LOWER score
    │
    ▼
Is top score ≥ 10? ──YES──→ Return ES results (hotel first, airport 2nd-3rd)
    │
    NO
    │
    ▼
Fall through to Hotel 3-Step Flow (below)
```

### 4.4 Exact Name Path (query has commas)

```
"Holiday Inn Kolkata Airport, an IHG Hotel, Kolkata, India" → exact_name
    │
    ▼
Extract primary name: "Holiday Inn Kolkata Airport" (before first comma)
    │
    ▼
ES search:
  1. match_phrase on full string (boost 50) — exact match in index
  2. match_phrase on primary name (boost 40)
  3. All-words match on primary name (boost 25)
    │
    ▼
Is top score ≥ 5? ──YES──→ Return ES results. No Google needed.
    │
    NO
    │
    ▼
Fall through to Hotel 3-Step Flow
```

### 4.5 General Path + Airport Priority Check

```
"grand hyatt mumbai" → multi_word
    │
    ▼
Run advanced ES search (both types, airport boost)
    │
    ▼
Is top result an airport AND relevant to query?
    │
    ├── YES → Return ES results (airport prioritized)
    │         Relevance check: ≥50% of query words must match airport name
    │
    └── NO → Continue to Hotel 3-Step Flow
```

### 4.6 Hotel 3-Step Flow

This is the core decision logic for hotel queries. Goal: minimize Google calls while keeping search quality high.

```
 STEP 1: STRICT ES SEARCH
 ─────────────────────────
    │
    ▼
 Run strict hotel-only search (match_phrase + operator:and)
    │
    ▼
 Try original query first. If weak, try cleaned query
 (remove filler words: "hotel", "resort", "near", etc.)
    │
    ▼
 Score ≥ 10? ──────YES──→ RETURN ES results. Done.
 Score ≥ 5 with              No Google call needed.
 only 1 result? ──YES──→ RETURN ES results. Done.
    │
    NO (ES not confident enough)
    │
    ▼
 STEP 2: EVALUATE ADVANCED ES RESULTS
 ─────────────────────────────────────
    │
    ▼
 Use the advanced ES results from earlier
 Check: are any results "meaningful matches"?
 (≥80% of query words match with ≥60% character similarity)
    │
    ├── ZERO meaningful results → Call Google. Return Google results only.
    │
    ▼
 Check advanced score:
    │
    ├── Score ≤ 7 → Call Google. Return Google results only.
    │                (ES results too weak to trust)
    │
    ▼
 Score 8-9: Medium confidence. ES has something but not great.
    │
    ▼
 STEP 3: GOOGLE MERGE
 ────────────────────
    │
    ▼
 Call Google Places API
 Merge results: GOOGLE FIRST, then ES fills remaining slots
 Deduplicate by place name
    │
    ▼
 RETURN merged results
```

**Score thresholds summary:**

```
┌────────────────────┬────────┬─────────────────────────────┐
│ Threshold          │ Value  │ Meaning                     │
├────────────────────┼────────┼─────────────────────────────┤
│ STRICT_STRONG      │ 10     │ Strict search is confident  │
│ STRICT_SINGLE      │ 5      │ Only 1 result but decent    │
│ ADVANCED_STRONG    │ 9      │ Advanced search is good     │
│ ADVANCED_TOO_WEAK  │ 7-8    │ Below this → Google needed  │
│ EXACT_NAME_STRONG  │ 5      │ Exact name match threshold  │
└────────────────────┴────────┴─────────────────────────────┘

Score ranges and what happens:
  0-7:  ES too weak  → Google fallback (full Google results)
  8-9:  Medium       → Google merge (Google first + ES fills rest)
  10+:  Strong       → ES only (no Google call)
```

---

## 5. ES Query Builders — What Queries Look Like

Each query type has its own ES query builder. Here's what they actually send to Elasticsearch:

### 5.1 IATA Query (buildIataQuery)

```
User: "lhr"

ES gets:
  should: [
    IATA exact match "LHR" (boost 100)     ← highest priority
    fuzzy name match + type=airport (boost 10)
    fuzzy name match + type=hotel (boost 1) ← lowest priority
  ]

Result: London Heathrow Airport at top (IATA match)
```

### 5.2 Name Airport Query (buildNameAirportQuery)

```
User: "london airport" → cleanQuery = "london"

ES gets (all wrapped in type=airport filter):
  dis_max: [
    IATA exact match (boost 100)
    large airport + city wildcard match (boost 85)
    large airport + name match (boost 75)
    exact name match (boost 50)
    city/location comma pattern (boost 45, 40)
    multi-language match (boost 30)
    fuzzy fallback (boost 10)
  ]

Result: London airports ranked by relevance
```

### 5.3 Hotel-Near-Airport Query (buildHotelNearAirportQuery)

```
User: "hilton munich airport"

ES gets (NO type filter — both hotels and airports):
  dis_max: [
    All words must match "hilton munich airport" (boost 35)
    Phrase match "hilton munich airport" (boost 30)
    75% word match (boost 25)
    Clean query "hilton munich" with fuzziness (boost 12)
    Multi-language (boost 8)
    
    If typo detected (e.g., "mariot"):
      Corrected query "marriott munich airport" (boost 32)
      Corrected phrase match (boost 28)
      Corrected clean "marriott munich" (boost 18)
  ]

Result: Hotels with "airport" in name rank first (more words match)
        Actual airports still appear at position 2-3
```

### 5.4 Exact Name Query (buildExactNameQuery)

```
User: "Holiday Inn Kolkata Airport, an IHG Hotel, Kolkata, India"
      primaryName = "Holiday Inn Kolkata Airport"
      fullQuery = entire string

ES gets (NO type filter):
  dis_max: [
    Full string phrase match (boost 50)    ← matches indexed value exactly
    Primary name phrase match (boost 40)
    Primary name all-words (boost 25)
    Primary name fuzzy (boost 15)
    Multi-language primary name (boost 10)
  ]

Result: Exact document found, no Google needed
```

### 5.5 Multi-Word Query (buildMultiWordDisMaxQuery)

```
User: "grand hyatt mumbai"

ES gets:
  dis_max: [
    For each variation:
      Phrase match (boost 15) + airport boost
      All-words match (boost 10) + airport boost
      75% match + fuzziness (boost 10)
    Multi-language (boost 5) + airport boost
  ]

  Airport boost = 25 (airports rank higher when they match)

Result: Mixed results, airports prioritized when relevant
```

### 5.6 Single Word Search (handleSingleWordSearch)

```
User: "hilton"

Step 1: Search airports only
  → Any airport matches? (boost IATA 50, name 10, multi-lang 5)
  → YES: Keep airport results

Step 2: Fill remaining slots with hotels
  → Search hotels (name 10, multi-lang 5)

Result: Airports first (if any match), hotels fill rest
```

---

## 6. Query Variation Engine

Handles merged/concatenated words that users type:

```
User types: "losangelesairport"
    │
    ├── Dictionary lookup: "losangeles" → "los angeles" (known split)
    │
    ├── Algorithmic splitting: try every split point
    │   "los angelesairport", "losa ngelesairport", etc.
    │
    └── Result: ["losangelesairport", "los angeles", "los angelesairport", ...]
        (max 8 variations, searched in parallel via dis_max)
```

**Known city splits:**

```
losangeles → los angeles     hongkong → hong kong
newyork → new york           kualalumpur → kuala lumpur
sanfrancisco → san francisco abudhabi → abu dhabi
lasvegas → las vegas         newdelhi → new delhi
... (20+ entries)
```

---

## 7. Place Save Pipeline

When a user selects a Google result, it gets saved to ES so future searches find it locally.

### 7.1 Save Flow

```
User selects Google result
    │
    ▼
processExternalPlace() called with place data + search query
    │
    ▼
savePlaceToES() starts
    │
    ├── Validate: has placenameEN? has lat/lng? → reject if missing
    │
    ├── CHECK 1: In-memory cache
    │   Check by name (exact string match)
    │   Check by location (lat/lng rounded to 4 decimals ≈ 11m)
    │   → Cache hit? Return existing placeId. Skip save.
    │
    ├── CHECK 2: Elasticsearch duplicate check
    │   Check by placenameEN.keyword (exact match)
    │   Check by lat/lng range (±0.0001 ≈ 11m tolerance)
    │   → Duplicate found? Add to cache. Return existing placeId.
    │
    ├── Generate new placeId: "Drv_{timestamp}_{random}{counter}"
    │
    ├── Transform to ES document (fix coordinates, clean address)
    │
    ├── Save to ES via storage-adapter
    │
    ├── Add to in-memory cache
    │
    ├── Send backup data (analytics)
    │
    └── Send click tracking
```

### 7.2 In-Memory Cache

Two Maps running in the Bun process:

```
┌─────────────────────────────────────────────────────────────────┐
│  recentlySavedByName (Map)                                      │
│  Key: placenameEN string                                        │
│  Value: { placeId, timestamp }                                  │
│                                                                  │
│  "Hilton Munich Airport,Munich,Germany" → { placeId: "Drv_...", │
│                                             timestamp: 17702... }│
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  recentlySavedByLocation (Map)                                   │
│  Key: "lat.toFixed(4),lng.toFixed(4)" (e.g., "48.3530,11.7860") │
│  Value: { placeId, placenameEN, timestamp }                      │
└─────────────────────────────────────────────────────────────────┘
```

**Cache config:**

```
MAX_SIZE:           15,000 entries per map (~8-10MB RAM total)
TTL:                105 minutes (6,300,000 ms)
CLEANUP_INTERVAL:   Every 5 minutes
Eviction:           FIFO when full (oldest entry removed)
TTL refresh:        On cache hit, timestamp resets (active entries live longer)
```

**Why cache exists:** When a user selects a Google result and we save it, other users might search for the same thing seconds later. The cache prevents duplicate ES writes and speeds up the dedup check.

---

## 8. Key Helper Functions

### 8.1 isRelevantAirportMatch (decision-engine.js)

Checks if a query actually refers to an airport result, or if the airport just happens to match some words.

```
"grand hyatt" → top result: "Grand Junction Regional Airport"
    Is this relevant? Check:
    - "grand" matches "grand" ✓
    - "hyatt" matches nothing in airport name ✗
    - 1/2 = 50% → borderline (threshold is 50%)
    
    Includes typo tolerance: "hethrow" vs "heathrow" → 75%+ similarity → match
```

### 8.2 isMeaningfulMatch (decision-engine.js)

Filters out garbage ES results in Step 2 of hotel flow.

```
Query: "grand hotel paris"
Result: "The Grand Paris Hotel"
    - "grand" matches "grand" (100% similarity) ✓
    - "hotel" matches "hotel" (100%) ✓
    - "paris" matches "paris" (100%) ✓
    - 3/3 = 100% ≥ 80% threshold → meaningful ✓

Query: "grand hotel paris"
Result: "Paris Las Vegas Hotel"
    - "grand" → no good match ✗
    - "hotel" matches "hotel" ✓
    - "paris" matches "paris" ✓
    - 2/3 = 67% < 80% → NOT meaningful ✗
```

### 8.3 cleanHotelQuery (decision-engine.js)

Removes filler words so we can retry with a cleaner query.

```
"hotel mumbai airport inn" → remove "hotel", "inn" → "mumbai airport"

Only returns cleaned version if ≥ 2 words remain.
"hotel mumbai" → remove "hotel" → "mumbai" (only 1 word) → keep original
```

---

## 9. File Structure

```
Places-Search/
├── Routes/
│   └── search-routes.js          ← HTTP endpoints (GET /search, POST /select)
│
├── Controller/
│   └── search-controller.js      ← Request handling, validation, response formatting
│
├── Logic/
│   ├── search.js                 ← Query type detection + ES query builders
│   │                                (detectQueryType, all build*Query functions)
│   │
│   ├── decision-engine.js        ← Smart search orchestration
│   │                                (smartSearch, hotel 3-step flow, Google decision)
│   │
│   └── analytics-service.js      ← Click tracking + backup data
│
├── Client/
│   ├── es-client.js              ← ES cluster manager (primary + replica failover)
│   └── google-service.js         ← Google Places API wrapper (googleFallback)
│
├── Data-Save/
│   ├── place-service.js          ← Save pipeline (dedup, cache, transform, save)
│   └── storage-adapter.js        ← Low-level ES write operations
│
└── Utils/
    └── response-formatter.js     ← Format ES/Google responses for API output
```

---

## 10. Request Lifecycle (End to End)

```
1. User types "hilton munich airport" in the app search box
       │
2. App sends: GET /api/v1/search?q=hilton+munich+airport&limit=5
       │
3. search-controller.js receives request, validates params
       │
4. Calls smartSearch("hilton munich airport", 5) in decision-engine.js
       │
5. detectQueryType → "hotel_near_airport" (has "airport" + "hilton" brand)
       │
6. Not an airport-only query → run ES advanced search
       │
7. search.js builds hotel_near_airport query:
   • All-words "hilton munich airport" (boost 35)
   • Phrase match (boost 30)
   • Clean "hilton munich" fuzzy (boost 12)
   → Sends to ES cluster manager
       │
8. ES cluster manager tries primary server (5.9.12.217)
   If fails → automatic failover to replica (144.76.166.214)
       │
9. ES returns scored results:
   #1 "Hilton Munich Airport,Munich,Germany" (hotel) — score 22
   #2 "Munich Airport,Munich,Germany" (airport) — score 15
   #3 "Hilton Munich City,Munich,Germany" (hotel) — score 12
       │
10. Back in decision-engine: topScore = 22 ≥ 10 → STRONG
       │
11. Return ES results. No Google call. Response time: ~15ms
       │
12. User sees dropdown:
    ┌──────────────────────────────────────┐
    │ 🏨 Hilton Munich Airport, Munich     │  ← hotel (what user wanted)
    │ ✈️  Munich Airport, Munich            │  ← airport (in case)
    │ 🏨 Hilton Munich City, Munich        │  ← related hotel
    └──────────────────────────────────────┘
       │
13. User selects "Hilton Munich Airport"
       │
14. App sends: POST /api/v1/select { placeData: {...}, searchQuery: "..." }
       │
15. processExternalPlace checks: already has placeId "Drv_..."
    → Not from Google → skip save
    → Send analytics (click tracking)
       │
16. App uses lat/lng for booking: { lat: 48.353, lng: 11.786 }
```

---

## 11. When Google Gets Called (and When It Doesn't)

```
NEVER calls Google:
  ✗ Any airport query (iata, iata_airport, name_airport)
  ✗ Airport found as relevant match in general search
  ✗ Strict ES score ≥ 10 (or ≥ 5 with single result)
  ✗ Advanced ES score > threshold with meaningful matches
  ✗ Exact name query with score ≥ 5

ALWAYS calls Google:
  ✓ Zero meaningful ES results for hotel query
  ✓ Advanced ES score ≤ 7 (too weak to trust)

SOMETIMES calls Google (merge):
  ~ Advanced ES score 8-9 (medium confidence)
  ~ Google results placed FIRST, ES fills remaining slots
```

---

## 12. Important Implementation Notes

### Score Field Fix
`formatResults` in search.js maps `hit._score` to `score` on each result. Without this, the decision engine can't evaluate ES quality and everything falls to Google.

### Autocomplete Analyzer
ES uses edge n-gram analyzer on placename fields. "Heathrow" is indexed as tokens: `["h", "he", "hea", "heat", ...]`. This enables instant autocomplete as user types each character.

### Cluster Failover
ES client has automatic failover. If primary server doesn't respond, requests go to replica. This is transparent to the search logic.

### Cache TTL Refresh
When a cache entry is accessed (hit), its timestamp resets. Frequently accessed places stay in cache longer than the base TTL. Rarely accessed entries expire naturally.

### PlaceId Formats
- `Drv_xxxxx` — our internal data (pre-loaded or saved from Google)
- `ChIJxxxxx` — raw Google Place ID (not yet saved)
- User sees the same results regardless of prefix
