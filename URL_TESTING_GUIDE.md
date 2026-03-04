# Testing URL in Terminal - Step by Step Guide

## URL to Test
```
https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit
```

---

## Method 1: Test with Your ZeroThreat App via ADB

### Step 1: Connect Your Android Device
```bash
adb devices
```

**Expected Output:**
```
List of devices attached
ABC123456789    device
```

### Step 2: Send URL to ZeroThreat App
```bash
adb shell am start -W -a android.intent.action.VIEW \
  -d "https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit"
```

**What Happens:**
1. Android receives the URL intent
2. Routes to ZeroThreat (default browser)
3. SafeBrowserActivity receives the URL
4. Runs DNS + phishing detection
5. Shows result dialog on your device

**Expected Result:**
- Dialog appears: "Scan Complete"
- Shows: "docs.google.com - 100% Safe"
- Options: [Continue] [Exit]

### Step 3: Monitor Detection Logs
```bash
adb logcat -s DnsChecker PhishingDetector CLICK_SCAN WhitelistManager
```

**Expected Log Output:**
```
DnsChecker: Checking URL: https://docs.google.com/spreadsheets/...
DnsChecker: Extracted domain: docs.google.com
DnsChecker: DNS resolved successfully: 142.251.x.x
CLICK_SCAN: url=https://docs.google.com/... source=none
PhishingDetector: Analyzing: docs.google.com
WhitelistManager: Checking domain: docs.google.com
PhishingDetector: Result: SAFE (0 points)
```

---

## Method 2: Test DNS Resolution Only

### Check if Domain Exists
```bash
nslookup docs.google.com
```

**Expected Output:**
```
Server:     8.8.8.8
Address:    8.8.8.8#53

Non-authoritative answer:
Name:    docs.google.com
Address: 142.251.41.14
```

**What This Means:**
- Domain EXISTS ✅
- DNS resolves to IP address
- ZeroThreat's DnsChecker will return `exists = true`

---

## Method 3: Test HTTP Response

### Get Headers Only (Fast)
```bash
curl -I "https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit"
```

**Expected Output:**
```
HTTP/2 404     (if sheet doesn't exist)
or
HTTP/2 302     (redirect to login)
or
HTTP/2 200     (sheet exists and is public)
```

### Get Full Response with Details
```bash
curl -v "https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit" 2>&1 | head -30
```

**Expected Output:**
```
* Connected to docs.google.com (142.251.41.14)
* SSL connection using TLS1.3
> GET /spreadsheets/d/1aBcD_SheetID12345/edit HTTP/2
< HTTP/2 404
< content-type: text/html
...
```

---

## Method 4: Test Reachability

### Ping the Domain
```bash
ping -c 4 docs.google.com
```

**Expected Output:**
```
PING docs.google.com (142.251.41.14): 56 data bytes
64 bytes from 142.251.41.14: icmp_seq=0 ttl=116 time=12.3 ms
64 bytes from 142.251.41.14: icmp_seq=1 ttl=116 time=11.8 ms
...
```

**What This Means:**
- Domain is reachable ✅
- Network connection is working
- DNS resolution succeeded

---

## Method 5: Full Detection Test Suite

### Create a Test Script

```bash
cat > /tmp/test_url.sh << 'EOF'
#!/bin/bash

URL="https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit"
DOMAIN="docs.google.com"

echo "╔════════════════════════════════════════════════════════════╗"
echo "║              TESTING URL DETECTION                         ║"
echo "╚════════════════════════════════════════════════════════════╝"
echo ""
echo "URL: $URL"
echo ""

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "TEST 1: DNS Resolution"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
nslookup $DOMAIN | grep -E "Name:|Address:" | head -3
echo ""

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "TEST 2: Ping Test (Reachability)"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
ping -c 2 $DOMAIN | grep "time="
echo ""

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "TEST 3: HTTP Response"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
curl -I "$URL" 2>&1 | head -10
echo ""

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "TEST 4: Send to ZeroThreat App"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
adb shell am start -W -a android.intent.action.VIEW -d "$URL"
echo ""
echo "Check your device for the detection dialog!"
echo ""

echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "TEST 5: Monitor Detection Logs"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "Run: adb logcat -s DnsChecker PhishingDetector CLICK_SCAN"
echo ""

echo "╔════════════════════════════════════════════════════════════╗"
echo "║                    TESTS COMPLETE                          ║"
echo "╚════════════════════════════════════════════════════════════╝"

EOF

chmod +x /tmp/test_url.sh
```

