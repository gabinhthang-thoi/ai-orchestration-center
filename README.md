# Trung tâm Điều phối AI Agents & Workflows

Bảng điều khiển tương tác dùng để phân công, định tuyến tác vụ tự động/thủ công cho đội ngũ AI Agents, được chuẩn bị sẵn để **chạy độc lập trên GitHub Pages** và **đồng bộ dữ liệu giữa nhiều tài khoản** thông qua file `data/state.json`.

## Cấu trúc thư mục

- `index.html`: Giao diện điều phối hoàn chỉnh (tự có theme Sáng/Tối mặc định, nút chuyển ☀️/🌙 và hộp thoại **Đồng bộ & Chia sẻ**).
- `data/state.json`: Dữ liệu trạng thái dùng chung (agents, quy tắc định tuyến, tác vụ, nhật ký sự kiện).
- `README.md`: Hướng dẫn thiết lập và dùng chung giữa nhiều tài khoản.

## Cách dùng chung giữa nhiều tài khoản

### 1. Mời tài khoản khác cùng truy cập repo
1. Mở repository trên GitHub → **Settings** → **Collaborators** → **Add people**.
2. Nhập username GitHub của các tài khoản muốn dùng chung và chấp nhận lời mời.
3. Nếu dùng trong **Antigravity**: cấp quyền cho app **Antigravity for GitHub** truy cập repo này, sau đó gắn repo vào Project trên từng tài khoản.

### 2. Bật GitHub Pages (tùy chọn — mở bằng 1 link web chung)
1. Vào **Settings** → **Pages**.
2. Mục **Build and deployment** → chọn **Deploy from a branch** → nhánh `main`, thư mục `/ (root)` → **Save**.
3. Sau khoảng 1 phút, mọi tài khoản có thể mở cùng một đường dẫn `https://<owner>.github.io/<repo>/`.

*(Lưu ý: Tài khoản GitHub Free chỉ bật GitHub Pages cho repository **Public**. Với repo **Private**, bạn vẫn có thể mở `index.html` cục bộ hoặc đồng bộ trực tiếp qua GitHub API bằng token.)*

## 3 cách đồng bộ dữ liệu trong nút **Đồng bộ & Chia sẻ**

1. **Tải lại từ `data/state.json` (không cần token):**
   - Khi một tài khoản mới mở trang trên GitHub Pages / máy chủ HTTP lần đầu (chưa có dữ liệu cục bộ), ứng dụng sẽ tự động tải `data/state.json`.
   - Có thể bấm **Tải lại từ data/state.json** bất kỳ lúc nào để lấy bản mới nhất đã xuất bản.

2. **Xuất / Nhập file JSON (không cần token):**
   - Bấm **Tải xuống state.json** hoặc **Sao chép JSON** để gửi cho tài khoản khác hoặc tải thẳng lên `data/state.json` trên GitHub.
   - Tài khoản khác bấm **Nhập từ file JSON** (hoặc dán JSON) để nạp ngay trạng thái.

3. **Đồng bộ trực tiếp với GitHub Repo (2 chiều — khuyên dùng cho nhóm):**
   - Nhập `owner/repo`, nhánh (`main`), đường dẫn (`data/state.json`) và **Tên tài khoản / người cập nhật**.
   - Tạo **Fine-grained Personal Access Token** trên GitHub với quyền duy nhất **Contents: Read and write** cho đúng repository này (không cần quyền khác).
   - Bấm **Kéo từ GitHub** để lấy bản mới nhất và **Đẩy lên GitHub** để lưu lại cho các tài khoản khác.
   - Ứng dụng có **kiểm tra xung đột SHA**: nếu tài khoản khác vừa cập nhật trước đó, bạn sẽ nhận cảnh báo để tránh ghi đè.

> **Bảo mật & Mẹo sử dụng:**
> - Token **chỉ lưu trong `localStorage` của trình duyệt trên máy bạn**, tuyệt đối **không** được ghi vào `state.json` hay commit lên GitHub.
> - Nên tạm dừng nút **Mô phỏng** trước khi đẩy lên GitHub để các tài khoản cùng xem một trạng thái cố định.
