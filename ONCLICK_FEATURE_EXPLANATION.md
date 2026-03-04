# onClick Feature - Simple Explanation

## What is the onClick Feature?

The **onClick feature** detects and scans URLs **when you click on a link** in apps like WhatsApp, Instagram, Gmail, SMS/Messages, and Telegram. Before opening the link in a browser, your app automatically checks if it's safe, suspicious, or phishing.

---

## How It Works - Step by Step

### **Step 1: Link Click Detection**
```
User clicks a link in WhatsApp/Gmail/Instagram/SMS
        ↓
Android OS intercepts the click
        ↓
SafeBrowserActivity gets triggered
```

**Why?** Your app is registered as a "browser opener" in Android, so whenever a user clicks a link in those apps, your app gets a chance to handle it first.

---

### **Step 2: URL Extraction & Normalization**
```
Raw URL received: "http://gooogle.com" or "gooogle.com"
        ↓
Normalize it: Convert to "https://gooogle.com" 
Remove www if present: "https://gooogle.com"
Extract domain: "gooogle.com"
```

**Why?** Different sources send URLs in different formats. Normalization ensures consistency.

---

### **Step 3: Check if URL is Already Blocked**
```
Is this URL in the "BLOCKED URLs" database?
        ↓
YES → Show "This URL is blocked" toast message → Exit
NO  → Continue to scanning
```

**Why?** If the user previously blocked this URL, we don't want to scan it again.

---

### **Step 4: DNS Check (Does the Domain Exist?)**
```
Does "gooogle.com" domain actually exist on the internet?
        ↓
NO (Domain doesn't exist) → Mark as SUSPICIOUS
YES (Domain exists) → Continue to phishing analysis
```

**Example:**
- `google.com` ✅ Exists → Continue analysis
- `gooogle.com` ❌ Doesn't exist → Mark as Suspicious (likely typo/fake)

---

### **Step 5: Phishing Detection Analysis**
```
Scan the URL using multiple checks:

1. Check Whitelist Database
   - Is "gooogle.com" in the whitelist of known safe sites? NO

2. Check Phishing Patterns
   - Domain name similarity check (Jaro-Winkler algorithm)
   - Compare "gooogle.com" vs "google.com"
   - If similarity < 90%, mark as SUSPICIOUS
   - Typosquatting patterns (extra letters, swapped letters)

3. Check Known Phishing Database
   - Is this URL in a phishing database? NO

4. Calculate Score
   - If matches = 0 → SAFE (0-30% dangerous)
   - If matches = 1-2 → SUSPICIOUS (30-70% dangerous)
   - If matches = 3+ → PHISHING (70%+ dangerous)
```

---

### **Step 6: Show Result Dialog**

Based on the analysis result:

#### **Result = SAFE** ✅
```
Dialog shows:
"Scan Complete
 gooogle.com
 100% Safe
 
 This link appears to be safe."

Buttons:
[Continue] [Block] [Exit]

- Continue → Show browser choice dialog
- Block → Block this URL (add to database)
- Exit → Close without opening
```

#### **Result = SUSPICIOUS** ⚠️
```
Dialog shows:
"⚠️ Threat Detected
 gooogle.com
 
 65% Suspicious
 
 This domain may not exist or has suspicious patterns"

Buttons:
[Continue] [Block] [Exit]

- Continue → Show browser choice dialog (with warning)
- Block → Block this URL (add to database)
- Exit → Close without opening
```

#### **Result = PHISHING** 🚨
```
Dialog shows:
"⚠️ PHISHING ALERT
 gooogle.com
 
 85% Phishing
 
 This URL matches known phishing patterns"

Buttons:
[Continue] [Block] [Exit]

- Continue → Show browser choice dialog
- Block → Block this URL (add to database)
- Exit → Close without opening
```

---

### **Step 7: Browser Selection**

If user clicks **"Continue"**, the app asks:

```
"Select Browser"

Which browser would you like to open this link with?

□ Chrome
□ Firefox
□ Safari
□ Other browsers...
```

The app scans your phone for available browsers and shows them as options.

---

### **Step 8: Open the Link**

```
User selects "Chrome"
        ↓
App launches Chrome with the URL
        ↓
Chrome opens: https://gooogle.com
```

---

### **Step 9: Block & Save to Database**

If user clicks **"Block"**:

