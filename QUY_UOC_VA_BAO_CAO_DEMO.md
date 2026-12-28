# Quy ước Dự án & Báo cáo Cách Chạy, Cách Demo — Mini Project 1 (`library`)

> Tài liệu này nằm ngoài thư mục `submission/` để giữ nguyên cấu trúc bài nộp sạch theo đúng yêu cầu chấm tự động của `check.mjs`.

---

## 1. Tổng quan sản phẩm đã hoàn thành

- **Đề đã chọn:** Đề 1 — **Quản lý thư viện câu lạc bộ Đọc sách (`library`)** (yêu cầu của chị Ngọc).
- **Lệnh hợp đồng (4 lệnh cố định):** `books`, `borrow`, `return`, `overdue` (đúng nguyên văn `docs/contract.md`).
- **Lệnh mở (chốt qua brainstorm & spec):** `search <từ khóa>` — tìm sách theo chuỗi con không phân biệt dấu tiếng Việt và chữ hoa thường trên cả tên sách (`name`) và tác giả (`author`), giữ thứ tự gốc trong `books.json`, hiển thị số bản còn kèm nhãn `(còn)` hoặc `(hết)`.
- **Phần Tầng Nâng cao đã bổ sung:** Bộ unit test riêng cho lệnh mới `test/search.test.js` (8 ca kiểm) và kiểm chứng ngày giả lập `TODAY=2026-12-23`.

### Cấu trúc thư mục bàn giao (`submission/`)

```text
submission/
├── library/                     # Git repo đầy đủ 10 commit theo đúng quy trình AIDD
│   ├── AGENTS.md                # File quy ước của repo (30 dòng có chữ <= 60)
│   ├── docs/
│   │   ├── contract.md          # Hợp đồng gốc (không sửa)
│   │   ├── specs/library.md     # Spec đã duyệt (28 tiêu chí, 5 dòng Ngoài phạm vi)
│   │   └── plans/library.md     # Plan 6 task nhỏ có Run/Expected cụ thể
│   ├── src/
│   │   ├── app.js               # Điểm vào CLI, hàm run(params) và USAGE
│   │   ├── store.js             # Đọc/ghi JSON qua APP_DATA (giữ nguyên)
│   │   ├── dates.js             # Hàm ngày UTC qua TODAY (giữ nguyên)
│   │   ├── helpers.js           # Chuẩn hóa mã, bỏ dấu, đếm bản còn, kiểm quá hạn
│   │   └── commands/
│   │       ├── borrow.js        # Lệnh borrow và 6 quy tắc kiểm lỗi theo thứ tự
│   │       ├── return.js        # Lệnh return (đúng hạn, trễ hạn, báo lỗi)
│   │       ├── overdue.js       # Lệnh overdue (sắp xếp hạn sớm trước)
│   │       └── search.js        # Lệnh mở search <từ khóa>
│   ├── data/                    # Dữ liệu gốc nguyên vẹn ở mọi commit
│   ├── scripts/try.js           # Chạy thử trên bản sao tạm với TODAY=2026-12-18
│   └── test/
│       ├── contract.test.js     # 18 ca test hợp đồng gốc (không sửa)
│       └── search.test.js       # 8 ca test bổ sung cho lệnh search
└── work-log.md                  # Nhật ký làm việc (AI-2), duyệt spec/plan & kiểm task (AI-0)
```

### Kết quả kiểm chứng đạt được

| Hạng mục kiểm tra | Kết quả | Chi tiết |
|---|---|---|
| Tự kiểm tổng thể (`node check.mjs`) | **25/25 mục đạt** | Đạt 100% mọi tiêu chí P1–P25 |
| Test hợp đồng công khai (`test/contract.test.js`) | **18/18 ca qua** | Không sửa tệp test gốc |
| Test tổng (`npm test`) | **26/26 ca qua** | 18 ca hợp đồng + 8 ca `test/search.test.js` |
| Tiêu chí chấp nhận trong spec chạy trên app | **28/28 đạt (100%)** | Vượt mức tối thiểu 80%, đủ 5 tiêu chí lệnh mở `search` |
| Kiểm tra lệnh `Run:` ở đúng commit từng task (H5) | **28/28 đạt (100%)** | Mỗi task tự chạy và khớp `Expected:` ngay tại commit của nó |
| Tỉ lệ phân bổ dòng mã `src/` theo task (H8) | **10.6% – 23.2% / task** | Không commit Task nào vượt ngưỡng 50% |
| Toàn vẹn dữ liệu `data/` & `git status` | **Sạch 100%** | `data/` không đổi ở mọi commit, `git status --short` rỗng |

