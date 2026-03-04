# 🛡️ ZeroThreat Link Protection - Setup & Testing Guide

## ✅ Implementation Complete

Your app is now ready to intercept and scan URLs from WhatsApp, Instagram, Gmail, and SMS before they open in a browser!

---

## 📋 Required Permissions

### 1. **Browser Role (CRITICAL)**
Your app MUST be set as the default browser for link interception to work.

**What it does:**
- Allows your app to intercept http/https links before they open
- Required by Android for any app that wants to handle web links

**Status:** ✅ Implemented with automatic request on first launch

### 2. **Internet Permission**
**Status:** ✅ Already added to AndroidManifest.xml

### 3. **Query All Packages (Optional)**
**What it does:**
- Allows your app to see and list all installed browsers
- Helps detect which app sent the link (WhatsApp, Instagram, etc.)

**Status:** ✅ Already added to AndroidManifest.xml

---

## 🚀 Installation & Setup Steps

### Step 1: Build and Install the App
```bash
cd "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD"
./gradlew :app:installDebug
```

Or use Android Studio's Run button.

---

### Step 2: Enable Link Protection (REQUIRED)

When you first open the app, you'll see a dialog:

```
🛡️ Enable Link Protection

ZeroThreat needs to be set as your default browser to scan links BEFORE they open.

How it works:
1. You click a link in WhatsApp/Instagram/Gmail/SMS
2. ZeroThreat scans it for phishing
3. Shows safety percentage and options
4. Opens in your preferred browser if you choose Continue

This is required for link protection to work.

[Enable Now]  [Skip]
```

**ACTION:** Tap **"Enable Now"**

---

### Step 3: Set as Default Browser

#### Android 10+ (Recommended Method):
1. A system dialog will appear: "Set ZeroThreat Browser as default?"
2. Tap **"Set as default"**
3. Done! ✅

#### Manual Method (if above doesn't work):
1. Open **Android Settings**
2. Go to **Apps** → **Default apps** → **Browser app**
3. Select **"ZeroThreat Browser"**
4. Done! ✅

---

### Step 4: Verify Setup

#### Check Dashboard:
1. Open ZeroThreat app
2. Go to **Dashboard** (Home screen)
3. Look for the permission status card at the top

**If Setup is Correct:**
```
✅ Protection Active
All systems operational
```

**If Setup is Incorrect:**
```
⚠️ Link Protection Disabled
Enable to scan links before they open
[Enable] button
```

If you see the warning, tap the **[Enable]** button.

---

### Step 5: Enable Smart Mode (if needed)

1. Go to **Settings** tab in the app
2. Look for **"Scan Clicked Links"** toggle
3. Make sure it's **ON** (enabled)

If it's OFF, your app will bypass scanning and open links directly.

---

## 🧪 Testing the Flow

### Test 1: Safe Link (Google)

1. **Open WhatsApp** (or any messaging app)
2. **Send yourself a message** with: `https://google.com`
3. **Click the link**

**Expected Result:**
```
┌─────────────────────────────────┐
│      Scan Complete              │
├─────────────────────────────────┤
│  google.com                     │
│                                 │
│  100% Safe                      │
│                                 │
│  This link appears to be safe.  │
├─────────────────────────────────┤
│ [Continue] [Block] [Exit]       │
└─────────────────────────────────┘
```

4. **Tap "Continue"**
5. **Browser picker appears** → Select your preferred browser
6. **Link opens** in selected browser ✅

---

### Test 2: Phishing Link (Blacklisted)

1. **Open WhatsApp**
2. **Send yourself**: `test-phishing.com`
3. **Click the link**

**Expected Result:**
```
┌─────────────────────────────────┐
│   ⚠️ Threat Detected            │
├─────────────────────────────────┤
│  test-phishing.com              │
│                                 │
│  100% Phishing Detected         │
│                                 │
│  100% unsafe - Known unsafe     │
│  link                           │
├─────────────────────────────────┤
│ [Continue] [Block] [Exit]       │
└─────────────────────────────────┘
```

