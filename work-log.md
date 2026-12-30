# Nhật ký Mini project 1

Đề đã chọn (`library`, `expenses` hoặc `room-booking`): library
Bản Antigravity: Antigravity IDE
Mô hình agent đã dùng: Gemini
Preset quyền (Settings > General > Global Permissions > Permission preset): Request Review
Hết hạn mức (nếu có, ghi từ lượt nào, phần nào tự làm): Không

## 1. Nhật ký làm việc với agent (AI-2)

| Lượt | Bước | Mình gửi gì (tóm tắt) | Agent đáp: hỏi gì, đề xuất gì, làm gì | Quyết định chốt |
|---|---|---|---|---|
| 1 | Brainstorm | Gửi nguyên văn lời giao mở hỏi đáp đề `library`. | Đọc `docs/contract.md`, `AGENTS.md`, `data/*.json` và hỏi câu 1: Nên tìm theo trường nào (tên sách, tác giả hay cả hai) và có hỗ trợ gõ không dấu, chữ thường không? Khuyên tìm cả tên sách và tác giả, bỏ dấu và không phân biệt hoa thường. | Tìm trên cả tên sách và tác giả, khớp chuỗi con không phân biệt dấu và chữ hoa thường. |
| 2 | Brainstorm | Trả lời ngắn theo tin chị Ngọc: tìm cả chủ đề (tên sách) và tác giả, hỗ trợ không dấu chữ thường. | Hỏi câu 2: Kết quả tìm kiếm cần hiển thị thông tin gì, có ghi rõ còn/hết bản hay cần phân trang, sắp xếp không? Khuyên giữ thứ tự gốc trong `books.json`, in số bản còn kèm nhãn `(còn)` / `(hết)`, không phân trang. | Giữ thứ tự trong `books.json`, không phân trang hay sắp xếp, in số bản còn kèm nhãn `(còn)` hoặc `(hết)`. |
| 3 | Brainstorm | Trả lời ngắn: hiển thị rõ còn hay hết bản, không cần phân trang hay sắp xếp. | Hỏi câu 3: Khi không tìm thấy sách hoặc thiếu từ khóa xử lý thế nào, và có cần thêm lệnh thêm/sửa sách không? Khuyên không thấy in thông báo mã thoát 0, thiếu từ khóa báo cách dùng mã thoát 1, không làm lệnh thêm/sửa sách. | Không tìm thấy in câu thông báo mã thoát 0; thiếu từ khóa báo cách dùng mã thoát 1; chưa làm lệnh thêm/sửa sách. |
| 4 | Brainstorm | Trả lời ngắn: chốt cách xử lý không thấy và thiếu từ khóa; thêm/sửa sách chị Ngọc tự sửa tệp. | Nêu 3 cách làm (cách 1: lệnh `search <từ khóa>` riêng; cách 2: cờ `--query` vào `books`; cách 3: tách 2 lệnh theo tên và tác giả), khuyên cách 1, trình bày lại toàn bộ thiết kế và hỏi: "Điều gì sai hoặc còn thiếu?" | Chọn cách 1 thêm lệnh `search <từ khóa>` riêng biệt, chốt thiết kế. |
| 5 | Brainstorm | Xác nhận thiết kế đúng, yêu cầu ghi spec vào `docs/specs/library.md`. | Tạo tệp `docs/specs/library.md` với trạng thái chờ duyệt, đủ User story, Tiêu chí chấp nhận và Ngoài phạm vi, không sửa tệp khác và dừng lại. | Đã có bản nháp `docs/specs/library.md`, chuyển sang tự duyệt AI-0. |
| 6 | Plan | Gửi nguyên văn lời giao lập plan cho `docs/specs/library.md` ở hội thoại mới. | Đọc spec đã duyệt, `docs/contract.md`, `AGENTS.md`, tạo `docs/plans/library.md` chia thành 6 task nhỏ kèm `Files`, `Interfaces`, `Run`/`Expected` rồi dừng. | Chốt khung plan 6 task, chuyển sang tự duyệt AI-0. |
| 7 | Task 1 | Giao làm Task 1 trong `docs/plans/library.md` ở hội thoại mới. | Tạo `src/helpers.js` và sửa `src/app.js` cho lệnh `books`; chạy `node scripts/try.js books` và `node scripts/try.js delete-all`, báo đạt và dừng. | Hoàn thành Task 1 sau khi tự kiểm diff và chạy thử. |
| 8 | Task 2 | Giao làm Task 2 trong `docs/plans/library.md` ở hội thoại mới. | Tạo `src/commands/borrow.js` và nối vào `src/app.js`; chạy 6 lệnh `borrow` cơ bản qua `scripts/try.js`, báo đạt và dừng. | Hoàn thành Task 2 sau khi tự kiểm diff và chạy thử. |
| 9 | Task 3 | Giao làm Task 3 trong `docs/plans/library.md` ở hội thoại mới. | Bổ sung `isOverdueLoan`, `getActiveLoansByReader`, `hasOverdueLoan` vào `src/helpers.js` và 3 quy định kiểm lỗi 4→5→6 trong `src/commands/borrow.js`, chạy 6 lệnh kiểm và dừng. | Hoàn thành Task 3 sau khi tự kiểm thứ tự ưu tiên lỗi. |
| 10 | Task 4 | Giao làm Task 4 trong `docs/plans/library.md` ở hội thoại mới. | Tạo `src/commands/return.js` và nối vào `src/app.js`; chạy 7 lệnh `return` (đúng hạn, đúng ngày hạn, trễ hạn, lỗi), báo đạt và dừng. | Hoàn thành Task 4 sau khi tự kiểm diff và chạy thử. |
| 11 | Task 5 | Giao làm Task 5 trong `docs/plans/library.md` ở hội thoại mới. | Tạo `src/commands/overdue.js` và nối vào `src/app.js`; chạy `overdue`, `return` hết phiếu quá hạn và `npm test` đạt 18/18 ca rồi dừng. | Hoàn thành Task 5, toàn bộ 18 ca test hợp đồng qua. |
| 12 | Task 6 | Giao làm Task 6 trong `docs/plans/library.md` ở hội thoại mới. | Tạo `src/commands/search.js`, cập nhật `src/app.js` và `AGENTS.md`, tạo `test/search.test.js` (7 ca); chạy các lệnh `search` và `npm test` rồi dừng. | Phát hiện thiếu ca kiểm từ khóa chỉ có khoảng trắng trong `test/search.test.js`. |
| 13 | Task 6 | Gửi lượt `Còn lỗi:` yêu cầu bổ sung kiểm từ khóa toàn khoảng trắng vào `test/search.test.js` và chạy lại lệnh kiểm. | Cập nhật `test/search.test.js` thêm ca thứ 8 kiểm `search "   "` trả mã thoát 1 và câu cách dùng, chạy lại `npm test` đạt 26/26 ca rồi dừng. | Hoàn thành Task 6 sau khi tự kiểm diff và chạy `npm test`. |

