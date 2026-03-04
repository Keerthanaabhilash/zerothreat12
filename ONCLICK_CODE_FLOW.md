# onClick Feature - Code Flow Explanation

## How the Code Works

### **File: SafeBrowserActivity.kt**
This is the main file that handles onClick.

---

## Code Execution Flow

### **1. Entry Point: onCreate()**

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    
    val incoming = intent.dataString  // Get the URL from click
    
    if (incoming.isNullOrBlank()) {
        finish()  // No URL? Close the app
        return
    }
    
    handleUrl(incoming)  // Process the URL
}
```

**What happens:**
- Android passes the clicked URL to your app
- Your app extracts it
- Calls `handleUrl()` to start scanning

---

### **2. URL Processing: handleUrl()**

```kotlin
private fun handleUrl(rawUrl: String) {
    // Fix HTTP to HTTPS
    val url = if (rawUrl.startsWith("http://")) {
        rawUrl.replace("http://", "https://")
    } else if (!rawUrl.startsWith("https://")) {
        "https://$rawUrl"
    } else {
        rawUrl
    }
    
    // Get domain from URL
    val domain = try {
        Uri.parse(url).host ?: ""  // Extract domain
    } catch (_: Exception) {
        ""
    }
    
    // If no domain, just open it
    if (domain.isBlank()) {
        openInExternalBrowser(url)
        finish()
        return
    }
    
    // Check if already blocked
    if (isBlockedUrl(url)) {
        Toast.makeText(this, "This URL is blocked", Toast.LENGTH_LONG).show()
        finish()
        return
    }
    
    // If smart mode is OFF, just open it
    if (!appPreferences.smartModeEnabled) {
        openInExternalBrowser(url)
        finish()
        return
    }
    
    // NOW: Do DNS check first
    val dnsResult = runBlocking {
        dnsChecker.checkUrlExists(url)
    }
    
    if (!dnsResult.exists) {
        // Domain doesn't exist
        showDnsFailureDialog(url, domain, dnsResult, source)
        return
    }
    
    // NOW: Do phishing detection
    val report = PhishingDetector.analyzeDetailed(this, url, source = source)
    
    // Show appropriate dialog based on result
    when (report.result) {
        PhishingResult.SAFE -> showSafeBrowserChoiceDialog(url, domain, report, source)
        PhishingResult.SUSPICIOUS -> showThreatDialog(url, domain, report, source)
        PhishingResult.PHISHING -> showThreatDialog(url, domain, report, source)
    }
}
```

**Flow in detail:**

```
Raw URL received
    ↓
Convert to HTTPS format
    ↓
Extract domain
    ↓
Is domain empty? YES → Open directly, EXIT
                NO ↓
Is URL already blocked? YES → Show blocked, EXIT
                         NO ↓
Is smart mode enabled? NO → Open directly, EXIT
                       YES ↓
DNS Check: Does domain exist?
    ↓
NO → Show DNS Failure Dialog
YES ↓
Phishing Analysis
    ↓
├─ SAFE → Show Safe Dialog
├─ SUSPICIOUS → Show Threat Dialog
└─ PHISHING → Show Threat Dialog
```

---

### **3. DNS Check**

```kotlin
// In handleUrl()
val dnsResult = runBlocking {
    dnsChecker.checkUrlExists(url)
}

if (!dnsResult.exists) {
    // Domain doesn't exist
    showDnsFailureDialog(url, domain, dnsResult, source)
}
```

**What it does:**
- Checks if domain actually exists on internet
- If "gooogle.com" → NOT FOUND
- If "google.com" → FOUND

**Result options:**
```
dnsResult.exists = true/false
dnsResult.score = safety percentage
dnsResult.message = "Domain not found" or "Domain resolved"
```

---

### **4. Phishing Detection**

```kotlin
val report = PhishingDetector.analyzeDetailed(this, url, source = source)