4. **Tap "Block"**
5. **Toast message appears**: "Link blocked"
6. **App closes, link does NOT open** ❌ ✅

---

### Test 3: Suspicious Link (Brand Impersonation)

1. **Open WhatsApp**
2. **Send yourself**: `https://g00gle-verify.tk`
3. **Click the link**

**Expected Result:**
```
┌─────────────────────────────────┐
│   ⚠️ Threat Detected            │
├─────────────────────────────────┤
│  g00gle-verify.tk               │
│                                 │
│  85% Suspicious                 │
│                                 │
│  85% unsafe - Looks similar to  │
│  a known brand                  │
├─────────────────────────────────┤
│ [Continue] [Block] [Exit]       │
└─────────────────────────────────┘
```

4. **Tap "Exit"**
5. **App closes, link does NOT open** ❌ ✅

---

## 🔧 Troubleshooting

### Issue 1: Links open directly in browser without scanning

**Cause:** App is not set as default browser

**Solution:**
1. Open ZeroThreat app → Dashboard
2. Look for "⚠️ Link Protection Disabled" warning card
3. Tap **[Enable]** button
4. OR manually: Settings → Apps → Default apps → Browser app → ZeroThreat Browser

---

### Issue 2: App shows "Smart Mode Disabled" warning

**Cause:** Smart Mode is turned off in settings

**Solution:**
1. Open ZeroThreat app
2. Go to **Settings** tab
3. Enable **"Scan Clicked Links"** toggle
4. Warning should disappear

---

### Issue 3: Links scan but don't show browser picker

**Cause:** No other browsers installed

**Solution:**
- Install at least one browser app (Chrome, Firefox, Samsung Internet, etc.)
- The browser picker will then appear

---

### Issue 4: Can't find "Browser app" in Android Settings

**Workaround:**
1. Open Android Settings
2. Search for "default apps" or "browser"
3. Look for options like:
   - Default apps → Browser app
   - Apps → Default apps
   - Apps & notifications → Default apps

---

## 📊 Understanding the Scan Results

### Score Ranges:
- **0-59%** = SAFE (Green) - Link appears safe
- **60-79%** = SUSPICIOUS (Yellow) - Potential risk
- **80-100%** = PHISHING (Red) - High risk/malicious

### Detection Factors:
- ✅ Blacklist match (phishtank.csv, urlhaus.csv)
- ✅ Brand impersonation (looks like "g00gle" instead of "google")
- ✅ Suspicious TLD (.tk, .ml, .xyz, etc.)
- ✅ Risky keywords (login, verify, password, etc.)
- ✅ IP address instead of domain name
- ✅ Homograph/punycode characters

---

## 📱 Supported Apps

Your app intercepts links from:
- ✅ **WhatsApp** (com.whatsapp)
- ✅ **Instagram** (com.instagram.android)
- ✅ **Gmail** (com.google.android.gm)
- ✅ **SMS/Messages** (Google Messages, Samsung Messages, default SMS app)
- ✅ **Telegram** (org.telegram.messenger)
- ✅ **Any app that opens links** (if your app is set as default browser)

---

## ⚙️ App Settings

### Settings → Click Link Protection

| Setting | Description | Recommended |
|---------|-------------|-------------|
| **Scan Clicked Links** | Enable/disable link scanning | ✅ ON |
| **Ask On First Open** | Show setup prompt on first launch | ✅ ON |
| **Set As Link Scanner** | Button to set app as browser | Use if needed |

### Settings → Notification Listener

| Setting | Description | Recommended |
|---------|-------------|-------------|
| **Notification Monitoring** | Scan links in notifications | Optional |

### Settings → Supported Apps

Enable/disable monitoring for specific apps:
- ✅ WhatsApp
- ✅ Instagram
- ✅ Gmail
- ✅ Telegram
- ✅ Messages / SMS

**Note:** Even if disabled, links from these apps will still be scanned if Smart Mode is ON. These settings only affect database logging and source tracking.

---

## 🎯 Complete User Flow

