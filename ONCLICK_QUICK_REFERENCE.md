# onClick Feature - Quick Reference Guide

## What is onClick?

**onclick** = When you **click** a link in WhatsApp/Gmail/Instagram/SMS, ZeroThreat scans it BEFORE opening

---

## Visual Summary

```
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃  STEP 1: USER CLICKS LINK IN APP   ┃
┃  Example: user clicks gooogle.com  ┃
┃  in WhatsApp message               ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                  ↓
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃  STEP 2: ZEROTHREAT INTERCEPTS     ┃
┃  SafeBrowserActivity handles it    ┃
┃  Normalizes: gooogle.com →         ┃
┃  https://gooogle.com               ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                  ↓
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃  STEP 3: QUICK CHECKS               ┃
┃  • Is it blocked? NO                ┃
┃  • Is smart mode on? YES            ┃
┃  → Continue to scanning             ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                  ↓
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃  STEP 4: DNS CHECK                  ┃
┃  Does gooogle.com exist on web?     ┃
┃  Answer: NO ❌                       ┃
┃  (only google.com exists)           ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                  ↓
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃  STEP 5: PHISHING ANALYSIS          ┃
┃  • Check whitelist? NO              ┃
┃  • Check similarity? YES            ┃
┃    gooogle vs google = 95% match    ┃
┃  • Check phishing DB? No            ┃
┃  • Final score: 65% Suspicious      ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                  ↓
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃  STEP 6: SHOW DIALOG                ┃
┃  ⚠️ THREAT DETECTED                 ┃
┃  gooogle.com                        ┃
┃  65% Suspicious                     ┃
┃                                     ┃
┃  [Continue] [Block] [Exit]          ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
                  ↓
        ┌─────────┼─────────┐
        ▼         ▼         ▼
    [CONTINUE] [BLOCK]  [EXIT]
        │         │        │
        ▼         ▼        ▼
      Pick    Add to    Close
      Browser Database  App
        │         │        │
        ▼         ▼        │
      Open    Show msg    │
      in      "Blocked"   │
      Browser   Close     │
                          ▼
                      (Nothing happens)
```

---

## The 4 Main Actions

### 1. **CONTINUE** ▶️ 
```
User clicks "Continue"
         ↓
Which browser do you want?
         ↓
☑ Chrome
☑ Firefox
☑ Safari
☑ Opera
☑ Edge
         ↓
User picks "Chrome"
         ↓
Link opens in Chrome
```

### 2. **BLOCK** 🚫
```
User clicks "Block"
         ↓
URL saved to database
         ↓
App shows: "Link blocked"
         ↓
App closes
         ↓
NEXT TIME user clicks same URL:
  → Immediately shows "This URL is blocked"
  → No scanning needed (faster!)
```

### 3. **EXIT** ❌
```
User clicks "Exit"
         ↓
Link does NOT open
         ↓
App closes
         ↓
That's it - nothing more happens
```

### 4. **DNS FAILURE Dialog**
```
If domain doesn't exist (gooogle.com ❌):

⚠️ Domain Not Found
gooogle.com

This domain does not exist or cannot be resolved.
It may be a typo or phishing attempt.

[Continue Anyway] [Block] [Exit]
```

---

## Key Differences

| Scenario | Action | Result |
|----------|--------|--------|
| **SAFE URL** (google.com) | Show "OK" button | ✅ Can open normally |
| **SUSPICIOUS URL** (gooogle.com) | Show 3 buttons | ⚠️ Warn user, let them decide |
| **PHISHING URL** (fake-paypal.com) | Show 3 buttons | 🚨 Strong warning |
| **BLOCKED URL** (in database) | Instant block | 🔒 Cannot open |
| **NO DOMAIN** (invalid URL) | Open directly | 📱 System default |
| **SMART MODE OFF** | Skip scanning | ⏭️ Open directly |

---

## Database Storage (BLOCKED_URLS Table)

```
When user clicks "Block", this gets saved:

Row Example:
┌──────────┬──────────────────┬────────────┬──────────┬───────┬─────────────────┬──────────┐
│ id       │ url              │ domain     │ result   │ score │ source          │ blocked  │
├──────────┼──────────────────┼────────────┼──────────┼───────┼─────────────────┼──────────┤
│ 1        │ https://         │ gooogle    │ SUSP     │ 65    │ com.whatsapp    │ 2024-03  │
│          │ gooogle.com      │ .com       │ ICIOUS   │       │                 │ -03      │
└──────────┴──────────────────┴────────────┴──────────┴───────┴─────────────────┴──────────┘

Next click on gooogle.com:
  → Database check: Found!
  → Show "This URL is blocked by ZeroThreat"
  → Don't scan again (FASTER)
```

---

## The 3 Possible Results

### ✅ SAFE
```
Conditions:
• Domain exists
• High similarity to whitelist
• NOT in phishing database
• Low dangerous pattern matches

Show: "Scan Complete | [your domain] | 100% Safe | [OK] [Block] [Exit]"

User clicks OK:
→ Browser choice dialog appears
→ User picks browser
→ Link opens
```

### ⚠️ SUSPICIOUS
```
Conditions:
• Domain exists but has problems, OR
• Moderate similarity to real sites (typosquatting), OR
• 30-70% suspicious pattern match

Show: "Threat Detected | [your domain] | 65% Suspicious | [Continue] [Block] [Exit]"

User can:
• Continue → Pick browser → Open
• Block → Add to database → Block
• Exit → Close app
```