---

## 2. Quy ước dự án (Conventions)

File quy ước chính thức của repo nằm tại `submission/library/AGENTS.md` (30 dòng có chữ, dưới giới hạn 60 dòng) và gồm đủ 4 mục bắt buộc:

### 2.1. Quy ước về lệnh chạy (`## Lệnh`)
- Kiểm thử tự động: `npm test`
- Chạy thử an toàn trên bản sao dữ liệu (`TODAY=2026-12-18`, không làm biến đổi `data/`):
  - `node scripts/try.js books`
  - `node scripts/try.js borrow S03 BD05`
  - `node scripts/try.js return PM004`
  - `node scripts/try.js overdue`
  - `node scripts/try.js search mang`
- Cú pháp chạy trực tiếp: `node src/app.js <lệnh> [tham số]`

### 2.2. Quy ước mã nguồn & hợp đồng (`## Quy ước code`)
- **Môi trường:** Node.js 18+ thuần, dùng CommonJS (`require` / `module.exports`), không cài thêm gói npm ngoài.
- **Truy cập dữ liệu:** Mọi thao tác đọc/ghi dữ liệu bắt buộc đi qua `readData(name)` và `writeData(name, data)` trong `src/store.js` để hỗ trợ biến môi trường `APP_DATA`.
- **Xử lý ngày tháng:** Mọi thao tác ngày bắt buộc dùng `today()`, `addDays()`, `daysBetween()`, `formatDate()` trong `src/dates.js` để hỗ trợ biến `TODAY` và chuẩn UTC.
- **Đầu ra & mã thoát:**
  - Thành công: in qua `console.log`, mã thoát `0`.
  - Lỗi người dùng: in đúng 1 dòng qua `console.error`, không in gì ra `stdout`, mã thoát `1`, **không thay đổi dữ liệu**.
- **Chuẩn hóa mã đầu vào:** Bỏ khoảng trắng hai đầu và không phân biệt hoa thường (`s03` → `S03`). Kết quả thành công in mã viết hoa theo dữ liệu; câu lỗi `Không có ...` in lại đúng chuỗi người dùng gõ (đã `trim`).
- **Thứ tự ưu tiên lỗi lệnh `borrow`:** (1) Thiếu tham số → (2) Không có sách → (3) Không có bạn đọc → (4) Bạn đọc có sách quá hạn → (5) Bạn đọc đang giữ 3 cuốn → (6) Sách hết bản.

### 2.3. Quy ước cấm (`## Không được làm`)
- Không sửa tay các tệp trong `data/` (`books.json`, `readers.json`, `loans.json`).
- Không sửa `test/contract.test.js`, `docs/contract.md`, `scripts/try.js`, `package.json`.
- Không chạy `npm install` hay thêm phụ thuộc ngoài.
- Không để agent tự chạy `git add` / `git commit`; luôn kiểm diff trước khi commit.
- Không sửa tệp spec đã duyệt `docs/specs/library.md` trong lúc lập trình các task.

### 2.4. Quy ước lịch sử Git (10 commit chuẩn)

```text
a51dc06 Khởi đầu: tệp phát library
8009363 Quy ước: AGENTS.md cho repo library
a1890cc Spec: duyệt spec library
8a735fb Plan: plan library
00aeb58 Task 1: chuẩn hóa dữ liệu dùng chung và lệnh books
28dcc0b Task 2: tạo phiếu mượn cơ bản và kiểm tra mã hợp lệ
9877dc3 Task 3: bổ sung ba quy định ràng buộc khi mượn sách
6d7786a Task 4: cài đặt lệnh trả sách return
5733016 Task 5: cài đặt lệnh tra cứu phiếu quá hạn overdue
9a5e51d Task 6: cài đặt lệnh mở search, unit test và cập nhật AGENTS.md
```

