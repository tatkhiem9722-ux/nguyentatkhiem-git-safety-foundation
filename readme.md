Dưới đây là phiên bản viết lại theo đúng cấu trúc **M1 → M3** của dự án Git Safety Foundation:

# BÁO CÁO HOÀN THÀNH PROJECT: GIT SAFETY FOUNDATION
 
## 1. Thông tin cá nhân

* **Họ và tên học viên:** Nguyễn Tất Khiêm
* **Trạng thái:** Đã hoàn thành 02 chứng chỉ Microsoft Learn.

---

## 2. Nhật ký quá trình học và thực hành Git

### M1 - Git Basics

Trong giai đoạn đầu, em tập trung tìm hiểu các kiến thức nền tảng về Git và GitHub. Em đã học và hiểu được các khái niệm quan trọng như:

* Version Control (Hệ thống quản lý phiên bản)
* Repository (Kho lưu trữ mã nguồn)
* Commit (Lưu lại các thay đổi)
* Git Log (Xem lịch sử thay đổi)

Sau khi hoàn thành phần lý thuyết trên Microsoft Learn, em tiến hành tạo một repository cá nhân trên GitHub và clone về máy tính để thực hành. Em thực hiện commit đầu tiên cho dự án và sử dụng lệnh `git log --oneline` để theo dõi lịch sử commit.

**Kết quả đạt được:**

* Tạo thành công repository cá nhân.
* Kết nối local repository với GitHub.
* Thực hiện commit đầu tiên.
* Theo dõi được lịch sử thay đổi của dự án.

**Issues:** Không có issues trong phiên bản này.

---

### M2 - GitHub Flow

Sau khi nắm được kiến thức cơ bản, em tiếp tục thực hành quy trình GitHub Flow để mô phỏng quá trình phát triển phần mềm theo nhóm.

Em tạo các nhánh riêng để phát triển từng tính năng của dự án:

* feature-homepage
* feature-contact
* feature-footer

Trên mỗi nhánh, em thực hiện các thay đổi độc lập và tạo nhiều commit với nội dung rõ ràng. Sau khi hoàn thành tính năng, em tạo Pull Request để đề xuất hợp nhất mã nguồn vào nhánh chính.

Các Pull Request đã thực hiện:

* Pull Request #1: feature-homepage → main
* Pull Request #2: feature-contact → main

Ngoài ra, em còn chủ động tạo tình huống Merge Conflict bằng cách chỉnh sửa cùng một nội dung trên hai nhánh khác nhau. Sau đó em thực hiện giải quyết conflict và hoàn tất quá trình merge thành công.

**Kết quả đạt được:**

* Tạo và quản lý nhiều branch.
* Thực hiện Pull Request.
* Merge các nhánh vào main.
* Xử lý thành công Merge Conflict.

**Issues:** Không có issues trong phiên bản này.

---

### M3 - Safe Vibe Coding Practice

Ở giai đoạn cuối, em tập trung vào việc sử dụng Git như một công cụ đảm bảo an toàn khi làm việc với AI hỗ trợ lập trình.

Để mô phỏng tình huống thực tế, em tạo một commit chứa thay đổi chưa phù hợp trên dự án. Sau đó em sử dụng lệnh `git revert` để hoàn tác commit này mà vẫn giữ nguyên toàn bộ lịch sử phát triển của repository.

Bên cạnh đó, em tìm hiểu và thực hành các phương pháp rollback nhằm nhanh chóng đưa dự án trở về trạng thái ổn định khi phát hiện lỗi.

Thông qua bài thực hành, em nhận thấy Git đóng vai trò như một "hệ thống phanh an toàn" khi Vibe Coding với AI.

**Nguyên tắc em sẽ áp dụng khi sử dụng AI để lập trình:**

### 1. Luôn tạo branch trước khi sử dụng AI

Trước khi yêu cầu AI phát triển tính năng mới, em sẽ tạo một nhánh riêng thay vì làm việc trực tiếp trên nhánh main.

Ví dụ:

```bash
git checkout -b feature-ai
```

### 2. Commit thường xuyên

Mỗi khi AI tạo ra một phần chức năng hoạt động ổn định, em sẽ commit ngay để tạo điểm khôi phục an toàn.

```bash
git add .
git commit -m "Complete feature"
```

### 3. Sử dụng Rollback và Revert khi có lỗi

Nếu AI sinh ra mã nguồn gây lỗi hoặc làm ảnh hưởng đến hệ thống, em có thể nhanh chóng quay lại phiên bản ổn định bằng:

```bash
git revert <commit_id>
```

hoặc

```bash
git reset --hard <commit_id>
```

### 4. Kiểm tra thông qua Pull Request

Trước khi hợp nhất mã nguồn vào nhánh chính, em sẽ tạo Pull Request để:

* Kiểm tra lại chất lượng mã nguồn.
* Phát hiện lỗi sớm.
* Đảm bảo tính ổn định của dự án.

**Kết quả đạt được:**

* Thực hành thành công rollback và revert.
* Hiểu cách kiểm soát rủi ro khi sử dụng AI Coding.
* Biết cách khôi phục nhanh hệ thống khi xảy ra lỗi.
* Xây dựng quy trình làm việc an toàn với Git và GitHub.

---

## 3. Danh sách lệnh Git đã sử dụng

```bash
git clone <url>
git branch
git checkout -b <ten_nhanh>
git checkout <ten_nhanh>
git add .
git commit -m "Ten commit"
git push origin <ten_nhanh>
git pull origin main
git merge <ten_nhanh>
git log --oneline
git revert <commit_id>
git reset --hard <commit_id>
git status
git remote -v
```

---

## 4. Kết luận

Thông qua dự án Git Safety Foundation, em đã nắm vững các kiến thức từ Git Basics (M1), GitHub Flow (M2) đến Safe Vibe Coding Practice (M3). Những kỹ năng này giúp em quản lý mã nguồn hiệu quả, làm việc nhóm thuận lợi và đặc biệt là kiểm soát rủi ro khi sử dụng AI hỗ trợ lập trình trong các dự án thực tế.