## 2. Duyệt spec và plan (AI-0)

| STT | Tài liệu | Chỗ | Quyết định | Lý do |
|---|---|---|---|---|
| 1 | Spec | Tiêu chí 1–4 (`books`, `borrow` hợp lệ và mã chữ thường) | Giữ | Đối chiếu `docs/contract.md` mục 1, 3.1, 3.2 và `data/loans.json`: `BD05` có `PM008` hạn đúng 18/12/2026 nên chưa quá hạn, mượn `S03` tạo `PM010` hạn `01/01/2027` đúng quy định 14 ngày. |
| 2 | Spec | Tiêu chí 6–7 (lỗi không có sách, không có bạn đọc) | Sửa | Đổi dữ liệu thử sang mã viết thường `s99` và `bd09` để phủ quy định mục 1 hợp đồng: câu lỗi `Không có ...` phải in lại đúng chữ người dùng gõ đã bỏ khoảng trắng hai đầu. |
| 3 | Spec | Tiêu chí 11–12 (thứ tự ưu tiên lỗi khi mượn) | Sửa | Bổ sung rõ hai ca giao nhau `borrow S02 BD04` (quá hạn trước hết bản) và `borrow S02 BD03` (đủ 3 cuốn trước hết bản) theo đúng bảng thứ tự 1–6 của `docs/contract.md`. |
| 4 | Spec | Tiêu chí 15 (`return PM008` đúng ngày hạn) | Sửa | Bổ sung ca biên trả đúng ngày `due_date` (`2026-12-18`) để khẳng định không bị gắn hậu tố `(trễ ... ngày)` theo mục 2 và 3.3 của hợp đồng. |
| 5 | Spec | Tiêu chí 24–28 (`search`) và mục Ngoài phạm vi | Giữ | Phủ đủ tin nhắn chị Ngọc (tìm không dấu theo chủ đề và tác giả, báo `(còn)`/`(hết)`, giữ thứ tự gốc, không làm lệnh thêm/sửa sách hay phân trang). |
| 6 | Spec | Dòng tiêu đề trạng thái duyệt | Sửa | Cập nhật từ `(chờ) · chờ duyệt` thành `Người duyệt: Dương Phúc Thịnh · Trạng thái: đã duyệt` sau khi đọc kiểm toàn bộ spec. |
| 7 | Plan | Thứ tự phụ thuộc Task 1 → Task 6 | Giữ | Task 1 tạo `src/helpers.js`, Task 2–6 chỉ dùng hàm từ các task đứng trước và tệp có sẵn (`src/store.js`, `src/dates.js`), không task nào ôm cả app. |
| 8 | Plan | Lệnh kiểm `Run:`/`Expected:` của Task 3 và Task 6 | Sửa | Bổ sung đủ lệnh `borrow S02 BD04`, `borrow S02 BD03` ở Task 3 và đối chiếu khớp số ca `26/26` của `npm test` ở Task 6 để plan phủ 100% tiêu chí spec và khớp quy ước không tự commit. |

