# UI UX Pro Max ฉบับภาษาไทย (Kruoop TH Fork)

สกิล AI ช่วยออกแบบ UI/UX ระดับมืออาชีพจาก **NextLevelBuilder** เวอร์ชัน Fork ที่อัปเกรดให้ **เข้าใจคำสั่งภาษาไทย และออกแบบหน้าเว็บ/แอปภาษาไทยได้สวยและถูกต้องขึ้น** ทั้ง 7 สกิล ใช้ได้กับ Claude Code, Cursor, Windsurf, GitHub Copilot, Codex, Gemini CLI และ agent อื่นที่รองรับมาตรฐาน Agent Skills

> **เครดิตต้นทาง (Upstream Attribution):**
> พัฒนาต้นทางโดย **NextLevelBuilder** ที่ [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · เว็บไซต์ต้นทาง [uupm.cc](https://uupm.cc) · สัญญาอนุญาต **MIT License** (ดู [LICENSE](LICENSE))
> เวอร์ชันนี้เป็น **Thai-Enhanced Fork** โดยทีม **BoomBigNose / Kruoop** ([kruoop.com/skills](https://kruoop.com/skills/ui-ux-pro-max-skill-thai)) ที่ [kruoop-th/ui-ux-pro-max-skill](https://github.com/kruoop-th/ui-ux-pro-max-skill)
> README ต้นฉบับภาษาอังกฤษ: [README.en.md](README.en.md)

---

## สิ่งที่อัปเกรดในเวอร์ชันภาษาไทย

1. **วลีไทยใน `description` ของครบ 7 สกิล** เช่น "ออกแบบหน้าเว็บ", "เลือกสี", "ออกแบบโลโก้", "ทำแบนเนอร์", "ทำสไลด์", "ทำ Dark Mode" ทำให้ agent หยิบสกิลที่ถูกตัวมาใช้เองเมื่อเราสั่งเป็นภาษาไทย (ต้นฉบับมีแต่วลีอังกฤษ) วลีไทยของสกิลหลักถูกใส่ในเทมเพลตของ CLI ครบทั้ง 26 แพลตฟอร์มด้วย
2. **คู่มือ `THAI.md` ประจำทุกสกิล** อธิบายเป็นไทยว่าสกิลทำอะไร ใช้ตอนไหน วิธีเรียก และตัวอย่างคำสั่งไทย 3 แบบ พร้อมบรรทัดใน `SKILL.md` ที่สั่งให้ agent อ่านไฟล์นี้เมื่อผู้ใช้คุยไทยหรือหน้าเว็บมีข้อความไทย
3. **กติกาออกแบบสำหรับภาษาไทย** ฟอนต์ต้องมีชุดอักษรไทย (Noto Sans Thai / IBM Plex Sans Thai / Sarabun), `line-height` อย่างน้อย 1.6, ห้าม `letter-spacing` กับข้อความไทย, ตั้ง `<html lang="th">`, เผื่อความกว้างปุ่มและเมนูสำหรับข้อความไทย, รูปแบบเงิน `฿1,290`, วันที่ และที่อยู่แบบไทย และใช้ข้อมูลสมมติตาม PDPA
4. **เตือนเรื่องฟอนต์ที่ไม่มีอักษรไทย** ฐานข้อมูลติดป้ายเป็นอังกฤษ ถ้าค้นด้วยคำไทยล้วน ผลอาจได้ฟอนต์ละติน เช่น ค้น `"ร้านสปา" --design-system` ได้ Outfit / Work Sans ซึ่งไม่มีชุดอักษรไทย คู่มือไทยจึงบอกให้ agent แปลคำค้นเป็นอังกฤษ และตรวจ subset ของฟอนต์ทุกครั้งเมื่องานเป็นภาษาไทย
5. **ข้อความไทยบนภาพ** คู่มือของสกิล `design` และ `banner-design` แนะนำให้วางข้อความไทยทับด้วย HTML/CSS หรือโปรแกรมแต่งภาพ เมื่อเครื่องมือสร้างภาพใส่ตัวอักษรไทยได้ไม่ถูกต้อง

โค้ด คำสั่งค้นหา สคริปต์ และฐานข้อมูลของต้นฉบับ **ไม่ได้ถูกแก้** ทุกอย่างทำงานเหมือนเดิม

---

## สกิลในชุดนี้ (7 สกิล)

| สกิล | ทำอะไร | คู่มือไทย |
|------|--------|-----------|
| **ui-ux-pro-max** | สกิลหลัก: ค้นสไตล์ สี ฟอนต์ กฎ UX และสร้าง Design System | [THAI.md](.claude/skills/ui-ux-pro-max/THAI.md) |
| **design** | โลโก้ ชุด CI แบนเนอร์ ไอคอน ภาพโซเชียล และสไลด์ | [THAI.md](.claude/skills/design/THAI.md) |
| **design-system** | Design Token สามชั้น สเปกคอมโพเนนต์ และสไลด์ที่ใช้ token | [THAI.md](.claude/skills/design-system/THAI.md) |
| **ui-styling** | เขียน UI ด้วย shadcn/ui + Tailwind CSS, responsive, dark mode | [THAI.md](.claude/skills/ui-styling/THAI.md) |
| **slides** | สไลด์นำเสนอ HTML เชิงกลยุทธ์พร้อมกราฟ Chart.js | [THAI.md](.claude/skills/slides/THAI.md) |
| **banner-design** | แบนเนอร์ ปก และภาพโฆษณาหลายขนาด | [THAI.md](.claude/skills/banner-design/THAI.md) |
| **brand** | อัตลักษณ์แบรนด์ โทนเสียง และคู่มือแบรนด์ | [THAI.md](.claude/skills/brand/THAI.md) |

ข้อมูลในฐานข้อมูลของสกิลหลัก (ตามต้นฉบับ): 80 Searchable UI Styles (51 active) · 194 Color Palettes · 74 Font Pairings · 25 Chart Types · 141 UX Guidelines · 194 Reasoning Rules

---

## วิธีติดตั้งฉบับภาษาไทย

> **สำคัญ:** ตัวติดตั้งบน npm (`ui-ux-pro-max-cli` / `uipro init` / `npx ui-ux-pro-max-cli`) มาจากแพ็กเกจของต้นฉบับ จึงได้ **ฉบับภาษาอังกฤษ** ไม่ใช่ฉบับไทยนี้ ถ้าต้องการฉบับภาษาไทย ให้ติดตั้งจาก repo นี้ตามวิธีด้านล่าง และ **อย่าติดตั้งคู่กับชุดต้นฉบับ** เพราะชื่อสกิลซ้ำกัน

### Claude Code (Plugin Marketplace)

```text
/plugin marketplace add kruoop-th/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

### GitHub CLI

```bash
gh skill install kruoop-th/ui-ux-pro-max-skill .claude/skills/ui-ux-pro-max
```

ถ้าต้องการสกิลพี่น้องอีก 6 ตัว ให้คัดลอกทั้งโฟลเดอร์ `.claude/skills/` จาก repo นี้ไปไว้ในโปรเจกต์ (ดูวิธีคัดลอกด้านล่าง)

### Cursor, Codex, Gemini CLI, Windsurf, Copilot และอื่น ๆ (คัดลอกจาก repo)

```bash
git clone https://github.com/kruoop-th/ui-ux-pro-max-skill.git
cd ui-ux-pro-max-skill
# คัดลอกสกิลทั้ง 7 ตัวไปยังโฟลเดอร์สกิลของ agent ที่ใช้ เช่น Claude Code:
mkdir -p /path/to/your/project/.claude/skills
cp -R .claude/skills/* /path/to/your/project/.claude/skills/
```

โฟลเดอร์สกิลของแต่ละ agent ดูได้จาก README ต้นฉบับ เช่น Cursor ใช้ `.cursor/skills/`, Codex ใช้ `.agents/skills/`, Gemini CLI ใช้ `.gemini/skills/`

### สิ่งที่ต้องมี

สคริปต์ค้นหาใช้ **Python 3** (ใช้เฉพาะ standard library ไม่ติดตั้งแพ็กเกจเพิ่มและไม่ต่อเน็ต) ตรวจด้วย `python3 --version`

---

## ตัวอย่างคำสั่งภาษาไทย

```text
ออกแบบหน้า Landing สำหรับร้านสปา โทนสงบ พรีเมียม ใช้ข้อความภาษาไทยทั้งหมด
ช่วยเลือกสีและฟอนต์ให้แอปจองคิวคลินิก แล้วทำ Design System เก็บไว้ในโปรเจกต์
รีวิว UX หน้าชำระเงินของเว็บนี้ บอกจุดที่ควรแก้เป็นภาษาไทย
ออกแบบโลโก้ร้านกาแฟไทยสไตล์มินิมอล ใช้โทนน้ำตาลครีม
ทำปกเพจ Facebook ร้านขนมไทย ขนาด 820x312 ข้อความภาษาไทย
```

ในโหมดคำสั่ง ให้ขึ้นต้นด้วย `/ui-ux-pro-max`

---

## ข้อควรทราบ

- ไฟล์คำสั่งหลัก SKILL.md คงเป็นภาษาอังกฤษตามต้นฉบับ เพื่อให้พฤติกรรมเหมือนต้นฉบับ ภาษาไทยเพิ่มผ่าน description, บรรทัดชี้ไป THAI.md และคู่มือ THAI.md
- ตัวติดตั้ง CLI ที่ build จาก source ของ repo นี้จะได้วลีไทยใน description แต่ไม่ได้คัดลอกไฟล์ `THAI.md` ของสกิลหลักไปด้วย ส่วนการติดตั้งผ่าน Plugin Marketplace หรือการคัดลอกโฟลเดอร์ `.claude/skills/` จะได้ครบ
- คุณภาพผลลัพธ์ขึ้นอยู่กับโมเดล AI ที่ใช้
- หากต้องการสนับสนุนผู้พัฒนาต้นฉบับ ดูช่องทางใน [README.en.md](README.en.md)

## License

MIT License ตามต้นฉบับ ดู [LICENSE](LICENSE) · © 2024 Next Level Builder