---

## 3. Hướng dẫn cách chạy (Run Guide)

### Yêu cầu môi trường
- **Node.js** từ `18.x` trở lên (đã kiểm chứng trên Node `v24.17.0`).
- **Git** (chạy trong Git Bash hoặc PowerShell).
- Không cần chạy `npm install`.

### 3.1. Chạy bộ kiểm tra tổng thể toàn bài (`check.mjs`)
Đứng tại thư mục gốc `session-09-mini-project`:

```bash
node check.mjs
```
Kết quả kỳ vọng: `Kết quả: 25/25 mục đạt`.

### 3.2. Chạy bộ test của ứng dụng (`npm test`)
Đứng tại thư mục repo `submission/library`:

```bash
cd submission/library
npm test
```
Kết quả kỳ vọng: `tests 26`, `pass 26`, `fail 0`.

### 3.3. Chạy thử từng lệnh qua `scripts/try.js` (an toàn, không đổi `data/`)

```bash
cd submission/library

# 1. Xem danh sách sách
node scripts/try.js books

# 2. Mượn sách (hợp lệ, hỗ trợ mã chữ thường)
node scripts/try.js borrow S03 BD05
node scripts/try.js borrow s03 bd05

# 3. Nối nhiều lệnh liên tiếp trên cùng bản sao bằng dấu +
node scripts/try.js borrow S03 BD05 + books

# 4. Trả sách (đúng hạn và trễ hạn)
node scripts/try.js return PM004
node scripts/try.js return PM003

# 5. Xem danh sách phiếu quá hạn
node scripts/try.js overdue

# 6. Tìm kiếm sách (lệnh mở)
node scripts/try.js search mang
node scripts/try.js search hung
node scripts/try.js search "du lieu"
node scripts/try.js search python
```

### 3.4. Chạy thử với ngày giả lập khác (`TODAY`)
- **Trong Git Bash:**
  ```bash
  TODAY=2026-12-23 node scripts/try.js overdue
  ```
- **Trong PowerShell:**
  ```powershell
  $env:TODAY='2026-12-23'; node scripts/try.js overdue; Remove-Item Env:TODAY
  ```
Kết quả kỳ vọng (ngày 23/12/2026): hiển thị 4 phiếu quá hạn gồm `PM003` (trễ 13 ngày), `PM009` (trễ 8 ngày), `PM008` (trễ 5 ngày), `PM002` (trễ 1 ngày).

> **Lưu ý quan trọng:** Tránh chạy trực tiếp `node src/app.js borrow ...` hoặc `return ...` khi chưa đặt `APP_DATA`, vì lệnh chạy trực tiếp sẽ ghi đè vào `data/loans.json` thật. Luôn dùng `node scripts/try.js` khi thử nghiệm và demo.

---

## 4. Kịch bản Demo từng bước (5–7 phút)

### Bước 1: Trình bày quy trình & lịch sử Git (~1.5 phút)
Mở terminal tại `submission/library` và chạy:

```bash
git log --oneline --reverse
git status --short
```

- Giới thiệu lần lượt 10 commit đúng thứ tự: `Khởi đầu` → `Quy ước` (`AGENTS.md`) → `Spec` (`docs/specs/library.md`, trạng thái `đã duyệt`) → `Plan` (`docs/plans/library.md`, 6 task nhỏ) → `Task 1` đến `Task 6` (mỗi task 1 commit riêng).
- Mở nhanh `submission/library/AGENTS.md` (30 dòng, đủ 4 phần) và `submission/work-log.md` (đủ 3 bảng: 13 lượt AI-2, 8 dòng duyệt AI-0, 6 dòng kiểm task khớp mã commit, và mục 4 chép đủ nguyên văn 13 lượt).

### Bước 2: Demo 4 lệnh hợp đồng & trường hợp biên (~2 phút)

