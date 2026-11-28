# 🧪 Xếp Nước Cute

Game xếp nước (water sort) phong cách dễ thương, chạy **hoàn toàn trong một file HTML** — không cần cài đặt, không cần mạng, không cần server.

Rót nước giữa các chai sao cho mỗi chai chỉ còn **một màu**. Chạy đua với đồng hồ, qua càng nhiều cấp càng tốt và leo lên bảng xếp hạng!

---

## ▶️ Cách chạy

1. Tải file `water-sort.html`.
2. Mở bằng trình duyệt (Chrome, Edge, Firefox, Safari bản mới) — **nhấp đúp** là chơi được.
3. Nên chơi **toàn màn hình, màn ngang** trên PC để có trải nghiệm tốt nhất. Điện thoại (màn dọc) vẫn chơi được.

> Âm thanh và nhạc nền chỉ bắt đầu sau khi bạn **click/chạm lần đầu** (do trình duyệt chặn tự phát âm thanh).

---

## 🎮 Cách chơi

1. Nhập **tên** của bạn ở menu (tối đa 12 ký tự, được nhớ cho lần sau).
2. Chọn **chế độ chơi**.
3. **Chạm/click một chai** để chọn (chai nhấc lên), rồi chạm **chai khác** để rót.
4. Chỉ rót được khi:
   - chai đích còn chỗ, và
   - chai đích đang rỗng **hoặc** lớp trên cùng cùng màu với lớp bạn rót.
5. Khi **mọi chai** đều rỗng hoặc đầy 4 lớp cùng màu → qua cấp, cộng điểm, sang cấp mới.
6. Hết giờ → game kết thúc, điểm được lưu vào bảng xếp hạng.

### Lớp màu bị ẩn `?`
Từ **cấp 3** trở đi, một số lớp màu bị che bằng dấu **?**. Lớp đó chỉ lộ ra khi nó nằm trên cùng. Cần suy nghĩ trước khi rót!

### Độ khó tăng dần
- Cấp 1–2: 3 màu → tăng thêm 1 màu mỗi 2 cấp, tối đa **7 màu**.
- Luôn có 2 chai rỗng khi bắt đầu; mỗi màn đều được kiểm tra là **giải được**.
- Càng lên cấp cao càng nhiều lớp bị ẩn.

---

## ⏱️ 4 chế độ chơi

| Chế độ | Thời gian | Gợi ý |
|---|---|---|
| ⚡ Nhanh như chớp | **30 giây** | Phản xạ nhanh, ít cấp |
| 🌟 Vừa vặn | **45 giây** | Cân bằng |
| 🍀 Chuẩn chỉnh | **60 giây** | Chế độ tiêu chuẩn |
| 🏃 Marathon | **90 giây** | Đi xa nhất, điểm cao nhất |

Mỗi chế độ có **bảng xếp hạng riêng**.

---

## ⭐ Tính điểm

Mỗi cấp hoàn thành được:

```
điểm = 100 + 20 × (số cấp đã qua) + 10 × (số màu trong cấp)
```

Cấp càng cao, điểm càng lớn. Điểm của cả ván là tổng các cấp đã hoàn thành trước khi hết giờ.

---

## 🧰 Nút hỗ trợ (mỗi ván)

| Nút | Phím | Số lượt | Tác dụng |
|---|---|---|---|
| ↩️ Hoàn tác | `Z` | 10 | Quay lại nước đi trước |
| 🔄 Làm lại | `R` | 5 | Chơi lại cấp hiện tại từ đầu |
| 🧴 Thêm chai | `B` | 3 | Thêm 1 chai rỗng (tối đa 1 lần mỗi cấp, tối đa 10 chai) |

> Đồng hồ **vẫn chạy** khi bạn dùng nút hỗ trợ — chỉ khi mở hộp thoại thoát thì đồng hồ mới dừng.

---

## ⌨️ Phím tắt (PC)

