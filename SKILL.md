# Zip Skill - Package Skills for Distribution

**Purpose:** Package any OpenClaw skill folder into a clean, distributable ZIP file.

**Trigger:** `/zip skill`

## Workflow

**When user types `/zip skill`:**

**THE ONLY QUESTION:** "Which skill?"

**Then execute this process:**

```bash
# 1. Setup
SKILL_NAME="skill-name-here"  # from user
TEMP_DIR="/tmp/temp-zip-${SKILL_NAME}"
TARGET_DIR="${TEMP_DIR}/${SKILL_NAME}"
ZIP_PATH="${SKILL_NAME}-skill.zip"
WORKSPACE_SKILLS="/root/.openclaw/skills"

# 2. Clean and create temp structure
rm -rf "${TEMP_DIR}"
mkdir -p "${TARGET_DIR}"

# 3. Copy skill folder
cp -r "${WORKSPACE_SKILLS}/${SKILL_NAME}"/* "${TARGET_DIR}/"

# 4. Create zip
cd "${TEMP_DIR}"
zip -r "${ZIP_PATH}" "${SKILL_NAME}"
mv "${ZIP_PATH}" /root/.openclaw/workspace/

# 5. Clean up temp
cd /root/.openclaw/workspace
rm -rf "${TEMP_DIR}"

echo "✅ Created ${ZIP_PATH}"
```

**Then provide the zip file to the user**

## Critical Rules

- ✅ Use temp folder structure
- ✅ Copy skill INTO temp folder first
- ✅ Clean up temp after
- ✅ NEVER compress directly from skills/ folder

## Result

Clean single-folder zip that works on Windows, Mac, Linux.

When extracted, the zip contains:
```
skill-name/
  ├── SKILL.md
  ├── scripts/
  └── other files...
```

## Example Usage

**User:** `/zip skill`  
**Agent:** "Which skill?"  
**User:** "weather"  
**Agent:** *executes process, creates weather-skill.zip, provides download*

## Why This Works

- **Temp folder structure** - Ensures clean single-folder extraction
- **Works on all devices** (Windows, Mac, Linux)
- **Clean up** - No leftover temp files
- **Optimal compression** - Smaller file size

## What NOT to Do

❌ Don't compress directly from skills folder  
❌ Don't skip temp folder  
❌ Don't leave temp files behind

---

**Created:** 2026-05-12  
**Last Updated:** 2026-05-12  
**Version:** 1.0