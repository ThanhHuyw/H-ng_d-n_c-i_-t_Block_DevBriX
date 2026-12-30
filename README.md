# Hướng dẫn sử dụng thư viện KiCad (`HW---Kicad-libary`)

Tài liệu này hướng dẫn chi tiết cách cài đặt công cụ GitHub, tải thư viện, cấu hình biến đường dẫn trong KiCad và quy trình làm việc nhóm tại **DevBrix**.

---

## 1. Cấu trúc thư mục chuẩn

```text
HW---Kicad-libary/
├── Symbols/            # Chứa file thư viện nguyên lý (.kicad_sym)
├── Footprints/         # Chứa các thư mục footprint (.pretty)
├── 3D_Models/          # Chứa mô hình 3D (ưu tiên định dạng .step)
├── Design_Blocks/      # Các khối mạch mẫu tái sử dụng (.kicad_blocks)
└── README_GUILDE.md    # Tài liệu hướng dẫn này
```

---

## 2. Hướng dẫn cài đặt GitHub & Tải thư viện

Dành cho thành viên mới chưa cài công cụ quản lý mã nguồn. Khuyến nghị sử dụng **GitHub Desktop** vì giao diện trực quan và dễ thao tác.

### Cách 1: Dùng GitHub Desktop (Khuyên dùng)
1. Tải và cài đặt [GitHub Desktop](https://desktop.github.com/).
2. Mở ứng dụng, chọn **Sign in to GitHub.com** và đăng nhập tài khoản GitHub đã được cấp quyền vào tổ chức `devbrixjsc`.
3. Vào **File → Clone Repository...** (hoặc nhấn phím tắt `Ctrl + Shift + O`).
4. Chọn tab **URL**, dán đường dẫn repo:
   ```text
   https://github.com/devbrixjsc/HW---Kicad-libary.git
   ```
5. Chọn thư mục lưu trên máy (khuyến nghị: `D:\DevBrix\HW---Kicad-libary` — **tránh đường dẫn có dấu tiếng Việt hoặc ký tự đặc biệt**), sau đó nhấn **Clone**.

### Cách 2: Dùng dòng lệnh (Git Bash / PowerShell)
Nếu máy đã cài Git for Windows:
```bash
git clone https://github.com/devbrixjsc/HW---Kicad-libary.git
```

---

## 3. Cấu hình và sử dụng trong KiCad

Để khi mở project trên các máy tính khác nhau không bị lỗi mất Footprint hoặc 3D Model, toàn bộ team **bắt buộc dùng Biến đường dẫn (Path Variable)**.

1. Mở **KiCad** → vào **Preferences → Configure Paths...**
2. Nhấn nút `+` (Add) để tạo biến mới:
   * **Name:** `DEVBRIX_LIB`
   * **Path:** Đường dẫn tới thư mục vừa clone (ví dụ: `D:\DevBrix\HW---Kicad-libary`).
3. **Thêm Symbol Library:**
   * Vào **Preferences → Manage Symbol Libraries...** → tab **Global Libraries**.
   * Thêm file `.kicad_sym` bằng đường dẫn: `${DEVBRIX_LIB}/Symbols/<ten_file>.kicad_sym`
4. **Thêm Footprint Library:**
   * Vào **Preferences → Manage Footprint Libraries...** → tab **Global Libraries**.
   * Thêm thư mục `.pretty` bằng đường dẫn: `${DEVBRIX_LIB}/Footprints/<ten_thu_muc>.pretty`
5. **Gán 3D Model cho Footprint:**
   * Luôn dùng đường dẫn tương đối `${DEVBRIX_LIB}/3D_Models/<ten_file>.step`.
   * **Tuyệt đối không** dùng đường dẫn tuyệt đối (như `C:\Users\...` hay `D:\...`).

---

## 4. Quy trình làm việc nhóm (Git Workflow)

> **Lưu ý quan trọng:** Nhánh `main` là nhánh chính. **KHÔNG** chỉnh sửa và push trực tiếp lên `main` để tránh xung đột dữ liệu thư viện.

### A. Trước khi bắt đầu làm việc
Mỗi ngày trước khi mở KiCad:
1. Mở **GitHub Desktop**.
2. Nhấn **Fetch origin** → **Pull origin** để cập nhật linh kiện mới nhất từ team.

### B. Khi thêm mới hoặc chỉnh sửa linh kiện
1. Trong GitHub Desktop, chọn **Current Branch → New Branch**. Đặt tên nhánh theo quy ước:
   * `feat/ten-linh-kien` (khi thêm linh kiện mới)
   * `fix/ten-linh-kien` (khi sửa lỗi footprint/symbol)
2. Thực hiện thêm/sửa linh kiện trong KiCad và nhấn **Save** (`Ctrl + S`).
3. Quay lại **GitHub Desktop**:
   * Kiểm tra kỹ danh sách file thay đổi.
   * Nhập **Summary** ngắn gọn, rõ nghĩa (ví dụ: `Add footprint & STEP for BQ25180YBGR`).
   * Nhấn **Commit to [tên-nhánh]**.
4. Nhấn **Publish branch** (hoặc **Push origin**).
5. Nhấn **Create Pull Request** để gửi yêu cầu cho Lead kiểm tra và merge vào `main`.

---

## 5. Quy chuẩn thư viện nội bộ

* **Linh kiện PCBA:** Ưu tiên chọn linh kiện có sẵn trên **JLCPCB / LCSC** và điền đầy đủ thuộc tính `LCSC Part` (mã `Cxxxxx`) trong Symbol.
* **3D Models:** Chỉ sử dụng định dạng **`.step`** để đảm bảo độ chính xác kích thước khi xuất sang phần mềm cơ khí (CAD).
* **Kiểm tra trước khi Commit:** Luôn đối chiếu thứ tự chân (Pin 1), kích thước pad và courtyard với datasheet của nhà sản xuất.
* **Đặt tên file:** Dùng tiếng Anh không dấu, không khoảng trắng (nên dùng dấu gạch dưới `_` hoặc gạch ngang `-`).
