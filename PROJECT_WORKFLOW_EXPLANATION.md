# ZeroThreat Core - Complete Workflow Explanation

## 🎯 Project Overview

**ZeroThreat** is an **Android phishing detection app** that intercepts URLs clicked in WhatsApp, Instagram, Gmail, SMS, and other apps. It scans URLs for phishing threats BEFORE opening them in a browser, protecting users from malicious links.

---

## 🔄 Complete Workflow - How the App Works

### **Phase 1: App Installation & Setup**

```
User Installs App
    ↓
MainActivity Launches
    ↓
Shows "Enable Link Protection" Dialog
    ↓
User Clicks "Enable Now"
    ↓
Requests BROWSER ROLE Permission
    ↓
User Grants Permission
    ↓
ZeroThreat becomes Default Browser
    ↓
App is Ready to Intercept Links ✅
```

**Key Components:**
- `MainActivity.kt` - Entry point, requests browser role
- `AppPreferences.kt` - Stores user settings
- `RoleManager` - Android system for browser role permission

---

### **Phase 2: URL Detection (2 Methods)**

#### **Method A: Notification Listener (Background Detection)**

```
User Receives Notification
(WhatsApp/Instagram/Gmail/Telegram/SMS)
    ↓
NotificationListener Service Detects Notification
    ↓
Extracts Text from Notification
    ↓
Uses Regex Pattern to Find URLs
    ↓
Normalizes URL (adds https://, removes www.)
    ↓
Checks if URL Already Processed (Cache - 5 sec)
    ↓
If New URL → Analyze It
    ↓
Shows Threat Notification (if suspicious/phishing)
```

**Key Components:**
- `NotificationListener.kt` - Background service monitoring notifications
- URL Pattern: `(?<!@)((https?://)?(www\.)?[\w-]+(\.[\w-]+)+(/[\w./?%&=-]*)?)`
- Cache: Prevents duplicate analysis within 5 seconds

#### **Method B: Click Handler (User Clicks URL)**

```
User Clicks URL in Any App
    ↓
Android System Checks Default Browser
    ↓
ZeroThreat is Default → Routes to SafeBrowserActivity
    ↓
SafeBrowserActivity Receives URL Intent
    ↓
Begins URL Analysis
```

**Key Components:**
- `SafeBrowserActivity.kt` - Intercepts URL clicks
- Intent Filter: `ACTION_VIEW` with `CATEGORY_BROWSABLE`

---

### **Phase 3: URL Analysis Pipeline** (The Core Logic)

When a URL is detected (from notification or click), it goes through this analysis:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        URL ANALYSIS PIPELINE                            │
└─────────────────────────────────────────────────────────────────────────┘