## 3. Kiểm từng task (AI-0)

| Task | Commit | Ai làm | Lệnh kiểm đã chạy | Kết quả | Quyết định | Ghi chú |
|---|---|---|---|---|---|---|
| Task 1 | `00aeb58` | Agent | `node scripts/try.js books`, `node scripts/try.js delete-all`, `npm test` | `books` in đủ 8 sách đúng số bản còn (mã thoát 0); `delete-all` in `Cách dùng:` (mã thoát 1); `npm test` 4/18 ca qua | Giữ | Đọc diff `src/helpers.js` và `src/app.js`: chỉ dùng `readData`, không đổi `data/` hay tệp cấm. |
| Task 2 | `28dcc0b` | Agent | `node scripts/try.js borrow S03 BD05`, `node scripts/try.js borrow s03 bd05`, `node scripts/try.js borrow S03 BD05 + books`, `node scripts/try.js borrow s99 BD01` | Tạo `PM010` hạn `01/01/2027`, giảm `S03` còn `1/3`, giữ nguyên chữ `s99` trong câu lỗi | Giữ | Đọc diff `src/commands/borrow.js`: dùng `today()`, `addDays()`, `writeData()`, mã phiếu tăng từ `PM009` lên `PM010`. |
| Task 3 | `9877dc3` | Agent | `node scripts/try.js borrow S05 BD04`, `node scripts/try.js borrow S03 BD03`, `node scripts/try.js borrow S02 BD04`, `node scripts/try.js borrow S02 BD03`, `node scripts/try.js borrow S02 BD05 + books` | Đúng cả 3 câu lỗi và thứ tự ưu tiên 4 → 5 → 6; dữ liệu giữ nguyên khi báo lỗi | Giữ | Đọc diff `src/helpers.js` và `src/commands/borrow.js`: `due_date < currentDate` không tính phiếu đến hạn hôm nay là quá hạn. |
| Task 4 | `6d7786a` | Agent | `node scripts/try.js return PM004`, `node scripts/try.js return PM008`, `node scripts/try.js return PM003`, `node scripts/try.js return pm003 + borrow S05 BD04`, `node scripts/try.js return PM001` | Đúng hạn không có trễ, `PM003` báo `(trễ 8 ngày)` và mở khóa cho `BD04` mượn `PM010`, `PM001` báo đã trả `02/12/2026` | Giữ | Đọc diff `src/commands/return.js`: dùng `daysBetween`, `formatDate`, `writeData`, `git status` sạch ngoài `src/`. |
| Task 5 | `5733016` | Agent | `node scripts/try.js overdue`, `node scripts/try.js return PM003 + return PM009 + overdue`, `TODAY=2026-12-23 node scripts/try.js overdue`, `npm test` | `overdue` in `PM003` (trễ 8 ngày) rồi `PM009` (trễ 3 ngày); thử `TODAY=2026-12-23` thêm `PM008` và `PM002` đúng; `npm test` 18/18 pass | Giữ | Đọc diff `src/commands/overdue.js`: sắp xếp theo `due_date` rồi `code`, tất cả 18 ca hợp đồng qua. |
| Task 6 | `9a5e51d` | Agent | `node scripts/try.js search mang`, `node scripts/try.js search hung`, `node scripts/try.js search "du lieu"`, `node scripts/try.js search python`, `node scripts/try.js search "   "`, `npm test` | Đủ 5 tiêu chí `search` đạt; `search "   "` báo cách dùng mã thoát 1; `npm test` 26/26 pass; `AGENTS.md` 30 dòng có chữ | Sửa | Gửi lượt `Còn lỗi:` bổ sung ca kiểm từ khóa toàn khoảng trắng trong `test/search.test.js`; kiểm diff xác nhận không sửa `data/` và `test/contract.test.js`. |