// report contains:
// - report.result (SAFE, SUSPICIOUS, PHISHING)
// - report.score (0-100)
// - report.description (reason)
```

**What checks happen inside:**
```
1. Whitelist Check
   "Is this domain in whitelist?" 
   → YES = SAFE

2. Similarity Check (Jaro-Winkler)
   "How similar is gooogle.com to google.com?"
   → 95% similar = SUSPICIOUS (typosquatting)

3. Phishing Database Check
   "Is this in known phishing database?"
   → YES = PHISHING

4. Score Calculation
   Count matches → Calculate percentage
   0 matches = SAFE
   1 match = SUSPICIOUS
   2+ matches = PHISHING
```

---

### **5. Show Safe Dialog**

```kotlin
private fun showSafeBrowserChoiceDialog(url, domain, report, source) {
    val safetyPercentage = 100 - report.score  // 100% safe
    
    AlertDialog.Builder(this)
        .setTitle("Scan Complete")
        .setMessage("$domain\n\n${safetyPercentage}% Safe")
        .setPositiveButton("Continue") { _, _ ->
            showBrowserChoiceDialog(url)  // Pick browser
        }
        .setNegativeButton("Block") { _, _ ->
            blockUrlAndFinish(url, domain, report, source)
        }
        .setNeutralButton("Exit") { _, _ ->
            finish()  // Just close
        }
        .show()
}
```

---

### **6. Show Threat Dialog**

```kotlin
private fun showThreatDialog(url, domain, report, source) {
    val status = when (report.result) {
        PhishingResult.SUSPICIOUS -> "Suspicious"
        PhishingResult.PHISHING -> "Phishing Detected"
        PhishingResult.SAFE -> "Safe"
    }
    
    AlertDialog.Builder(this)
        .setTitle("⚠️ Threat Detected")
        .setMessage("$domain\n\n${report.score}% $status")
        .setPositiveButton("Continue") { _, _ ->
            showBrowserChoiceDialog(url)
        }
        .setNegativeButton("Block") { _, _ ->
            blockUrlAndFinish(url, domain, report, source)
        }
        .setNeutralButton("Exit") { _, _ ->
            finish()
        }
        .show()
}
```

---

### **7. Browser Selection**

```kotlin
private fun showBrowserChoiceDialog(url: String) {
    // Get list of available browsers
    val availableBrowsers = getAvailableBrowsers(url)
    
    if (availableBrowsers.isEmpty()) {
        // No browser? Open with system default
        openInExternalBrowser(url)
        finish()
        return
    }
    
    // Show dialog with browser options
    AlertDialog.Builder(this)
        .setTitle("Select Browser")
        .setMessage("Which browser would you like to use?")
        .setItems(availableBrowsers.map { it.label }.toTypedArray()) { _, which ->
            // User selected a browser
            launchInSelectedBrowser(url, availableBrowsers[which])
            finish()
        }
        .show()
}
```

**Browser detection:**
```kotlin
private fun getAvailableBrowsers(url: String): List<BrowserOption> {
    val viewIntent = Intent(Intent.ACTION_VIEW, Uri.parse(url))
    
    // Query all apps that can open URLs
    return packageManager.queryIntentActivities(viewIntent, PackageManager.MATCH_DEFAULT_ONLY)
        .mapNotNull { resolveInfo ->
            // Filter: skip our own app, get browser name/package
            BrowserOption(
                packageName = activityInfo.packageName,
                label = resolveInfo.loadLabel(packageManager).toString()
            )
        }
}
```

---

### **8. Block URL**

```kotlin
private fun blockUrlAndFinish(url, domain, report, source) {
    // Add to database
    runBlocking(Dispatchers.IO) {
        urlRepository.blockUrl(
            url = url,
            domain = domain.lowercase(),
            result = report.result,  // SUSPICIOUS or PHISHING
            source = source,         // which app (WhatsApp, Gmail, etc)
            phishingScore = report.score,
            analysisNote = report.description
        )
    }
    
    Toast.makeText(this, "Link blocked", Toast.LENGTH_SHORT).show()
    finish()  // Close the app
}
```

**Database entry created:**
```
INSERT INTO blocked_urls (
    url, 
    domain, 
    result,
    source, 
    phishing_score, 
    blocked_at,
    analysis_note
) VALUES (
    'https://gooogle.com',
    'gooogle.com',
    'SUSPICIOUS',
    'com.whatsapp',
    65,
    [current timestamp],
    'Typosquatting detected'
)
```

---

### **9. Check if Already Blocked**

```kotlin
private fun isBlockedUrl(url: String): Boolean {
    return runBlocking(Dispatchers.IO) {
        // Query database: SELECT * FROM blocked_urls WHERE url = ?
        urlRepository.isUrlBlocked(url)
    }
}
```

---

## Complete Code Sequence Diagram

```
┌─────────────────────────────────────────┐
│ Android OS: User clicks link             │
│ Calls: SafeBrowserActivity.onCreate()    │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│ handleUrl(rawUrl)                       │
│ • Normalize URL (add https://)          │
│ • Extract domain                        │
└──────────────┬──────────────────────────┘
               │
        ┌──────┴──────────┐
        ▼                 ▼
   Is valid?          Is blocked?
   │ NO               │ YES
   ▼ YES              ▼
   ✓ Continue     Show blocked toast
   │              └─→ finish()
   └──────────────┐
                  ▼
            Is smart mode ON?
            │ NO         │ YES
            ▼            ▼
         Open direct   Continue
         └────────┐    │
                  ▼    │
              finish()  ▼
                   DNS Check
                   │
        ┌──────────┴──────────┐
        ▼ EXISTS               ▼ NOT EXISTS
        ✓ Continue        Show DNS Failure
        │                 │ Continue
        │                 │ Block
        ▼                 │ Exit
   Phishing Analysis      │
        │                 │
        ├─ Whitelist       │
        ├─ Similarity      │
        ├─ Database        │
        └─ Score Calc      │
        │                 │
        ▼                 │
   Result?               │
   ├─ SAFE → Show Safe Dialog
   │  │ Continue → Browser Choice
   │  │ Block → blockUrlAndFinish()
   │  │ Exit → finish()
   │
   ├─ SUSPICIOUS → Show Threat Dialog
   │  │ Continue → Browser Choice
   │  │ Block → blockUrlAndFinish()
   │  │ Exit → finish()
   │
   └─ PHISHING → Show Threat Dialog
      │ Continue → Browser Choice
      │ Block → blockUrlAndFinish()
      │ Exit → finish()
      │
      └────────────────────┐
                           ▼
                    Browser Choice
                    │
            ┌───────┴────────┐
            ▼                ▼
         launchInSelected   finish()
         Browser()
         │
         ▼
      Open link in browser
      (Chrome/Firefox/etc)
```

---

## Key Functions Explained

### `showSafeBrowserChoiceDialog()`
- Shows dialog for safe links
- Options: Continue, Block, Exit
- Less aggressive than threat dialog

### `showThreatDialog()`
- Shows dialog for suspicious/phishing links
- Same options but more warning
- Encourages blocking dangerous links

### `showBrowserChoiceDialog()`
- Asks which browser to use
- Lists all available browsers on phone
- User picks one → Opens link in that browser

### `blockUrlAndFinish()`
- Saves URL to blocked database
- Shows "Link blocked" message
- Closes the app

### `isBlockedUrl()`
- Checks if URL exists in blocked database
- Used to prevent re-scanning
- Fast lookup (database query)

---

## That's the Complete Flow!

**Summary:**
1. **Click** → Activity triggered
2. **handleUrl()** → Extract and validate
3. **Check Blocked** → Is it already blocked?
4. **DNS Check** → Does domain exist?
5. **Phishing Scan** → Is it safe/suspicious/phishing?
6. **Show Dialog** → Based on result
7. **User Action** → Continue/Block/Exit
8. **Open or Block** → Based on choice

All in simple code steps! 🚀