INPUT: URL (e.g., https://gooogle.com/login)
    ↓
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 1: DNS CHECK (NEW FEATURE)                                        │
│ - DnsChecker.checkUrlExists()                                          │
│ - Uses InetAddress.getByName() to resolve domain                       │
│ - Checks if domain exists                                              │
└─────────────────────────────────────────────────────────────────────────┘
    │
    ├─── Domain NOT EXISTS → SUSPICIOUS (75%)
    │         └─ Show "Domain Not Found" Dialog
    │             ├─ Continue Anyway
    │             ├─ Block
    │             └─ Exit
    │
    └─── Domain EXISTS → Continue to Step 2
            ↓
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 2: PARSE URL                                                      │
│ - Extract: scheme, host, path, query                                   │
│ - Normalize: lowercase, remove www                                     │
│ - Detect: IP addresses, user info, redirects                          │
└─────────────────────────────────────────────────────────────────────────┘
            ↓
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 3: CHECK BLACKLIST                                                │
│ - BlacklistManager.isExactBlacklisted()                                │
│ - Loads from: assets/blacklists/phishtank.csv                         │
│ - Exact domain/URL match                                               │
└─────────────────────────────────────────────────────────────────────────┘
    │
    ├─── BLACKLISTED → PHISHING (100%)
    │         └─ Show "Phishing Detected" Dialog
    │             ├─ Continue (risky)
    │             ├─ Block
    │             └─ Exit
    │
    └─── NOT BLACKLISTED → Continue to Step 4
            ↓
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 4: CHECK USER ALLOWLIST                                           │
│ - UserAllowlistManager.isAllowed()                                     │
│ - User's manually trusted domains                                      │
└─────────────────────────────────────────────────────────────────────────┘
    │
    ├─── ALLOWLISTED → SAFE (0%)
    │         └─ Show "Safe Link" Dialog
    │             ├─ Continue → Browser Picker
    │             └─ Exit
    │
    └─── NOT ALLOWLISTED → Continue to Step 5
            ↓
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 5: CHECK WHITELIST                                                │
│ - WhitelistManager.isWhitelisted()                                     │
│ - Loads from: assets/whitelists/top-1m.csv                            │
│ - OR uses hardcoded fallback (35+ brands)                             │
│ - Exact match = SAFE                                                   │
└─────────────────────────────────────────────────────────────────────────┘
    │
    ├─── WHITELISTED → SAFE (0%)
    │         └─ Show "Safe Link" Dialog
    │
    └─── NOT WHITELISTED → Continue to Step 6
            ↓
┌─────────────────────────────────────────────────────────────────────────┐
│ STEP 6: PHISHING DETECTION (Multi-Factor Analysis)                     │
│ - Calculate risk score (0-100 points)                                  │
│ - Check multiple signals                                               │
└─────────────────────────────────────────────────────────────────────────┘
    │
    ├─── Sub-Check 6A: Brand Similarity (Typosquatting)
    │    ├─ Compare domain vs hardcoded brands (google, facebook, etc.)
    │    ├─ Direct Levenshtein distance = 1 → +32 points
    │    │   Example: gooogle vs google = 1 → SUSPICIOUS
    │    ├─ Deduplicated distance ≤ 1 → +28 points
    │    └─ Jaro-Winkler ≥ 0.97 → +36 points
    │
    ├─── Sub-Check 6B: Whitelist Similarity (NEW FEATURE)
    │    ├─ Compare domain vs 1000+ whitelisted brands
    │    ├─ Direct distance = 1 → +35 points
    │    │   Example: githu vs github = 1 → SUSPICIOUS
    │    └─ Jaro-Winkler ≥ 0.98 → +34 points
    │
    ├─── Sub-Check 6C: Homograph Detection
    │    ├─ Check for Cyrillic/Greek lookalike characters
    │    │   Example: gοοgle (Greek omicron) vs google
    │    └─ If detected → +100 points (PHISHING)
    │
    ├─── Sub-Check 6D: Keyword Analysis
    │    ├─ Check for risky words: login, verify, password, etc.
    │    ├─ 1 keyword → +20 points
    │    ├─ 2+ keywords → +30 points
    │    └─ 4+ keywords → +40 points
    │
    ├─── Sub-Check 6E: Infrastructure Signals
    │    ├─ IP address instead of domain → +50 points
    │    ├─ Suspicious TLD (.tk, .ml, .xyz) → +15 points
    │    ├─ URL shortener (bit.ly, t.co) → +25 points
    │    ├─ Contains username info → +45 points
    │    └─ Redirect chain detected → +20 points
    │
    └─── Sub-Check 6F: Lexical Features
         ├─ URL length > threshold → points
         ├─ Too many dots → points
         ├─ Special characters density → points
         └─ Uses HTTP (not HTTPS) → points
            ↓
    ┌────────────────────────────────────────────┐
    │ Calculate Final Score (0-100)              │
    │ Count Detection Signals                    │
    └────────────────────────────────────────────┘
            ↓
    ┌────────────────────────────────────────────┐
    │ DECISION LOGIC:                            │
    │ - Score ≥ 80 + 2+ signals → PHISHING      │
    │ - Score ≥ 10 → SUSPICIOUS                 │
    │ - Score < 10 → SAFE                       │
    └────────────────────────────────────────────┘
            ↓
    Return AnalysisReport(result, score, description)

```

---

## 📊 Detection Examples

### Example 1: gooogle.com (Typosquatting)

```
Input: https://gooogle.com
    ↓
DNS Check: EXISTS ✓
    ↓
Parse: domain = "gooogle"
    ↓
Blacklist Check: NOT FOUND
    ↓
Whitelist Check: NOT FOUND (gooogle ≠ google)
    ↓
Phishing Detection:
    ├─ Brand Similarity: gooogle vs google
    │   └─ Levenshtein distance = 1 → +32 points ✅
    ├─ Whitelist Similarity: gooogle vs google
    │   └─ Levenshtein distance = 1 → +35 points ✅
    ├─ Final Score: MAX(32, 35) = 35 points
    └─ Decision: 35 ≥ 10 → SUSPICIOUS ✅

Result: SUSPICIOUS (35% unsafe)
Dialog: "⚠️ Threat Detected"
        "gooogle.com"
        "35% Suspicious"
        "Typo of whitelisted domain 'google'"
        [Continue] [Block] [Exit]
```

### Example 2: google.com (Legitimate)

```
Input: https://google.com
    ↓
DNS Check: EXISTS ✓
    ↓
Parse: domain = "google"
    ↓
Blacklist Check: NOT FOUND
    ↓
Whitelist Check: FOUND ✓ (exact match)
    ↓
Result: SAFE (0% unsafe)

Dialog: "Scan Complete"
        "google.com"
        "100% Safe"
        "This link appears to be safe"
        [Continue] [Exit]
```

### Example 3: safelink.com (Non-existent Domain)

```
Input: https://safelink.com
    ↓
DNS Check: FAILED (domain doesn't exist) ❌
    ↓
Result: SUSPICIOUS (75% unsafe)

Dialog: "⚠️ Domain Not Found"
        "safelink.com"
        "URL does not exist - DNS resolution failed"
        "This domain does not exist or cannot be resolved..."
        [Continue Anyway] [Block] [Exit]
```

### Example 4: test-phishing.com (Blacklisted)

```
Input: https://test-phishing.com
    ↓
DNS Check: EXISTS ✓
    ↓
Parse: domain = "test-phishing"
    ↓
Blacklist Check: FOUND ✅ (exact match)
    ↓
Result: PHISHING (100% unsafe)

Dialog: "⚠️ Threat Detected"
        "test-phishing.com"
        "100% Phishing Detected"
        "Known unsafe link"
        [Continue] [Block] [Exit]
```

---

## 🎨 User Interface Flow

### **Scenario: User Clicks URL in WhatsApp**

```
┌─────────────────────────────────────────────────────────────────┐
│ User in WhatsApp                                                │
│ Receives message: "Check this out: https://gooogle.com/offer"  │
│ User Taps Link                                                  │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ Android System: Which app handles URLs?                        │
│ Answer: ZeroThreat (default browser)                          │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ SafeBrowserActivity Receives Intent                            │
│ intent.dataString = "https://gooogle.com/offer"                │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ handleUrl() Method                                              │
│ 1. Normalize URL (ensure https://)                            │
│ 2. Extract domain: gooogle.com                                 │
│ 3. Check if URL is blocked                                     │
│ 4. Check if Smart Mode enabled                                 │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ DNS Check (DnsChecker.kt)                                      │
│ - Check if gooogle.com exists                                  │
│ - InetAddress.getByName("gooogle.com")                        │
│ - Result: EXISTS ✓                                             │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ Phishing Detection (PhishingDetector.kt)                       │
│                                                                 │
│ Step 1: Parse URL                                              │
│   └─ domain = gooogle.com                                      │
│                                                                 │
│ Step 2: Check Blacklist                                        │
│   └─ NOT in blacklist                                          │
│                                                                 │
│ Step 3: Check Allowlist/Whitelist                             │
│   └─ NOT exact match                                           │
│                                                                 │
│ Step 4: Similarity Analysis                                    │
│   ├─ Brand Check: gooogle vs google (distance=1) → +32 pts   │
│   ├─ Whitelist Check: gooogle vs google (distance=1) → +35 pts│
│   ├─ Keywords: none found                                      │
│   ├─ TLD Check: .com is normal                                │
│   └─ Final Score: 35 points                                    │
│                                                                 │
│ Step 5: Decision                                               │
│   └─ 35 ≥ 10 → SUSPICIOUS ✅                                   │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ Show Threat Dialog                                              │
│                                                                 │
│ Title: "⚠️ Threat Detected"                                    │
│ Message:                                                        │
│   gooogle.com                                                  │
│   35% Suspicious                                               │
│   Typo of whitelisted domain 'google'                         │
│                                                                 │
│ Buttons:                                                        │
│   [Continue] [Block] [Exit]                                   │
└──────────────────┬──────────────────────────────────────────────┘
                   │
        ┌──────────┼──────────┐
        │          │          │
        ▼          ▼          ▼
    Continue    Block      Exit
        │          │          │
        │          ▼          ▼
        │    Save to DB   Close App
        │    (blocked)
        │
        ▼
┌─────────────────────────────────────────────────────────────────┐
│ Show Browser Picker Dialog                                     │
│                                                                 │
│ Title: "Select Browser"                                        │
│ Message: "Which browser would you like to open this with?"    │
│                                                                 │
│ Options:                                                        │
│   ○ Chrome                                                     │
│   ○ Firefox                                                    │
│   ○ Samsung Internet                                           │
│   ○ Brave                                                      │
│   [Cancel]                                                     │
└──────────────────┬──────────────────────────────────────────────┘
                   │
                   ▼
          User Selects Browser
                   │
                   ▼
┌─────────────────────────────────────────────────────────────────┐
│ Launch URL in Selected Browser                                 │
│ - Opens gooogle.com in Chrome/Firefox/etc.                    │
│ - ZeroThreat closes                                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🧩 Key Components Breakdown

### **1. MainActivity.kt**
**Purpose:** App entry point, permission management

**Responsibilities:**
- Shows UI (ZeroThreatApp composable)
- Requests BROWSER ROLE permission on first launch
- Checks if permission is granted
- Shows setup instructions if needed

**Key Methods:**
- `maybeShowFirstLaunchLinkPrompt()` - Shows permission dialog
- `requestBrowserRoleOrSettings()` - Requests browser role
- `isBrowserRoleHeld()` - Checks if permission granted

---

### **2. SafeBrowserActivity.kt**
**Purpose:** Intercepts and analyzes clicked URLs

**Responsibilities:**
- Receives URL click intents
- Normalizes URLs (adds https://)
- Checks if URL is blocked
- Runs DNS check
- Runs phishing detection
- Shows result dialogs
- Opens URL in user's browser

**Key Methods:**
- `handleUrl()` - Main URL processing logic
- `showSafeBrowserChoiceDialog()` - Safe URL dialog
- `showThreatDialog()` - Threat detection dialog
- `showDnsFailureDialog()` - DNS failure dialog
- `showBrowserChoiceDialog()` - Browser picker
- `blockUrlAndFinish()` - Blocks URL and saves to DB

**Dialog Flow:**
```
SAFE URL → Scan Complete Dialog → Continue → Browser Picker
SUSPICIOUS → Threat Dialog → Continue/Block/Exit
PHISHING → Threat Dialog → Continue/Block/Exit
DNS FAILED → Domain Not Found → Continue Anyway/Block/Exit
```

---

### **3. NotificationListener.kt**
**Purpose:** Background monitoring of notifications for URLs

**Responsibilities:**
- Monitors notifications from WhatsApp/Instagram/Gmail/SMS
- Extracts text from notifications
- Finds URLs using regex pattern
- Runs DNS check on detected URLs
- Runs phishing detection
- Shows threat notifications

**Key Methods:**
- `onNotificationPosted()` - Called when notification arrives
- `extractText()` - Extracts text from notification bundle
- `normalizeUrlCandidate()` - Normalizes detected URLs
- `showThreatNotification()` - Shows threat alert notification

**Monitored Apps:**
- WhatsApp (`com.whatsapp`)
- Instagram (`com.instagram.android`)
- Gmail (`com.google.android.gm`)
- Telegram (`org.telegram.messenger`)
- SMS/Messages (`com.google.android.apps.messaging`, `com.android.mms`)

---

### **4. PhishingDetector.kt**
**Purpose:** Core phishing detection engine

**Responsibilities:**
- Analyzes URLs for phishing threats
- Calculates risk scores (0-100)
- Checks multiple detection signals
- Returns analysis report

**Detection Methods:**
- **Blacklist Matching** - Exact URL match
- **Brand Similarity** - Typosquatting detection (gooogle vs google)
- **Whitelist Similarity** - Checks against legitimate sites
- **Homograph Detection** - Unicode lookalike characters
- **Keyword Analysis** - Risky words (login, password, verify)
- **Infrastructure Checks** - IP addresses, suspicious TLDs, URL shorteners
- **Lexical Analysis** - URL length, special characters, structure

**Key Methods:**
- `analyze()` - Main entry point
- `analyzeDetailed()` - Returns full report with score
- `analyzeDetailedInternal()` - Core analysis logic
- `parseInput()` - URL parsing and normalization

**Scoring System:**
```
0-9 points    → SAFE
10-79 points  → SUSPICIOUS
80-100 points → PHISHING (if 2+ signals detected)
```

---

### **5. DnsChecker.kt** (NEW)
**Purpose:** Verify domain existence via DNS

**Responsibilities:**
- Resolves domain names to IP addresses
- Detects non-existent domains
- Returns existence status with score

**Key Methods:**
- `checkUrlExists()` - Performs DNS resolution
- `extractDomain()` - Extracts domain from URL

**How It Works:**
```kotlin
// Example: safelink.com
InetAddress.getByName("safelink.com")
    ├─ Success → Domain exists
    └─ UnknownHostException → Domain doesn't exist (75 points)
```

---

### **6. BlacklistManager.kt**
**Purpose:** Manages known phishing URLs

**Responsibilities:**
- Loads blacklist from `assets/blacklists/phishtank.csv`
- Checks URLs against blacklist
- Normalizes URLs for exact matching

**Key Methods:**
- `load()` - Loads blacklist CSV file
- `isExactBlacklisted()` - Checks if URL is blacklisted
- `normalizeForExactMatch()` - URL normalization

**Test Domain:**
- `test-phishing.com` - Hardcoded for testing

---

### **7. WhitelistManager.kt**
**Purpose:** Manages legitimate domains

**Responsibilities:**
- Loads whitelist from `assets/whitelists/top-1m.csv`
- Provides top brands for similarity checking
- Fallback to hardcoded brands if file missing

**Key Methods:**
- `load()` - Loads whitelist CSV file
- `isWhitelisted()` - Checks if domain is whitelisted
- `getTopBrands()` - Returns top N brands for comparison

**Fallback Brands (35+):**
google, youtube, gmail, facebook, instagram, whatsapp, amazon, paypal, apple, microsoft, netflix, twitter, github, stackoverflow, wikipedia, dropbox, linkedin, etc.

---

### **8. UserAllowlistManager.kt**
**Purpose:** User's manually trusted domains

**Responsibilities:**
- Stores domains user marked as safe
- Allows users to whitelist domains
- Persists across app sessions

---

### **9. UrlRepository.kt**
**Purpose:** Database operations for URLs

**Responsibilities:**
- Saves scanned URLs to database
- Saves blocked URLs
- Retrieves scan history
- Checks if URL is blocked

**Database Tables:**
- `scanned_urls` - History of all scanned URLs
- `blocked_urls` - URLs user blocked

---

## 🔐 Permission Flow

### **Required Permissions:**

1. **BROWSER ROLE** (Primary)
   - Requested via RoleManager
   - Makes ZeroThreat the default browser
   - Required to intercept URL clicks

2. **INTERNET**
   - For DNS resolution
   - For URL validation

3. **BIND_NOTIFICATION_LISTENER_SERVICE**
   - For monitoring notifications
   - User must enable in Settings

4. **POST_NOTIFICATIONS** (Android 13+)
   - For showing threat notifications

5. **QUERY_ALL_PACKAGES**
   - To detect source apps
   - To list available browsers

---

## 🎯 Complete User Journey

### **Journey 1: First Time User**

```
1. User installs ZeroThreat from Play Store
2. Opens app
3. Sees "Enable Link Protection" dialog
4. Clicks "Enable Now"
5. Android shows "Set as default browser?" dialog
6. User clicks "Set as default"
7. App shows: "✅ Link protection enabled!"
8. User enables notification listener in Settings
9. App is ready to protect ✅
```

### **Journey 2: WhatsApp Link Protection**

```
1. User receives WhatsApp message with suspicious link
2. NotificationListener detects URL in notification
3. Runs DNS + Phishing detection
4. If suspicious → Shows system notification
5. User sees: "⚠️ Suspicious Link - Domain might be unsafe"
6. User can click "ALLOW" to whitelist
7. If user clicks the link in WhatsApp:
   ├─ SafeBrowserActivity intercepts
   ├─ Shows threat dialog with score
   ├─ User chooses: Continue/Block/Exit
   └─ If Continue → Browser picker → Opens in browser
```

### **Journey 3: Direct URL Click**

```
1. User clicks URL anywhere (email, SMS, etc.)
2. Android routes to ZeroThreat (default browser)
3. SafeBrowserActivity receives URL
4. Runs analysis pipeline:
   ├─ DNS Check
   ├─ Blacklist Check
   ├─ Whitelist Check
   └─ Phishing Detection
5. Shows result dialog
6. User makes choice:
   ├─ Continue → Browser picker → Browser opens
   ├─ Block → Saved to blocked_urls table
   └─ Exit → URL not opened
```

---

## 📁 File Structure & Responsibilities

```
ZeroThreatCore/
├── MainActivity.kt
│   └─ Entry point, permission management, UI setup
│
├── browser/
│   ├── SafeBrowserActivity.kt
│   │   └─ URL interception, analysis, dialog flow
│   └── BrowserDefaults.kt
│       └─ Browser detection utilities
│
├── detector/
│   ├── PhishingDetector.kt
│   │   └─ Core phishing detection engine
│   ├── DnsChecker.kt (NEW)
│   │   └─ DNS resolution checking
│   ├── BlacklistManager.kt
│   │   └─ Known phishing URLs
│   ├── WhitelistManager.kt
│   │   └─ Legitimate domains (with fallback)
│   ├── UserAllowlistManager.kt
│   │   └─ User's trusted domains
│   ├── StringSimilarityUtils.kt
│   │   └─ Levenshtein, Jaro-Winkler algorithms
│   └── PhishingResult.kt
│       └─ Result enum (SAFE, SUSPICIOUS, PHISHING)
│
├── notifications/
│   ├── NotificationListener.kt
│   │   └─ Background notification monitoring
│   └── NotificationActionReceiver.kt
│       └─ Handles "ALLOW" button clicks
│
├── data/
│   ├── db/
│   │   ├── AppDatabase.kt
│   │   │   └─ Room database setup
│   │   ├── UrlDao.kt
│   │   │   └─ Database queries
│   │   └── UrlEntity.kt
│   │       └─ Database models
│   ├── repository/
│   │   └── UrlRepository.kt
│   │       └─ Database operations wrapper
│   └── AppPreferences.kt
│       └─ SharedPreferences wrapper
│
└── ui/
    ├── ZeroThreatApp.kt
    │   └─ Main Compose UI
    ├── SettingsScreen.kt
    │   └─ App settings
    ├── ScanScreen.kt
    │   └─ Manual URL scanning
    └── HistoryScreen.kt
        └─ Scan history viewer
```

---

## ⚙️ Technical Architecture

### **Architecture Pattern: MVVM + Repository**

```
┌────────────────────────────────────────────────────────────┐
│                      Presentation Layer                    │
│  MainActivity, SafeBrowserActivity, UI Screens            │
└────────────┬───────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────┐
│                      Business Logic Layer                  │
│  PhishingDetector, DnsChecker, Managers                   │
└────────────┬───────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────────┐
│                      Data Layer                            │
│  UrlRepository, AppPreferences, Room Database             │
└────────────────────────────────────────────────────────────┘
```

### **Threading Model:**

- **Main Thread:** UI operations, dialogs
- **IO Dispatcher:** DNS checks, database operations, file I/O
- **Background Service:** NotificationListener runs in separate process

### **Data Flow:**

```
User Action
    ↓
Activity/Service
    ↓
Detector (Business Logic)
    ↓
Repository (Data Access)
    ↓
Database/Preferences (Storage)
```

---

## 🔄 Complete End-to-End Example

### **Test URL: https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit**

```
Step 1: User clicks link in Gmail
    ↓
Step 2: SafeBrowserActivity receives:
    URL: "https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit"
    ↓
Step 3: DNS Check
    ├─ Extract domain: "docs.google.com"
    ├─ InetAddress.getByName("docs.google.com")
    ├─ Result: IP address returned → EXISTS ✓
    └─ Continue to phishing detection
    ↓
Step 4: Phishing Detection
    ├─ Parse URL
    │   ├─ domain = "docs.google.com"
    │   ├─ host = "docs.google.com"
    │   └─ path = "/spreadsheets/d/1aBcD_SheetID12345/edit"
    │
    ├─ Check Blacklist
    │   └─ NOT in blacklist ✓
    │
    ├─ Check Whitelist
    │   └─ Check if "docs.google.com" is whitelisted
    │   └─ Check if "google.com" is whitelisted → YES ✓
    │   └─ Result: SAFE (exact match)
    │
    └─ Return: SAFE (0 points)
    ↓
Step 5: Show Safe Dialog
    Title: "Scan Complete"
    Message: "docs.google.com"
             "100% Safe"
             "This link appears to be safe"
    Buttons: [Continue] [Exit]
    ↓
Step 6: User clicks "Continue"
    ↓
Step 7: Show Browser Picker
    Options: Chrome, Firefox, Samsung Internet, etc.
    ↓
Step 8: User selects Chrome
    ↓
Step 9: Open URL in Chrome
    Chrome launches and loads the Google Sheets link ✓
    ↓
Step 10: SafeBrowserActivity closes
```

**Result:** URL opens safely in Chrome after verification ✅

---

## 📊 Detection Scoring System

### **Point Accumulation:**

```
TYPOSQUATTING DETECTION:
├─ Direct distance = 1 (gooogle vs google)        → +32 points
├─ Duplicate pattern distance ≤ 1                 → +28 points
├─ Whitelist similarity distance = 1              → +35 points
├─ Jaro-Winkler ≥ 0.97                           → +36 points
├─ Jaro-Winkler ≥ 0.94                           → +20 points
└─ Substring contains brand                       → +14 points

DNS & INFRASTRUCTURE:
├─ Domain doesn't exist (DNS failed)              → +75 points
├─ IP address literal                             → +50 points
├─ Contains username info                         → +45 points
├─ Non-HTTPS scheme                               → varies
└─ Suspicious TLD (.tk, .ml, .xyz)               → +15 points

BEHAVIORAL SIGNALS:
├─ URL shortener (bit.ly, t.co)                  → +25 points
├─ Redirect chain detected                        → +20 points
├─ 1 risky keyword (login, verify)               → +20 points
├─ 2+ risky keywords                              → +30 points
└─ 4+ risky keywords                              → +40 points

CRITICAL SIGNALS:
├─ Homograph characters (Cyrillic/Greek)         → +100 points
└─ Exact blacklist match                          → 100 points (instant PHISHING)
```

### **Decision Thresholds:**

```
Score Range        | Detection Signals | Result
───────────────────┼───────────────────┼────────────────
80-100 + 2+ signals| Multiple threats  | PHISHING (100%)
10-79              | Any signal        | SUSPICIOUS (X%)
0-9                | None/weak         | SAFE (0%)
```

---

## 🗄️ Database Schema

### **scanned_urls Table:**

```
id               | INTEGER PRIMARY KEY AUTOINCREMENT
url              | TEXT (full URL)
domain           | TEXT (extracted domain)
result           | TEXT (SAFE/SUSPICIOUS/PHISHING)
timestamp        | INTEGER (Unix timestamp)
source           | TEXT (package name or "click_scan")
phishing_score   | INTEGER (0-100)
analysis_note    | TEXT (detection reason)
```

### **blocked_urls Table:**

```
id               | INTEGER PRIMARY KEY AUTOINCREMENT
url              | TEXT (normalized URL)
domain           | TEXT (extracted domain)
result           | TEXT (detection result)
timestamp        | INTEGER (when blocked)
source           | TEXT (where detected)
phishing_score   | INTEGER (score at detection)
analysis_note    | TEXT (why blocked)
```

---

## 🎬 Real-World Scenarios

### **Scenario 1: Phishing Attack**

```
Attacker sends WhatsApp message:
"Your PayPal account has been suspended! Click here: http://paypa1.com/verify"

ZeroThreat Protection:
1. NotificationListener detects URL in WhatsApp notification
2. DNS Check: paypa1.com → EXISTS (attacker registered it)
3. Phishing Detection:
   ├─ NOT in blacklist (new phishing site)
   ├─ Brand similarity: paypa1 vs paypal
   │   └─ Distance = 1 (1 replaced with l) → +32 points
   ├─ Contains keyword: "verify" → +20 points
   ├─ Uses HTTP (not HTTPS) → +15 points
   └─ Total: 67 points → SUSPICIOUS
4. Shows notification: "⚠️ Suspicious Link"
5. If user clicks:
   └─ Shows threat dialog with warning
   └─ User can Block or Exit ✅

Result: User protected from phishing attack!
```

### **Scenario 2: Legitimate Google Link**

```
Friend sends Gmail email:
"Check out this document: https://docs.google.com/document/d/..."

ZeroThreat Protection:
1. NotificationListener detects URL in Gmail notification
2. DNS Check: docs.google.com → EXISTS ✓
3. Phishing Detection:
   ├─ NOT in blacklist
   ├─ Whitelist check: google.com → EXACT MATCH ✓
   └─ Result: SAFE (0 points)
4. No notification shown (safe link)
5. If user clicks:
   └─ Shows "100% Safe" dialog
   └─ Opens in browser ✅

Result: Legitimate link opens smoothly!
```

### **Scenario 3: Non-existent Domain**

```
Scammer sends SMS:
"Win prize at: https://claim-prize-now.xyz"

ZeroThreat Protection:
1. NotificationListener detects URL
2. DNS Check: claim-prize-now.xyz → DOESN'T EXIST ❌
3. Result: SUSPICIOUS (75 points from DNS failure)
4. Shows notification: "⚠️ Suspicious Link - Non-existent domain"
5. If user clicks:
   └─ Shows "Domain Not Found" dialog
   └─ User can Block or Exit ✅

Result: User warned about non-existent domain!
```

---

## 🛡️ Security Features

### **Multi-Layer Protection:**

```
Layer 1: DNS Verification
    └─ Blocks non-existent domains

Layer 2: Blacklist Check
    └─ Blocks known phishing URLs

Layer 3: Whitelist Check
    └─ Allows verified legitimate sites

Layer 4: Typosquatting Detection
    └─ Catches gooogle.com, netflixx.com, etc.

Layer 5: Behavioral Analysis
    └─ Keywords, redirects, infrastructure

Layer 6: User Control
    └─ Manual blocking and allowing
```

### **Smart Features:**

✅ **Caching** - Prevents duplicate analysis (5-second window)
✅ **Source Tracking** - Knows where URL came from (WhatsApp, Gmail, etc.)
✅ **History Logging** - Saves all scans for review
✅ **User Allowlist** - Users can trust specific domains
✅ **Block Management** - Blocked URLs saved to database
✅ **Browser Selection** - User chooses browser after scan

---

## 🧪 Testing the Workflow

### **Method 1: Test via ADB (Terminal)**

```bash
# Test URL click interception
adb shell am start -W -a android.intent.action.VIEW \
  -d "https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit"

# What happens:
# 1. Android sends URL to ZeroThreat
# 2. SafeBrowserActivity receives it
# 3. Runs DNS + phishing detection
# 4. Shows dialog on device
# 5. Check logcat for logs
```

### **Method 2: Monitor Detection Logs**

```bash
# Watch all detection activity
adb logcat -s DnsChecker PhishingDetector CLICK_SCAN NOTIF_TRACE WhitelistManager

# Watch specific component
adb logcat -s DnsChecker:*
adb logcat -s PhishingDetector:*
```

### **Method 3: Test in Real Apps**

1. Send yourself a WhatsApp message with URL
2. Click the URL
3. Watch ZeroThreat intercept and analyze
4. See the detection dialog

---

## 🔍 Debugging & Troubleshooting

### **Check if Browser Role is Granted:**

```bash
adb shell dumpsys role | grep -A 5 "ROLE_BROWSER"
# Should show: com.zerothreat.core
```

### **Check if Notification Listener is Enabled:**

```bash
adb shell settings get secure enabled_notification_listeners
# Should include: com.zerothreat.core
```

### **Test DNS Resolution:**

```bash
adb logcat -s DnsChecker:*
# Then click a URL and watch logs
```

### **Test Phishing Detection:**

```bash
adb logcat -s PhishingDetector:*
# Watch scoring and decision logic
```

---

## 📝 Summary

**ZeroThreat** is a **phishing protection app** that:

1. **Intercepts** URLs clicked in any app (acts as default browser)
2. **Monitors** notifications for suspicious links (background service)
3. **Analyzes** URLs using multi-factor detection:
   - DNS resolution (domain exists?)
   - Blacklist matching (known phishing?)
   - Typosquatting detection (gooogle vs google?)
   - Whitelist similarity (githu vs github?)
   - Behavioral analysis (keywords, redirects, etc.)
4. **Protects** users by showing threat warnings
5. **Allows** users to proceed, block, or exit
6. **Opens** URLs in user's preferred browser if approved

**Result:** Users are protected from phishing attacks while still accessing legitimate websites smoothly!

---

## 🎯 Key Workflow Principles

✅ **Intercept BEFORE opening** - URLs analyzed before browser opens
✅ **Multi-layer detection** - DNS + Blacklist + Whitelist + Similarity
✅ **User choice** - Users can proceed if they trust the link
✅ **Smart caching** - Prevents duplicate analysis
✅ **Source tracking** - Knows where URL came from
✅ **Database logging** - All scans saved for history
✅ **Browser agnostic** - Works with any browser (Chrome, Firefox, etc.)

**Overall: ZeroThreat acts as a security gateway between users and potentially malicious URLs!** 🛡️

