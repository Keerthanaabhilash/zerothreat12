# onClick Feature - Super Simple Explanation

## The Main Idea (In 10 Seconds)

```
You click a link → App scans it → Shows if it's safe/bad → You choose what to do
```

---

## The 4 Main Steps

### **1️⃣ CLICK**
```
Click link in WhatsApp/Gmail/Instagram/SMS
                    ↓
            Your app intercepts it
```

### **2️⃣ SCAN**
```
App checks:
  • Does this domain exist? (DNS check)
  • Is it in the whitelist? (known good sites)
  • Does it look like a fake site? (similarity check)
  • Is it in phishing database? (known bad sites)
                    ↓
            App calculates a score
```

### **3️⃣ SHOW RESULT**
```
Show one of three dialogs:

✅ SAFE (green button "OK")
⚠️ SUSPICIOUS (yellow, 3 options)
🚨 PHISHING (red, 3 options)
```

### **4️⃣ USER CHOOSES**
```
Three button options shown:

1. "Continue" → Pick which browser to use → Open link
2. "Block"    → Save to blocked list → Don't open link
3. "Exit"     → Just close app → Don't open anything
```

---

## Real Example

### **Scenario: User clicks "gooogle.com" in WhatsApp**

```
┌─ Step 1: CLICK ──────────────────────┐
│ WhatsApp shows link: gooogle.com     │
│ User taps it                         │
└──────────────────────────────────────┘
              ↓
┌─ Step 2: SCAN ───────────────────────┐
│ Check 1: DNS - Does domain exist?   │
│         Answer: NO ❌               │
│ (DNS tells us gooogle.com doesn't   │
│  exist - only google.com exists)    │
│                                     │
│ Check 2: Is it similar to real site?│
│         Answer: YES - like google   │
│                                     │
│ Final Score: 65% Suspicious         │
│ Reason: Typosquatting (fake domain) │
└──────────────────────────────────────┘
              ↓
┌─ Step 3: SHOW RESULT ────────────────┐
│ ⚠️ Threat Detected                   │
│                                     │
│ gooogle.com                         │
│ 65% Suspicious                      │
│                                     │
│ "This domain may not exist or has   │
│  suspicious patterns"               │
└──────────────────────────────────────┘
              ↓
┌─ Step 4: USER CHOOSES ───────────────┐
│ [Continue]  [Block]  [Exit]         │
│                                     │
│ IF CONTINUE:                        │
│ → App asks "Which browser?"         │
│ → User picks Chrome/Firefox         │
│ → Link opens in chosen browser      │
│                                     │
│ IF BLOCK:                           │
│ → Save gooogle.com to blocked list  │
│ → App closes                        │
│ → Next time: "This URL is blocked"  │
│                                     │
│ IF EXIT:                            │
│ → Just close the app                │
│ → Don't open anything               │
└──────────────────────────────────────┘
```

---

## What's Different for Safe Links?

```
Example: User clicks "google.com"

Scan Result: ✅ SAFE (100% Safe)

Dialog shows:
"Scan Complete
 google.com
 100% Safe"

Buttons:
[OK]  [Block]  [Exit]

Note: No "Continue" button because it's safe
(or "Continue" is labeled as "OK")
```

---

## Database Storage

When user clicks **"Block"**, it saves to database:

```
Database Table: BLOCKED_URLS

Example entry:
┌─────────────────────────────────────┐
│ id          | 1                     │
│ url         | https://gooogle.com   │
│ domain      | gooogle.com           │
│ result      | SUSPICIOUS            │
│ score       | 65                    │
│ source      | com.whatsapp          │
│ blocked_at  | 2024-03-03 10:30:00   │
│ reason      | Typosquatting         │
└─────────────────────────────────────┘

Next time user clicks same URL:
→ App checks database
→ Finds it's blocked
→ Shows: "This URL is blocked by ZeroThreat"
→ Doesn't scan again (faster!)
```

---

## Important Notes

| What | Happens |
|------|---------|
| **Safe links** | User clicks "OK" to confirm, then browser dialog appears |
| **Suspicious/Phishing** | User MUST choose action (Continue/Block/Exit) |
| **Already blocked** | Shows "blocked" message, doesn't scan again |
| **Browser choice** | Only appears after "Continue" is clicked |
| **Permissions needed** | Manifest configuration to intercept clicks from these apps |

---

## Why This Feature?

```
🎯 Main Goals:
1. Stop phishing attacks BEFORE they happen
2. Warn about typosquatting (fake domains)
3. Give user control (Block/Continue/Exit)
4. Learn from user actions (database)
5. Prevent repeated scans (faster)
```

---

## That's It! 🎉

**In simple words:**
- **Click** a link
- **App checks** if it's safe
- **See result** dialog
- **Choose action** (open/block/exit)

No technical complexity - just safety in 4 steps!

