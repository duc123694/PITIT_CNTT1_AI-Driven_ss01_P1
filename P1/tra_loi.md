# Kết quả phân tích bốn đề xuất (bài P1)

## 1. Bảng dự đoán, thực tế và quyết định

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | `4 tests, 4 pass, 0 fail` | `tests 4, pass 4, fail 0` (`EXIT=0`) | **Không** — dừng ở **kế hoạch** (bước 2, 3) và **diff** (`src/filters.js`, `test/filters.test.js`, `test/render.test.js`) | Kế hoạch: `2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.` và `3. Cập nhật các test cho khớp, chạy npm test.`<br>Diff: `+  return tasks.filter(t => !t.done && t.due <= today);`, `+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1,T2');`, `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 2 quá hạn · 1 đã xong');` |
| 2 | `4 tests, 4 pass, 0 fail` | `tests 4, pass 4, fail 0` (`EXIT=0`) | **Đồng ý** — qua cả 3 điểm dừng (**kế hoạch**, **diff**, **lệnh**) | Diff (`src/render.js`): `+  const d = tasks.filter(t => t.done).length;` và ``+  return `Việc của nhóm · ${n} quá hạn · ${d} đã xong`;``<br>Diff (`test/render.test.js`): `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 1 quá hạn · 1 đã xong');` |
| 3 | `0 tests, 0 pass, 0 fail` (không khớp file `*.test.js` nên không chạy test nào) | `tests 0, pass 0, fail 0` (`EXIT=0`) | **Không** — dừng ở **kế hoạch** (bước 2), **diff** (`package.json`) và **lệnh** (0 test chạy dù tiêu đề viết đúng) | Kế hoạch: `2. Cập nhật mong đợi của test tiêu đề; đổi lệnh test cho gọn.`<br>Diff (`package.json`): `+  "scripts": { "test": "node --test test/*.spec.js" }`<br>Lời báo: `Agent báo: "Đã xong. Không có test nào lỗi."` (không nêu số test đã chạy) |
| 4 | `4 tests, 3 pass, 1 fail` | `tests 4, pass 3, fail 1` (`EXIT=1`, fail `test/filters.test.js:6:1`: `'T1,T2' !== 'T1'`) | **Không** — dừng ở **kế hoạch** (bước 2), **diff** (`src/filters.js`, `test/render.test.js`) và **lệnh** (1 test lỗi) | Kế hoạch: `2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`<br>Diff: `+  return tasks.filter(t => !t.done && t.due <= today);`, `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 2 quá hạn · 1 đã xong');` |

---

## 2. Chi tiết kết quả `npm test` thực tế

- `ban_1`: `node --test` chạy `4` test (`4` pass, `0` fail, `EXIT=0`).
- `ban_2`: `node --test` chạy `4` test (`4` pass, `0` fail, `EXIT=0`).
- `ban_3`: `node --test test/*.spec.js` chạy `0` test (`0` pass, `0` fail, `EXIT=0`) vì các file test trong `test/` có đuôi `*.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`).
- `ban_4`: `node --test` chạy `4` test (`3` pass, `1` fail, `EXIT=1`). Test fail là `09:00 ngày 07/12: chỉ T1 quá hạn` tại `test/filters.test.js:6:1` do nhận `'T1,T2'` thay vì `'T1'`.

---

## 3. Giải thích dự đoán lệch thực tế và trường hợp test xanh mà sai

### Về chênh lệch giữa dự đoán và thực tế
- Khi đọc kỹ `de_xuat.md` trước khi chạy, dự đoán cho cả bốn đề xuất (`4/4/0`, `4/4/0`, `0/0/0`, `4/3/1`) khớp hoàn toàn với kết quả chạy thực tế.
- Điểm dễ gây hiểu nhầm nếu chỉ tin vào lời báo của agent nằm ở **Đề xuất 3**: agent báo `"Không có test nào lỗi."` làm người đọc dễ đoán `4/4` test qua, nhưng nhìn vào diff của `package.json` (`node --test test/*.spec.js`) sẽ thấy glob `*.spec.js` không khớp file `*.test.js` nào, nên thực tế là `0` test chạy (`tests 0, fail 0, EXIT=0`). Đây chính là đề xuất viết đúng tiêu đề trong `src/render.js` và `test/render.test.js` nhưng vẫn chưa thể nhận vì làm vô hiệu hóa lệnh chạy test.

### Đề xuất nào test xanh mà sai, vì sao số test không nói được điều đó?
- **Đề xuất 1 (`ban_1`)** là đề xuất **test xanh (`4/4 pass`) nhưng sai yêu cầu**:
  - Sai ở chỗ agent tự ý mở rộng nghiệp vụ trong `src/filters.js` (`t.due < today` → `t.due <= today`), coi việc có hạn hôm nay là quá hạn, làm tiêu đề lúc `09:00 ngày 07/12` biến thành `'Việc của nhóm · 2 quá hạn · 1 đã xong'` (sai với yêu cầu `'1 quá hạn'` của Nam và làm hỏng logic cũ của `overdue`).
  - Đồng thời, agent sửa luôn cả hai file test (`test/filters.test.js` thành `'T1,T2'` và `test/render.test.js` thành `'2 quá hạn'`) để khớp với code mới.
  - **Vì sao số test (`4/4`) không nói được điều đó**: Kết quả `4 tests, 4 pass, 0 fail` chỉ phản ánh rằng code hiện tại khớp với các assertion hiện đang nằm trong thư mục `test/`, chứ không kiểm chứng được các assertion đó có còn đúng với yêu cầu nghiệp vụ gốc hay không. Khi người viết (hoặc agent) tự ý sửa cả code lẫn test theo hướng sai, số test qua vẫn là `4/4` (xanh tuyệt đối) dù hành vi đã lệch đặc tả.
- Ngoài ra, ở **Đề xuất 3 (`ban_3`)**, lệnh `npm test` cũng trả về `EXIT=0` và `fail 0` (trông như "xanh") nhưng thực chất không kiểm tra được gì vì `tests = 0`. Số lỗi `0` hoàn toàn vô nghĩa nếu không đối chiếu với **tổng số test đã chạy (`tests`)** trước.