### Run the Test Script
```bash
/tmp/test_url.sh
```

---

## Expected Detection Results for docs.google.com

### DNS Check:
```
✓ Domain: docs.google.com
✓ DNS Resolution: SUCCESS
✓ IP Address: 142.251.x.x
✓ Result: EXISTS
```

### Phishing Detection:
```
✓ Domain: docs.google.com
✓ Parent Domain: google.com
✓ Whitelist Check: google.com → WHITELISTED ✓
✓ Score: 0 points
✓ Result: SAFE
```

### Dialog Shown:
```
┌───────────────────────────────────┐
│        Scan Complete              │
├───────────────────────────────────┤
│  docs.google.com                  │
│                                   │
│  100% Safe                        │
│                                   │
│  This link appears to be safe.   │
│                                   │
│  [Continue]         [Exit]        │
└───────────────────────────────────┘
```

### User Clicks "Continue":
```
┌───────────────────────────────────┐
│       Select Browser              │
├───────────────────────────────────┤
│  Which browser would you like to  │
│  open this link with?            │
│                                   │
│  ○ Chrome                         │
│  ○ Firefox                        │
│  ○ Samsung Internet               │
│                                   │
│  [Cancel]                         │
└───────────────────────────────────┘
```

### Final Result:
```
✓ URL opens in selected browser (Chrome/Firefox)
✓ Shows the Google Sheets document
✓ ZeroThreat closes after launching browser
```

---

## Test Different URLs

### Test Safe URL
```bash
adb shell am start -a android.intent.action.VIEW -d "https://google.com"
# Expected: "100% Safe" dialog
```

### Test Typosquatted URL
```bash
adb shell am start -a android.intent.action.VIEW -d "https://gooogle.com"
# Expected: "35% Suspicious" - Typo of google
```

### Test Non-existent URL
```bash
adb shell am start -a android.intent.action.VIEW -d "https://fake-site-12345.com"
# Expected: "Domain Not Found" dialog
```

### Test Blacklisted URL
```bash
adb shell am start -a android.intent.action.VIEW -d "https://test-phishing.com"
# Expected: "100% Phishing Detected" - Blacklisted
```

---

## Monitoring Commands

### Watch All Detection Activity
```bash
adb logcat -s DnsChecker:* PhishingDetector:* CLICK_SCAN:* NOTIF_TRACE:* WhitelistManager:* BlacklistManager:*
```

### Watch Only DNS Checks
```bash
adb logcat -s DnsChecker:*
```

### Watch Only Phishing Detection
```bash
adb logcat -s PhishingDetector:*
```

### Watch Only Notification Detection
```bash
adb logcat -s NOTIF_TRACE:* NotificationListener:*
```

### Clear Logcat Before Testing
```bash
adb logcat -c
# Then run your test
adb logcat -s DnsChecker PhishingDetector
```

---

## Troubleshooting

### If URL Opens Directly Without Dialog:

1. **Check if Browser Role is Granted:**
   ```bash
   adb shell dumpsys role | grep -A 5 "ROLE_BROWSER"
   ```
   Should show: `com.zerothreat.core`

2. **Check if Smart Mode is Enabled:**
   - Open app → Settings
   - Enable "Smart Mode" toggle

3. **Rebuild and Reinstall:**
   ```bash
   ./gradlew clean build
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```

### If No Logs Appear:

1. **Check Device is Connected:**
   ```bash
   adb devices
   ```

