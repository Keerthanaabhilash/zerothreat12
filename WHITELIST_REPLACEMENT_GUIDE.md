# How to Replace the Whitelist Dataset

## Current Whitelist Location & Format

### File Location:
```
app/src/main/assets/whitelists/top-1m.csv
```

### File Format:
**CSV format with 2 columns:**
```
rank,domain
1,google.com
2,youtube.com
3,facebook.com
...
1000000,somerdomain.xyz
```

**Rules:**
- Column 1: Rank (integer, 1-1000000+)
- Column 2: Domain name (lowercase)
- Separator: Comma (,)
- No headers
- One domain per line

---

## Step-by-Step Guide to Replace

### Step 1: Prepare Your New Whitelist Dataset

Make sure your new whitelist follows this format:

```csv
1,yourdomain1.com
2,yourdomain2.com
3,yourdomain3.com
...
```

**Requirements:**
- ✅ CSV format (comma-separated)
- ✅ First column: Rank number (1, 2, 3, ...)
- ✅ Second column: Domain name
- ✅ Domains in lowercase
- ✅ One domain per line
- ✅ No header row

### Step 2: Backup Current Whitelist (Optional)

```bash
# Navigate to the whitelist directory
cd "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists"

# Backup the current file
cp top-1m.csv top-1m.csv.backup
```

### Step 3: Replace the File

You have 2 options:

#### Option A: Replace via Terminal (Recommended)

```bash
# Copy your new whitelist file to the correct location
cp /path/to/your/new/whitelist.csv \
   "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv"
```

**Example:**
```bash
# If your file is in Downloads
cp ~/Downloads/my-whitelist.csv \
   "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv"
```

#### Option B: Replace via File Manager

1. Navigate to:
   ```
   /Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/
   ```

2. Delete the old `top-1m.csv`

3. Copy your new whitelist file and rename it to `top-1m.csv`

### Step 4: Verify the File

```bash
# Check if the file exists
ls -lh "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv"

# View first 5 lines to verify format
head -5 "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv"

# Count total domains
wc -l "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv"
```

**Expected Output:**
```
1,google.com
2,youtube.com
3,facebook.com
4,youtube-nocookie.com
5,wikipedia.org
```

### Step 5: Rebuild the App

```bash
# Clean build
cd "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD"
./gradlew clean build

# Or just build without clean
./gradlew build
```

### Step 6: Reinstall on Device

```bash
# Install the updated APK
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

### Step 7: Test the New Whitelist

1. **Test with Manual Check:**
   ```bash
   # Test a domain that should be in your whitelist
   adb shell am start -a android.intent.action.VIEW -d "https://yourdomain.com"
   ```

2. **Expected Result:**
   - If domain is in whitelist → "100% Safe"
   - If domain is NOT in whitelist → Detection runs (may be suspicious)

3. **Monitor Logs:**
   ```bash
   adb logcat -s WhitelistManager PhishingDetector
   
   # Look for log like:
   # "Loaded XXXX domains + XXXX top brands"
   ```

---

## Important: How the Whitelist is Used

### WhitelistManager Processing:

```kotlin
// For each domain in top-1m.csv:
if (rank <= 1000) {
    val brandPart = domain.substringBeforeLast(".")  // google from google.com
    if (brandPart.length > 3) {                       // min 4 chars (brand)
        topBrands.add(brandPart)
    }
}
```

**What this means:**
1. Only top 1000 domains by rank are loaded as "brands"
2. Brands must be 4+ characters long
3. Brand is the part BEFORE the last dot (google from google.com)
4. All 1M domains are stored for exact whitelist matching

### Example:
```
Domain in CSV: google.com (rank 1)
├─ Added to allowedDomains (all 1M)
└─ If rank <= 1000:
   └─ Brand "google" added to topBrands

Domain in CSV: someblog123.com (rank 500001)
├─ Added to allowedDomains (all 1M)
└─ NOT added to topBrands (rank > 1000)
```

---

## Format Validation

### ✅ Valid Format Examples:

```csv
1,google.com
2,facebook.com
3,youtube.com
...
100,example.com
```

### ❌ Invalid Format Examples:

```csv
# This will fail (headers not allowed):
rank,domain
1,google.com

# This will fail (spaces after comma):
1, google.com

# This will fail (missing rank):
google.com

# This will fail (uppercase - should be lowercase):
1,Google.com
```

---

## Troubleshooting

### Problem: New Whitelist Not Loading

**Solution:**
1. Check file exists in correct location:
   ```bash
   ls -l "app/src/main/assets/whitelists/top-1m.csv"
   ```

2. Verify file format:
   ```bash
   head -5 "app/src/main/assets/whitelists/top-1m.csv"
   ```

3. Check file permissions:
   ```bash
   chmod 644 "app/src/main/assets/whitelists/top-1m.csv"
   ```

4. Clean rebuild:
   ```bash
   ./gradlew clean build
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```

### Problem: Domains Not Being Detected as Safe

1. **Check if domain is in whitelist:**
   ```bash
   grep "^[0-9]*,yourdomain.com$" \
     "app/src/main/assets/whitelists/top-1m.csv"
   ```

2. **Check if domain is in top 1000:**
   ```bash
   grep "^[0-9]\{1,4\},yourdomain.com$" \
     "app/src/main/assets/whitelists/top-1m.csv"
   ```

3. **Check logs for loading:**
   ```bash
   adb logcat -s WhitelistManager | grep "Loaded"
   ```

### Problem: File Too Large

If your whitelist is very large (>100MB):

1. **Compress it:**
   ```bash
   gzip -c whitelist.csv > whitelist.csv.gz
   ```

2. **Update WhitelistManager to decompress** (if needed)

---

## CSV File Size Considerations

### Current Whitelist:
- Size: ~50-100 MB
- Domains: ~1,000,000+
- Top Brands: ~1000

### Your New Whitelist Should:
- ✅ Be in CSV format
- ✅ Have 1 domain per line
- ✅ Be reasonable size (<500MB)
- ✅ Follow the format: `rank,domain`

---

## Complete Replacement Commands

### Quick Replace (Copy & Paste):

```bash
# 1. Backup old whitelist
cp "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv" \
   "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv.backup"

# 2. Copy new whitelist (replace /path/to/your/whitelist.csv)
cp /path/to/your/whitelist.csv \
   "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv"

# 3. Verify
head -5 "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv"
wc -l "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD/app/src/main/assets/whitelists/top-1m.csv"

# 4. Rebuild
cd "/Users/sharonshalonmathew/Documents/ZeroThreatCore building CD"
./gradlew clean build

# 5. Reinstall
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

---

## Next Steps

1. **Prepare your new whitelist** in the CSV format
2. **Run the replacement commands** above
3. **Rebuild the app**
4. **Test with sample URLs**
5. **Monitor logs** to confirm whitelist is loaded

---

## If You Need Help

1. What's the **format** of your new whitelist file?
2. How many **domains** are in your new whitelist?
3. Do you have the file **ready to go**, or do you need help **preparing it**?

Let me know and I can help you complete the replacement! 🚀

