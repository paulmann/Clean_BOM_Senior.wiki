# Troubleshooting Guide

## 🔧 Solutions to Common Issues

This guide covers 12 common problems and their solutions.

---

## Problem 1: Nothing Happens

**Symptoms:**
- Script runs but shows no output
- No files are cleaned
- No error messages

**Solution:**

```bash
# Check with verbose mode
./clean-bom-senior.sh --verbose /path

# Verify path exists
ls -la /path

# Check permissions
test -r /path && echo "Readable" || echo "Not readable"
test -w /path && echo "Writable" || echo "Not writable"
```

**If still nothing:** Path may be empty or no files with BOM.

---

## Problem 2: Permission Denied

**Symptoms:**
```
Permission denied
```

**Solution:**

```bash
# Make script executable
chmod +x clean-bom-senior.sh

# Run with proper permissions
./clean-bom-senior.sh /path

# If still denied, check directory permissions
chmod 755 /path
```

---

## Problem 3: Script Not Found

**Symptoms:**
```
command not found: ./clean-bom-senior.sh
```

**Solution:**

```bash
# Verify script exists
ls -la clean-bom-senior.sh

# Make executable
chmod +x clean-bom-senior.sh

# Run with bash explicitly
bash clean-bom-senior.sh /path

# Or use full path
/home/user/clean-bom-senior.sh /path
```

---

## Problem 4: BOM Still Present

**Symptoms:**
- Script runs without errors
- But BOM still detected after

**Solution:**

```bash
# Run again with verbose
./clean-bom-senior.sh --verbose /path

# Check file is being detected
hexdump -C file.txt | head

# Try with explicit file type
./clean-bom-senior.sh --file-type text /path

# Force processing
./clean-bom-senior.sh --force /path
```

---

## Problem 5: Git Shows All Files Modified

**Symptoms:**
```
git status
# Everything shows as modified
```

**Solution:**

Probably CRLF line endings (Windows):  

```bash
# Fix line endings
./clean-bom-senior.sh --fix-crlf /path

# Configure Git
git config core.safecrlf false

# Update .gitattributes
echo '* text eol=lf' >> .gitattributes
```

---

## Problem 6: Performance Issues

**Symptoms:**
- Script is very slow
- Takes minutes to process

**Solution:**

```bash
# Exclude large directories
./clean-bom-senior.sh --exclude vendor,node_modules,dist /path

# Process only specific type
./clean-bom-senior.sh --file-type php /path

# Check filesystem performance
time ./clean-bom-senior.sh /path
```

---

## Problem 7: PHP Error

**Symptoms:**
```
Warning: Cannot modify header information - headers already sent
```

**Solution:**

BOM in PHP file is being output:  

```bash
# Clean BOM from PHP files
./clean-bom-senior.sh --file-type php /path

# Verify file
hexdump -C file.php | head

# Should NOT show EF BB BF at start
```

---

## Problem 8: JSON Parse Error

**Symptoms:**
```
SyntaxError: Unexpected token
```

**Solution:**

BOM in JSON file:  

```bash
# Clean JSON files
./clean-bom-senior.sh --file-type json /path

# Verify with jq
jq . file.json

# Should parse without error
```

---

## Problem 9: Script Execution Fails

**Symptoms:**
```
bash: /bin/bash\r: command not found
```

**Solution:**

BOM + CRLF in shebang:  

```bash
# Fix both issues
./clean-bom-senior.sh --fix-crlf /path

# Make scripts executable
chmod +x script.sh

# Test
./script.sh
```

---

## Problem 10: Backup Files Not Created

**Symptoms:**
- No `.bak` files after `--backup` option

**Solution:**

```bash
# Use --backup flag
./clean-bom-senior.sh --backup /path

# Verify backups exist
find /path -name '*.bak' -type f

# Check permissions
ls -la /path/*.bak
```

---

## Problem 11: Dry-run Different from Actual

**Symptoms:**
- `--dry-run` shows different results than actual run

**Solution:**

```bash
# Run again
./clean-bom-senior.sh /path

# Files may have changed between runs
# Or concurrent modifications

# Compare before and after
before=$(./clean-bom-senior.sh --dry-run /path)
./clean-bom-senior.sh /path
after=$(./clean-bom-senior.sh --dry-run /path)
```

---

## Problem 12: Can't Modify Files

**Symptoms:**
```
Permission denied (write)
```

**Solution:**

```bash
# Check file ownership
ls -la /path/file.php

# Change ownership if needed
sudo chown $USER:$USER /path/file.php

# Make writable
chmod 644 /path/file.php

# Or entire directory
chmod -R 755 /path
```

---

## Diagnostic Tools

### Check Script Version

```bash
head -5 clean-bom-senior.sh
```

### Detect BOM

```bash
# Show if file has BOM
od -x -N 6 file.txt

# Show first bytes
hexdump -C file.txt | head

# Using file command
file -i file.txt
```

### Test Dry-run

```bash
./clean-bom-senior.sh --dry-run --verbose /path
```

### Verify Changes

```bash
hexdump -C file.txt | head
```

---

## Getting Help

**Check script help:**
```bash
./clean-bom-senior.sh --help
```

**View full documentation:**
- [Home](Home)
- [Quick Start Guide](Quick-Start-Guide)
- [Command-Line Reference](Command-Line-Reference)
- [FAQ](FAQ)

---

*Most issues are resolved with `--verbose`, `--dry-run`, or proper permissions.*