```
URL is added to BLOCKED_URLS database:
- url: "https://gooogle.com"
- domain: "gooogle.com"
- result: "SUSPICIOUS" or "PHISHING"
- blockedAt: [timestamp]
- source: "click_scan" or app name (WhatsApp, Gmail, etc.)
- score: 65 (percentage dangerous)
- reason: "Typosquatting detected" or "Domain doesn't exist"
```

Next time this URL is clicked:
- App immediately shows "This URL is blocked"
- Doesn't perform scan again
- Saves time and processing

---

## Visual Flow Diagram

```
┌─────────────────────────────────────────────┐
│ User clicks link in WhatsApp/Gmail/SMS      │
└────────────────┬────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────┐
│ SafeBrowserActivity gets triggered          │
└────────────────┬────────────────────────────┘
                 │
        ┌────────┴────────┐
        ▼                 ▼
   Is URL        Is URL already
   valid?        blocked?
   │ YES         │ YES
   ▼             ▼
   ✓        Show "Blocked" → EXIT
              │
              ▼ NO
            Continue
              │
        ┌─────┴──────┐
        ▼            ▼
   DNS Check    If exists
   domain?      continue
   │ EXISTS     │ NOT EXISTS
   ▼            ▼ 
   ✓        Mark SUSPICIOUS
   │        Show dialog
   ▼
Phishing Analysis
├─ Whitelist check
├─ Similarity check
├─ Pattern check
└─ Score calculation
   │
   ▼
┌──────────────────┬─────────────────┬──────────────┐
│      SAFE        │   SUSPICIOUS    │   PHISHING   │
│   (0-30%)        │   (30-70%)      │   (70%+)     │
└────────┬─────────┴────────┬────────┴──────┬───────┘
         │                  │               │
         ▼                  ▼               ▼
    Show Dialog        Show Dialog      Show Dialog
    with options       with options     with options
    │ Continue         │ Continue       │ Continue
    │ Block            │ Block          │ Block
    │ Exit             │ Exit           │ Exit
    │                  │               │
    └──────┬───────────┴───────────────┘
           │
    ┌──────▼──────────────┐
    │ User selects action │
    └──────┬──────────────┘
           │
    ┌──────┼──────────────┬───────────┐
    │      │              │           │
    ▼      ▼              ▼           ▼
 Continue Block         Exit      (auto-exit)
    │      │              │
    ▼      ▼              │
 Browser   Add to DB      │
 Choose    & Close        │
    │      │              │
    ▼      ▼              │
 Open in Browser (if chosen)
```

---

## Example: What Happens When You Click "gooogle.com" in WhatsApp

### **Timeline:**

1. **WhatsApp**: You click "gooogle.com" link
2. **Android OS**: "Who should open this?"
3. **Your App**: "I'll handle it!"
4. **Your App**: 
   - Normalizes → `https://gooogle.com`
   - Checks DNS → ❌ Domain doesn't exist
   - Analyzes → Typo/Phishing pattern detected
   - Score → 65% Suspicious
5. **Your App Shows Dialog**:
   ```
   ⚠️ Threat Detected
   gooogle.com
   
   65% Suspicious
   Possible typosquatting (did you mean google.com?)
   
   [Continue] [Block] [Exit]
   ```
6. **User Clicks "Block"**:
   - URL added to blocked list
   - Toast: "Link blocked"
   - App closes
7. **Next Time User Clicks Same Link**:
   - Immediately shows "This URL is blocked"
   - No re-scanning needed

---

## Key Differences: Notification Listener vs. Click Listener

| Feature | Notification Listener | Click Listener (onClick) |
|---------|----------------------|-------------------------|
| **Triggered by** | Links appearing in notifications | User clicking a link |
| **Source** | WhatsApp, Gmail, Telegram, etc. notifications | Any app with a link |
| **User action** | Passive (just reading) | Active (clicking) |
| **Dialog shown** | Yes, blocks until user responds | Yes, blocks until user responds |
| **Browser choice** | Only if user clicks "Allow" | If user clicks "Continue" |
| **Block option** | Limited (only "Allow" button) | Full block option |
| **Database** | Saves analysis result | Saves if user clicks "Block" |

---

## Simple Summary

**onClick = "When user clicks a link, scan it first, show the result, then let them choose what to do"**

1. Click link → Scan it → Show result (Safe/Suspicious/Phishing)
2. Choose action → Continue (pick browser) → Block → Exit
3. If Continue → Browser options → Open in selected browser
4. If Block → Save to database → Don't open → Show blocked message
5. If Exit → Just close without doing anything

That's it! 🎯