## 4. Yêu cầu đã gửi

### Lượt 1
Mình muốn hỏi đáp trước khi làm, chưa viết code. Repo đã có hợp đồng 4 lệnh trong docs/contract.md (giữ nguyên, không đổi) và file quy ước AGENTS.md. Yêu cầu của chị Ngọc: "Thư viện câu lạc bộ đang ghi mượn trả bằng sổ tay, cuối tuần chị dò sổ mới biết ai giữ sách quá hạn. Em làm giúp chị chương trình mượn, trả sách theo quy định của câu lạc bộ. À, các bạn hay nhắn hỏi thư viện có sách về chủ đề này chủ đề kia không, chị toàn phải mở sổ dò từng dòng."
Hãy đọc dự án rồi hỏi mình từng câu một về phần chưa rõ, mỗi câu kèm vài phương án và phương án bạn khuyên. Dừng lại chờ mình trả lời; mình trả lời ngắn.
Khi đã đủ, nêu các cách làm kèm đề xuất để mình chọn, rồi trình bày lại thiết kế; cuối phần trình bày hỏi "Điều gì sai hoặc còn thiếu?".
Chỉ khi mình xác nhận mới ghi spec vào docs/specs/library.md. Dưới tiêu đề ghi một dòng "Người duyệt: (chờ) · Trạng thái: chờ duyệt". Ba mục: User story ("Là ..., mình muốn ..., để ..."); Tiêu chí chấp nhận (đánh số; mỗi tiêu chí ghi lệnh node scripts/try.js trong dấu backtick → kết quả in ra đúng từng chữ trong dấu backtick → mã thoát; có cả trường hợp lỗi); Ngoài phạm vi.
Không sửa tệp nào khác, không commit. Ghi spec xong thì dừng, chưa lập plan.

### Lượt 2
Tìm trên cả tên sách và tác giả để chị Ngọc gõ một chữ là ra cả chủ đề lẫn sách theo thầy cô. Hỗ trợ gõ không dấu và chữ thường.

### Lượt 3
Giữ đúng thứ tự trong danh sách sách, không cần phân trang hay sắp xếp. Mỗi dòng kết quả in luôn số bản còn kèm nhãn (còn) hoặc (hết) để chị trả lời ngay.

### Lượt 4
Không tìm thấy thì in thông báo không có sách khớp với từ khóa, mã thoát 0. Thiếu từ khóa thì in cách dùng, mã thoát 1. Chưa cần lệnh thêm hay sửa sách vì chị tự sửa tệp.

### Lượt 5
Đúng rồi, không thiếu gì. Chốt cách 1 thêm lệnh search riêng, ghi spec vào docs/specs/library.md.

### Lượt 6
Lập plan cho spec đã duyệt docs/specs/library.md (mình đã sửa trực tiếp trong tệp và đã commit). Đọc lại spec, docs/contract.md và AGENTS.md rồi lưu plan vào docs/plans/library.md.
Đầu plan ghi một dòng **Spec:** `docs/specs/library.md`. Chia thành các task nhỏ, mỗi task có tiêu đề "### Task N: tên", mục **Files:** (Create hoặc Modify từng tệp), mục **Interfaces:** (Consumes chỉ nhắc task đứng trước; Produces), rồi các bước. Task nào cũng có dòng Run: với lệnh trong dấu backtick và dòng Expected: với kết quả cụ thể; không viết "chạy ổn", "đảm bảo...". Mỗi tiêu chí của spec phải có lệnh kiểm ở một task nào đó. Bước cuối của mỗi task là dừng để mình đọc diff, không có bước commit.
Không viết mã, không sửa tệp nào khác, không commit. Viết plan xong thì dừng, chưa làm theo plan.

### Lượt 7
Làm Task 1 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 8
Làm Task 2 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 9
Làm Task 3 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 10
Làm Task 4 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 11
Làm Task 5 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 12
Làm Task 6 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 13
Còn lỗi: bộ test `test/search.test.js` chưa có ca kiểm trường hợp nhập từ khóa chỉ gồm khoảng trắng (`node scripts/try.js search "   "` phải báo lỗi cách dùng, mã thoát 1). Sửa đúng chỗ đó, chạy lại lệnh kiểm, không làm thêm việc khác.
