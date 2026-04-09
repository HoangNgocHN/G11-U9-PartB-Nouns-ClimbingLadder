# CHANGELOG: Add Sound Effects (Correct / Wrong)

## Yeu cau
- Chon dung: phat am thanh "ding" (to, ro rang)
- Chon sai: phat am thanh "buzzer" (to, ro rang)
- Am luong phai TO cho ca hai

---

## Qua trinh thinking

### 1. Doc code hien tai
- **Tool:** Read `game.js`
- **Nhan xet:** Function `handleAnswer()` xu ly dung/sai nhung KHONG co am thanh feedback. Chi co audio tu vung (playAudio) va animation.

### 2. Lua chon cong nghe
- **Van de:** Khong co file .mp3 sound effect trong project.
- **Phuong an 1:** Them file .mp3 → can download, them file, phuc tap.
- **Phuong an 2:** Web Audio API → tao am thanh truc tiep bang code, khong can file ngoai.
- **Quyet dinh:** Chon **Web Audio API** vi:
  - Khong can them file
  - Am thanh phat ngay lap tuc (khong delay load)
  - Kiem soat duoc tan so, am luong, kieu song
  - Tuong thich moi trinh duyet hien dai

### 3. Thiet ke am thanh

#### Correct sound (ding):
- **Loai song:** `sine` (am thanh me mai, de chiu)
- **Tan so:** 523 Hz (C5) → 784 Hz (G5) — 2 note lien tiep tao cam giac "thang"
- **Thoi gian:** 0.15s moi note, cach nhau 0.12s
- **Am luong (gain):** 0.6 (to, ro)

#### Wrong sound (buzzer):
- **Loai song:** `square` (am thanh gat, kho chiu — phu hop bao loi)
- **Tan so:** 180 Hz (tram, nhu tieng buzzer)
- **Thoi gian:** 0.35s
- **Am luong (gain):** 0.5 (to nhung khong qua choi tai)

### 4. Cac buoc sua code

#### Buoc 4.1: Them function `playSfx(type)` vao phan AUDIO
- **Vi tri:** Ngay truoc function `playAudio(src)` trong section `// ==================== AUDIO ====================`
- **Noi dung:**
  - Tao `AudioContext` (global, dung chung cho ca app)
  - Function `playSfx("correct")` → phat 2 note sine ascending
  - Function `playSfx("wrong")` → phat 1 note square tram
  - Tu dong `resume()` AudioContext neu browser treo (policy autoplay)

#### Buoc 4.2: Goi `playSfx("correct")` khi chon dung
- **Vi tri:** `handleAnswer()` → nhanh `if (isCorrect)`, dong dau tien
- **Tool:** Edit — them `playSfx("correct");` truoc `btnEl.classList.add("correct");`

#### Buoc 4.3: Goi `playSfx("wrong")` khi chon sai
- **Vi tri:** `handleAnswer()` → nhanh `else`, dong dau tien
- **Tool:** Edit — them `playSfx("wrong");` truoc `btnEl.classList.add("wrong");`

#### Buoc 4.4: Tang volume audio tu vung
- **Vi tri:** function `playAudio(src)`
- **Noi dung:** Them `currentAudio.volume = 1.0;` de dam bao audio tu vung cung to max

---

## Cong nghe su dung
| Cong nghe | Muc dich |
|-----------|----------|
| Web Audio API (`AudioContext`) | Tao am thanh feedback khong can file |
| `OscillatorNode` | Tao song am (sine cho ding, square cho buzzer) |
| `GainNode` | Dieu chinh am luong |
| Edit tool (Claude Code) | Sua file game.js |

## Files thay doi
- `game.js` — them playSfx(), goi trong handleAnswer()

## Ket qua
- Chon DUNG → nghe "ding ding" (2 note cao, vui)
- Chon SAI → nghe "bzzz" (1 note tram, gat)
- Ca hai deu TO va ro rang