2. **Check App is Running:**
   ```bash
   adb shell pm list packages | grep zerothreat
   ```

3. **Check Log Filtering:**
   ```bash
   adb logcat | grep -i "dns\|phishing\|click"
   ```

---

## Quick Commands Reference

```bash
# Test URL in app
adb shell am start -a android.intent.action.VIEW -d "https://gooogle.com"

# Watch logs
adb logcat -s DnsChecker PhishingDetector

# Clear app data (reset)
adb shell pm clear com.zerothreat.core

# Reinstall app
adb install -r app/build/outputs/apk/debug/app-debug.apk

# Check browser role
adb shell dumpsys role | grep ROLE_BROWSER

# Test DNS manually
nslookup docs.google.com

# Test HTTP response
curl -I "https://docs.google.com"

# Ping domain
ping -c 2 docs.google.com
```

---

## Expected Flow for docs.google.com URL

```
Terminal Command:
$ adb shell am start -a android.intent.action.VIEW \
    -d "https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit"

Android Device:
1. ZeroThreat intercepts the intent
2. SafeBrowserActivity launches
3. Shows "Analyzing..." (brief)
4. DNS Check: docs.google.com → EXISTS ✓
5. Phishing Check: docs.google.com → google.com is WHITELISTED ✓
6. Shows dialog: "100% Safe"
7. User clicks "Continue"
8. Shows browser picker
9. User selects Chrome
10. Opens URL in Chrome ✅

Logcat Output:
DnsChecker: Checking URL: https://docs.google.com/spreadsheets/...
DnsChecker: Extracted domain: docs.google.com
DnsChecker: DNS resolved successfully: 142.251.x.x
CLICK_SCAN: url=https://docs.google.com/... source=none
PhishingDetector: Analyzing: docs.google.com
WhitelistManager: Domain google.com is whitelisted
PhishingDetector: Result: SAFE (0 points)
```

---

## Visual Detection Flow for This URL

```
https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit
         ↓
    Extract Domain
         ↓
   docs.google.com
         ↓
    DNS Check
         ↓
    EXISTS ✅ (IP: 142.251.x.x)
         ↓
   Parse Domain
         ↓
   docs.google.com → parent: google.com
         ↓
  Check Blacklist
         ↓
    NOT FOUND
         ↓
  Check Whitelist
         ↓
   google.com → WHITELISTED ✅
         ↓
    RESULT: SAFE (0 points)
         ↓
  Show "100% Safe" Dialog
         ↓
  User Clicks Continue
         ↓
  Browser Picker Dialog
         ↓
  Opens in Chrome/Firefox ✅
```

---

## Copy-Paste Commands for Quick Testing

### Test 1: Google Docs (Safe URL)
```bash
adb shell am start -a android.intent.action.VIEW -d "https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit"
```

### Test 2: Typosquatted Google (Suspicious)
```bash
adb shell am start -a android.intent.action.VIEW -d "https://gooogle.com"
```

### Test 3: Non-existent Domain (DNS Failure)
```bash
adb shell am start -a android.intent.action.VIEW -d "https://fake-domain-xyz-12345.com"
```

### Test 4: Blacklisted Domain (Phishing)
```bash
adb shell am start -a android.intent.action.VIEW -d "https://test-phishing.com"
```

### Monitor All Tests
```bash
adb logcat -c && adb logcat -s DnsChecker PhishingDetector CLICK_SCAN
```

---

## Summary

**To test the Google Sheets URL:**

1. **Connect device:** `adb devices`
2. **Send URL:** `adb shell am start -a android.intent.action.VIEW -d "https://docs.google.com/spreadsheets/d/1aBcD_SheetID12345/edit"`
3. **Watch device:** Dialog appears with "100% Safe"
4. **Check logs:** `adb logcat -s DnsChecker PhishingDetector`

**Expected Result:** ✅ SAFE (docs.google.com is a legitimate Google subdomain)

That's how you test URLs with your ZeroThreat app! 🛡️