| Phím | Chức năng |
|---|---|
| `Esc` | Mở/đóng hộp thoại thoát game (tạm dừng đồng hồ) |
| `Z` | Hoàn tác |
| `R` | Làm lại cấp |
| `B` | Thêm chai |
| `1`–`9`, `0` | Chọn chai thứ 1–9, 10 (chọn nguồn rồi chọn đích) |
| `M` | Bật/tắt nhạc nền |
| `N` | Bật/tắt hiệu ứng âm thanh |

---

## 🚪 Thoát game

Bấm nút **✕** (góc trái) hoặc phím `Esc` giữa ván. Có 3 lựa chọn:

- **Chơi tiếp** — quay lại, đồng hồ chạy tiếp.
- **Lưu điểm & thoát** — lưu điểm hiện tại vào BXH rồi về menu (chỉ hiện khi bạn đã có điểm).
- **Thoát không lưu** — bỏ ván, không lưu điểm.

---

## 🏆 Bảng xếp hạng & lưu dữ liệu

- Top **10** điểm cao nhất cho **từng chế độ** (tên, điểm, số cấp, ngày chơi).
- Dữ liệu lưu **trên chính trình duyệt/thiết bị của bạn** (`localStorage`) — không gửi đi đâu cả.
- Đổi trình duyệt/thiết bị hoặc xoá dữ liệu trình duyệt thì BXH sẽ mất; chế độ ẩn danh có thể không lưu lâu dài.
- Có nút **Xoá BXH chế độ này** trong cửa sổ bảng xếp hạng.

| Khoá localStorage | Nội dung |
|---|---|
| `wsort_name` | Tên người chơi |
| `wsort_lb_v1` | Bảng xếp hạng 4 chế độ |
| `wsort_bgm` / `wsort_sfx` | Bật/tắt nhạc nền / hiệu ứng |

Muốn xoá sạch: mở DevTools → Console → chạy `localStorage.clear()`.

---

## 🎨 Đồ họa & âm thanh

- **100% SVG + CSS**: chai, mặt biểu cảm, mèo mascot, mây, đồi, icon, logo… không dùng ảnh ngoài hay font tải về.
- Chai có biểu cảm: bình thường, chớp mắt, ngạc nhiên khi được chọn, buồn ngủ khi rỗng, cười + đội sao khi đầy.
- Confetti và lời khen khi qua cấp.
- **Âm thanh được tạo bằng WebAudio** (không có file âm thanh): hiệu ứng chọn/rót/ding/qua cấp/đếm ngược/kỷ lục và một đoạn nhạc nền vui, tăng nhịp ở 10 giây cuối.

---

## 🛠️ Tuỳ chỉnh nhanh (dành cho dev)

Mọi thứ nằm trong một file, tìm các hằng số ở đầu phần `<script>`:

| Muốn đổi | Sửa ở |
|---|---|
| Thời gian các chế độ | `const MODES=[30,45,60,90]` |
| Số lớp mỗi chai | `const CAP=4` |
| Bảng màu nước | `const PAL=[...]` |
| Số lượt hỗ trợ | trong `startGame`: `undos`, `restarts`, `adds` |
| Công thức điểm | trong `levelClear`: `const pts=...` |
| Độ khó (số màu, lớp ẩn) | trong `genLevel` |
| Nhạc nền (hợp âm, giai điệu) | bảng `CH` và `ARP` |
| Màu giao diện | biến CSS trong `:root` (`--pink`, `--mint`, `--ink`…) |

**Chế độ debug:** mở file với `#debug` ở cuối đường dẫn (ví dụ `water-sort.html#debug`) để dùng `window.__G()` xem trạng thái ván chơi khi test.

---

## ❓ Hỏi nhanh

**Không có tiếng?** Click/chạm một lần vào trang, kiểm tra nút ♪ và 🔊 không bị gạch chéo, và âm lượng thiết bị.

**Chai bị lệch/nhỏ khi đổi kích thước cửa sổ?** Bố cục tự tính lại khi thay đổi cỡ cửa sổ; nếu đang rót thì sẽ cập nhật sau nước đi tiếp theo.

**Điểm biến mất?** Xem mục *Bảng xếp hạng & lưu dữ liệu* ở trên — dữ liệu gắn với trình duyệt đang dùng.

---

Chúc bạn chơi vui! 🐱💧