```bash
# Danh sách 8 đầu sách kèm số bản còn
node scripts/try.js books

# Mượn hợp lệ + kiểm chứng giảm số bản còn (BD05 có PM008 hạn đúng hôm nay 18/12 nên chưa quá hạn)
node scripts/try.js borrow s03 bd05 + books

# Demo thứ tự ưu tiên lỗi: BD04 quá hạn & S02 hết bản -> báo lỗi quá hạn (4) trước hết bản (6)
node scripts/try.js borrow S02 BD04

# Demo thứ tự ưu tiên lỗi: BD03 đủ 3 cuốn & S02 hết bản -> báo lỗi 3 cuốn (5) trước hết bản (6)
node scripts/try.js borrow S02 BD03

# Demo trả phiếu quá hạn rồi mượn lại được ngay
node scripts/try.js return pm003 + borrow S05 BD04

# Demo tra cứu quá hạn & đổi ngày TODAY=2026-12-23
node scripts/try.js overdue
TODAY=2026-12-23 node scripts/try.js overdue
```

### Bước 3: Demo lệnh mở `search` giải quyết mong muốn của chị Ngọc (~1.5 phút)

```bash
# Tìm theo chủ đề không dấu, chữ thường -> báo rõ (còn)
node scripts/try.js search mang

# Tìm theo tên tác giả không dấu -> ra sách của thầy Hùng
node scripts/try.js search hung

# Tìm cụm nhiều từ khớp nhiều cuốn -> giữ thứ tự gốc, phân biệt rõ (hết) và (còn)
node scripts/try.js search "du lieu"

# Không có kết quả khớp (mã thoát 0) & thiếu từ khóa (mã thoát 1)
node scripts/try.js search python
node scripts/try.js search
```

### Bước 4: Demo kiểm chứng tự động (~1 phút)

```bash
# Trong submission/library
npm test

# Quay ra thư mục gốc session-09-mini-project
cd ../..
node check.mjs
```

Chỉ ra kết quả `26/26` test pass và `25/25 mục đạt` trên `check.mjs`.

---

## 5. Hướng dẫn nộp bài lên GitHub (theo Mục 6 trên Lark Wiki)

> Theo lưu ý cuối trang Lark Wiki: *"Tài liệu trong gói tải về ghi cách nộp khác thì làm theo mục này."* Cần tạo **2 repo GitHub Public** và nộp link repo thứ 2 lên LMS.

### Bước 1: Đẩy repo mã lên GitHub (`..._Code`)
1. Tạo repo **Public** trống trên GitHub (không tích README), ví dụ:
   `CNTT1_AIDD_MiniProject1_DuongPhucThinh_Code` *(thay lớp và họ tên của bạn)*.
2. Chạy lệnh trong thư mục `submission/library` (thay `<ten-tai-khoan>` và tên repo của bạn):
   ```bash
   cd submission/library
   git status
   git remote add github https://github.com/<ten-tai-khoan>/CNTT1_AIDD_MiniProject1_DuongPhucThinh_Code.git
   git push -u github --all
   ```
3. Mở repo trên GitHub kiểm tra đủ 10 commit giống `git log --oneline`.

### Bước 2: Tạo repo nộp bài (`CNTT1_AIDD_MiniProject1_DuongPhucThinh`)
1. Tạo repo **Public** thứ hai trên GitHub, ví dụ:
   `CNTT1_AIDD_MiniProject1_DuongPhucThinh`.
2. Tạo tệp `repo-link.md` chỉ chứa đúng 1 dòng là link repo mã ở Bước 1:
   ```text
   https://github.com/<ten-tai-khoan>/CNTT1_AIDD_MiniProject1_DuongPhucThinh_Code
   ```
3. Trên trang repo thứ hai, chọn **Add file → Upload files**, tải lên 2 tệp:
   - `submission/work-log.md`
   - `repo-link.md`
   Rồi bấm **Commit changes**.
4. Dán link repo thứ hai (`https://github.com/<ten-tai-khoan>/CNTT1_AIDD_MiniProject1_DuongPhucThinh`) vào ô nộp bài trên LMS.