### 🚨 PHISHING
```
Conditions:
• Domain is in known phishing database, OR
• 70%+ dangerous pattern match, OR
• Multiple red flags detected

Show: "Phishing Alert | [your domain] | 95% Phishing | [Continue] [Block] [Exit]"

Same options as SUSPICIOUS but with stronger warning
```

---

## Real-World Examples

### Example 1: Legitimate Site
```
User clicks: gmail.com (in WhatsApp)

Scan Result:
✅ SAFE (100% Safe)

Dialog:
"Scan Complete
gmail.com
100% Safe

[OK] [Block] [Exit]"

User clicks OK → Browser choice → Opens Gmail
```

### Example 2: Typosquatting
```
User clicks: gmial.com (in Gmail forwarded link)

Scan Result:
⚠️ SUSPICIOUS (68% Suspicious)
Reason: Similarity to gmail.com, domain exists but not in whitelist

Dialog:
"Threat Detected
gmial.com
68% Suspicious
Similar domain detected (typosquatting)

[Continue] [Block] [Exit]"

Options:
• Continue → Browser choice → Opens in browser
• Block → Saves to database → Shows "Blocked"
• Exit → Closes app
```

### Example 3: Known Phishing
```
User clicks: fakepaypa1.com (in Instagram DM)

Scan Result:
🚨 PHISHING (92% Phishing)
Reason: In known phishing database

Dialog:
"Phishing Alert
fakepaypa1.com
92% Phishing
Known phishing site

[Continue] [Block] [Exit]"

System recommends: Click BLOCK
```

### Example 4: Non-Existent Domain
```
User clicks: gooogle.com (in SMS)

Scan Result:
❌ SUSPICIOUS (Non-existent domain)
Reason: DNS check failed - domain doesn't exist

Dialog:
"Domain Not Found
gooogle.com
This domain does not exist or cannot be resolved.
It may be a typo or phishing attempt.

[Continue Anyway] [Block] [Exit]"

User should: Click BLOCK or EXIT
```

---

## How Browser Selection Works

```
After user clicks "Continue":

App detects all browsers on phone:
  1. Get Android Intent for opening URLs
  2. Query PackageManager
  3. List all apps that can open links
  4. Filter out our own app
  5. Get browser names/icons
  6. Show in dialog

Available Browsers Found:
┌────────────────────────────────────┐
│ Select Browser                     │
│                                    │
│ □ Google Chrome                    │
│ □ Firefox                          │
│ □ Safari                           │
│ □ Microsoft Edge                   │
│ □ Opera                            │
│ □ Samsung Internet                 │
│                                    │
│ [Cancel]                           │
└────────────────────────────────────┘

User taps "Chrome":
  → Intent sent to Chrome
  → Chrome opens with URL
  → SafeBrowserActivity closes
  → Browser takes over
```

---

## What Happens Behind the Scenes

### Files Involved:
```
SafeBrowserActivity.kt (MAIN FILE)
  ├─ onCreate() - Entry point
  ├─ handleUrl() - Main logic
  ├─ showThreatDialog() - Show warning
  ├─ showSafeBrowserChoiceDialog() - Show safe dialog
  ├─ showBrowserChoiceDialog() - Ask which browser
  ├─ blockUrlAndFinish() - Save to database
  ├─ showDnsFailureDialog() - Non-existent domain
  ├─ isBlockedUrl() - Check database
  ├─ getAvailableBrowsers() - Find browsers
  └─ launchInSelectedBrowser() - Open in browser

PhishingDetector.kt
  └─ analyzeDetailed() - Scan the URL

DnsChecker.kt
  └─ checkUrlExists() - DNS lookup

UrlRepository.kt
  └─ blockUrl() - Save to database
```

### Key Classes:
```
SafeBrowserActivity extends Activity
  • Handles URL clicks
  • Shows dialogs
  • Manages browser selection

PhishingResult Enum
  • SAFE (0-30% danger)
  • SUSPICIOUS (30-70% danger)
  • PHISHING (70%+ danger)

PhishingDetector.AnalysisReport
  • result: PhishingResult
  • score: Int (0-100)
  • description: String
```

---

## Checklist: What's Needed for onClick to Work

✅ **Permissions:**
- `INTERNET` - For DNS checking
- `POST_NOTIFICATIONS` - For alert notifications
- `QUERY_ALL_PACKAGES` - For browser detection (API 30+)

✅ **AndroidManifest Registration:**
- SafeBrowserActivity with intent filters
- Accept `http://` and `https://` schemes
- Accept from WhatsApp, Gmail, Instagram, SMS, Telegram

✅ **Database:**
- BLOCKED_URLS table with columns:
  - id, url, domain, result, source, score, blocked_at, reason

✅ **Settings:**
- Smart Mode toggle (ON/OFF)
- Individual app monitoring toggles
- Browser preference setting

---

## Summary in 3 Sentences

1. **User clicks a link** in WhatsApp/Gmail/Instagram/SMS/Telegram
2. **App intercepts it**, checks if it's safe/suspicious/phishing using DNS + AI analysis
3. **Shows dialog** with options: Continue (pick browser), Block (save to DB), or Exit

That's onClick! 🎯

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Dialog not showing | Check if smart mode is ON in settings |
| Browser list empty | Check `QUERY_ALL_PACKAGES` permission |
| URL not blocking | Check database permission |
| DNS not working | Check `INTERNET` permission |
| No dialog after click | Check if smart mode is disabled |
| Link opens directly | Smart mode might be OFF |

---

Created: March 3, 2026