```
1. User clicks link in WhatsApp: "https://example.com"
         ↓
2. Android routes to ZeroThreat (SafeBrowserActivity)
         ↓
3. ZeroThreat extracts URL and detects source = "com.whatsapp"
         ↓
4. Checks: Smart Mode enabled? → YES
         ↓
5. PhishingDetector scans URL
   - Checks blacklist
   - Checks whitelist
   - Analyzes heuristics
   - Calculates score: 0-100
         ↓
6. Shows popup with result:
   - SAFE: "X% Safe" with green indicator
   - SUSPICIOUS/PHISHING: "X% Suspicious/Phishing" with warning
         ↓
7. User chooses:
   - [Continue] → Browser picker → Opens in selected browser
   - [Block] → Link blocked, app closes
   - [Exit] → App closes without opening link
         ↓
8. (If Continue) Link opens in user's preferred browser ✅
```

---

## 🔐 Privacy & Security

### What Your App Does:
✅ Scans URLs **locally on device**
✅ Uses **offline blacklists** (phishtank.csv, urlhaus.csv)
✅ Applies **heuristic analysis** (no internet required)
✅ Stores scan history **locally in SQLite database**
✅ Does **NOT upload** any data to servers
✅ All analysis happens **on-device only**

### User Privacy:
✅ No tracking
✅ No data collection
✅ No internet required for detection (except for optional online checks)
✅ Complete privacy

---

## 📈 Monitoring & Statistics

### Dashboard Screen:
Shows real-time statistics:
- **Links Analyzed** - Total links scanned
- **Threats Detected** - Suspicious + Phishing links found
- **Threats Blocked** - Phishing links blocked
- **Safe Links** - Safe links opened

### History Screen:
Shows complete scan history with:
- URL
- Domain
- Scan result (Safe/Suspicious/Phishing)
- Safety score
- Source app
- Timestamp

---

## 🎓 User Education

### Tell Your Users:

**"ZeroThreat protects you by scanning every link BEFORE it opens in your browser. When you click a link in WhatsApp, Instagram, Gmail, or SMS, ZeroThreat checks it for phishing and shows you how safe it is. You decide whether to open it or block it."**

**Key Points:**
1. ✅ Links are scanned **before** they open (not after)
2. ✅ You see the **safety percentage** and can decide
3. ✅ Clicking **Block or Exit** prevents the link from opening
4. ✅ Only **Continue** opens the link in your browser
5. ✅ All scanning happens **on your device** - no data sent anywhere

---

## ✅ Final Checklist

Before releasing to users:

- [✅] App builds successfully
- [✅] SafeBrowserActivity has intent filters for http/https
- [✅] PhishingDetector is working correctly
- [✅] Blacklist files (phishtank.csv, urlhaus.csv) are included in assets
- [✅] Dialogs show correct messages and button labels
- [✅] Browser picker works correctly
- [✅] Permission status card shows in Dashboard
- [✅] First launch prompt appears
- [✅] Settings screen has "Set As Link Scanner" button
- [✅] Smart Mode toggle works
- [✅] Tested with safe link (google.com) ✅
- [✅] Tested with phishing link (test-phishing.com) ✅
- [✅] Tested with suspicious link ✅

---

## 🐛 Known Limitations

1. **Must be set as default browser** - This is an Android requirement, not a bug
2. **Some apps may not pass referrer** - Source tracking may show "click_scan" instead of app name
3. **Android 9 and below** - Browser role API not available, must set manually in settings
4. **No background scanning** - Only scans when user clicks a link (by design for privacy)

---

## 🎉 Success!

Your ZeroThreat app is now fully functional and ready to protect users from phishing links!

**What works:**
- ✅ Link interception from WhatsApp, Instagram, Gmail, SMS
- ✅ Phishing detection with blacklists and heuristics
- ✅ User-friendly dialogs with safety percentages
- ✅ Browser selection on Continue
- ✅ Block and Exit options
- ✅ Permission status monitoring
- ✅ Settings management
- ✅ Complete privacy (all on-device)

**To test right now:**
1. Install the app
2. Set as default browser
3. Send yourself a link in WhatsApp
4. Click it and watch it get scanned! 🛡️

