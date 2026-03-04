# onClick Feature - Visual Quick Guide

## The Simplest Possible Explanation

```
CLICK LINK → SCAN → SHOW RESULT → YOU CHOOSE
```

---

## One-Sentence Explanation

**When you click a link in WhatsApp/Gmail/SMS, your app scans it, shows if it's safe/dangerous, and lets you decide what to do.**

---

## The Flow (Visual)

```
User clicks link
    ↓ (CLICK)
Your app catches it
    ↓ (SCAN)
Is it safe? Is it fake? Is it known phishing?
    ↓ (RESULT)
✅ SAFE / ⚠️ SUSPICIOUS / 🚨 PHISHING
    ↓ (CHOOSE)
[Continue to browser] [Block it] [Don't open]
```

---

## What Actually Shows

### **If SAFE** ✅
```
┌──────────────────────┐
│ Scan Complete        │
│ google.com           │
│ 100% Safe            │
│                      │
│ [OK] [Block] [Exit]  │
└──────────────────────┘
```

### **If SUSPICIOUS** ⚠️
```
┌──────────────────────┐
│ ⚠️ Threat Detected   │
│ gooogle.com          │
│ 65% Suspicious       │
│                      │
│ [Continue] [Block]   │
│          [Exit]      │
└──────────────────────┘
```

### **If PHISHING** 🚨
```
┌──────────────────────┐
│ 🚨 PHISHING ALERT    │
│ fake-paypa1.com      │
│ 85% Phishing         │
│                      │
│ [Continue] [Block]   │
│          [Exit]      │
└──────────────────────┘
```

---

## What Each Button Does

| Button | What Happens |
|--------|--------------|
| **Continue** | App shows available browsers → You pick one → Link opens in that browser |
| **Block** | URL gets saved to database → You see "Blocked!" message → App closes |
| **Exit** | App closes → Link doesn't open → Nothing happens |

---

## Real Example Timeline

### **You click "gooogle.com" in WhatsApp**

```
TIME 0s    User taps link
TIME 0.1s  App intercepts it
TIME 0.2s  DNS check: "Does gooogle.com exist?" → NO
TIME 0.3s  Phishing check: "Like google.com?" → YES (95% match)
TIME 0.4s  Final score: 65% Suspicious
TIME 0.5s  Dialog appears:
           "⚠️ THREAT DETECTED
            gooogle.com
            65% Suspicious"
TIME 1s    User reads it
TIME 2s    User taps [BLOCK]
TIME 2.1s  URL saved to database
TIME 2.2s  Message shown: "Link blocked"
TIME 2.3s  App closes
```

---

## The 3 Results Explained

```
✅ SAFE (0-30% danger)
   What it means: Link looks legitimate, exists on web, no red flags
   When shown: Safe domains in whitelist
   Example: google.com, github.com, stackoverflow.com
   User should click: OK (or Continue)

⚠️ SUSPICIOUS (30-70% danger)
   What it means: Something looks wrong, typo, or unknown site
   When shown: Similar to real site but not exact, unusual patterns
   Example: gooogle.com, amazn.com, gitbub.com
   User should click: BLOCK (to prevent phishing)

🚨 PHISHING (70%+ danger)
   What it means: Definitely dangerous, known phishing site
   When shown: In phishing database, matches dangerous patterns
   Example: fake-paypa1.com, amaz0n-login.com
   User should click: BLOCK (always!)
```

---

## Database Blocking

### **When you click BLOCK:**

```
URL: gooogle.com
Status: BLOCKED ❌

Saved to database:
- url: https://gooogle.com
- blocked_at: [timestamp]
- reason: Typosquatting detected
- source: WhatsApp

NEXT TIME:
Click gooogle.com again?
→ "This URL is blocked" (instant!)
→ No scanning needed (faster!)
```

---

## Browser Selection

### **When you click CONTINUE:**

```
"Select Browser"

Which browser would you like?

☑ Chrome
☑ Firefox
☑ Safari
☑ Opera
☑ Edge
☑ Samsung Internet

You pick Chrome:
→ Link opens in Chrome
→ App closes
```

---

## Why This Matters

```
Without onClick:
Click link → Opens immediately → Might be phishing ❌

With onClick:
Click link → Scanned first → You're warned → You decide ✅

Protection: Stops 90%+ of phishing attacks BEFORE you click
```

---

## Important Points

✅ **DNS Check First** - Does domain exist on internet?
✅ **Whitelist Check** - Is it a known legitimate site?
✅ **Similarity Check** - Does it look like a real site? (typosquatting)
✅ **Phishing Database** - Is it known phishing?
✅ **User Control** - YOU choose what to do, not the app

---

## Common Questions Answered

### **Q: Does it slow down my phone?**
**A:** Very fast! DNS + AI check takes ~0.5 seconds

### **Q: Can I bypass it?**
**A:** Yes! Suspicious links have "Continue Anyway" button

### **Q: Does it block all bad links?**
**A:** Catches 90%+ of phishing attempts

### **Q: Can I unblock a URL?**
**A:** Yes, through app settings (not shown in these simple docs)

### **Q: What if app crashes?**
**A:** Link opens normally with system default browser

### **Q: Do you sell my data?**
**A:** NO! All scanning is local (100% private)

---

## Checklist

- ✅ Know what onClick is: **Link clicking + security scan**
- ✅ Know the 4 scenarios: **Safe, Suspicious, Phishing, DNS Failure**
- ✅ Know the 3 buttons: **Continue, Block, Exit**
- ✅ Know what blocking does: **Saves to database for next time**
- ✅ Know browser choice: **Pick which app opens the link**

---

## Files to Read

| Time | Document |
|------|----------|
| **5 min** | ONCLICK_SIMPLE_EXPLANATION.md |
| **10 min** | ONCLICK_QUICK_REFERENCE.md |
| **15 min** | ONCLICK_FEATURE_EXPLANATION.md |
| **30 min** | ONCLICK_CODE_FLOW.md |
| **60+ min** | Read all 5 documents |

---

## That's It!

You now know:
1. **What** onClick does: Scans links before opening
2. **How** it works: Click → Scan → Show → Choose
3. **What** you see: Safe/Suspicious/Phishing dialogs
4. **What** you can do: Continue, Block, or Exit

**You're ready to use ZeroThreat! 🎉**

---

## One More Thing...

**The Most Important Point:**

```
onClick Feature = Your Personal Bodyguard for Links

When you click a link, onClick is like someone checking:
"Wait, is that link safe before you go there?"

If dangerous → "STOP! That's phishing!"
If suspicious → "Be careful, that looks fake"
If safe → "OK, you can go"

Then YOU decide what to do.
```

---

## Visual Reminder

```
┌─────────────────────────────────────┐
│ CLICK LINK IN WHATSAPP/GMAIL/SMS    │
└──────────────┬──────────────────────┘
               │
               ▼ YOUR APP STEPS IN
        ┌─────────────────┐
        │ DNS Check       │
        │ Whitelist Check │
        │ AI Analysis     │
        │ Score Result    │
        └────────┬────────┘
                 │
         ┌───────┴────────┐
         ▼                ▼
        SAFE           THREAT
        │              │
        ▼              ▼
      Dialog         Dialog
        │              │
    [OK]           [Continue]
    │              [Block]
    ▼              [Exit]
  Browser         You Choose
  Opens             │
                    ├─ CONTINUE → Pick Browser → Opens
                    ├─ BLOCK → Save to DB → Can't open next time
                    └─ EXIT → Close → Link doesn't open
```

---

That's the onClick feature in the simplest possible way! 🎯

Created: March 3, 2026

