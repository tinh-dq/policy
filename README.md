
## 🧩 I. QUY TRÌNH LÀM VIỆC (Development Workflow)

### 1. **Branch strategy**

| Branch      | Mục đích                                                     | Quyền merge                 |
| ----------- | ------------------------------------------------------------ | --------------------------- |
| `main`      | Production release (ổn định, đang chạy trên môi trường thật) | Chỉ Tech Lead hoặc PM       |
| `develop`   | Tổng hợp code đã qua review, dùng để QA/Test                 | Tech Lead                   |
| `feature/*` | Phát triển từng tính năng riêng                              | Developer                   |
| `hotfix/*`  | Sửa lỗi khẩn cấp từ production                               | Tech Lead hoặc assigned dev |

➡️ Mỗi issue Linear sẽ tạo **1 branch riêng** theo format:

```
<project>-<ticket-id>-<short-description>
```

Ví dụ: `una-312-fix-auth-token`

Khi bắt đầu làm
```
git checkout dev
git pull
git checkout -b <tên nhánh>
```
- Quy định về tên commit

    * Bug: `bug: <nội dung>`

    * Feature: `feat: <nội dung>`

    * Enhance: `enhance: <nội dung>`

    * Refactor: `refactor: <nội dung>`

- Sau khi thay đổi và commit thì chạy
```
git pull origin dev
git push origin <tên nhánh>
```
- Tạo Pull request vào `dev` và add PM vào reviewer, PM sẽ review và meerge code
- Nếu cần thay đổi, resolve conflict thì tiếp tục push lên nhánh, có thể `push -f` lên nhánh tạm

 **Chú ý: Không push trực tiếp lên `dev`, `main` vì dễ mất code**

---

### 2. **Code Review**

**Mục tiêu:** Đảm bảo chất lượng, tuân thủ convention, tránh bug khi merge.

**Quy định:**

* Mỗi **PR (Pull Request)** cần **ít nhất 1 reviewer** (Lead hoặc dev khác approve).
* Reviewer kiểm tra:

  * Tính đúng đắn, không lỗi logic.
  * Format code (ESLint + Prettier).
  * Tên biến/hàm rõ ràng, code clean.
  * Không push file build, `.env`, hoặc dữ liệu nhạy cảm.
* Sử dụng **comment rõ ràng và tôn trọng** (mục tiêu là cải thiện, không chỉ trích).
* Người tạo PR phải **tự test local** trước khi gửi.

**Quy trình:**

1. Developer tạo PR → assign reviewer.
2. Reviewer comment/suggest.
3. Dev fix theo comment → push lại.
4. Reviewer approve → merge vào `develop`.

---

### 3. **Merge & QA process**

| Giai đoạn       | Môi trường                           | Người phụ trách          | Mục tiêu                |
| --------------- | ------------------------------------ | ------------------------ | ----------------------- |
| Merge PR        | `develop`                            | Tech Lead                | Tổng hợp code đã review |
| QA test         | Staging server (deploy từ `develop`) | QA/Tester                | Test toàn bộ flow & bug |
| Approve         | QA → PM                              | Xác nhận release ổn định |                         |
| Merge to `main` | Production server                    | Tech Lead                | Triển khai chính thức   |

**Công cụ khuyến nghị:**

* CI/CD: GitHub Actions hoặc Jenkins.
* Tự động deploy staging khi merge vào `develop`.
* Gắn tag release khi merge vào `main` (VD: `v1.0.3`).

---

### 4. **Deploy**

| Môi trường     | Branch nguồn | Cách deploy                                 | Kiểm tra sau deploy       |
| -------------- | ------------ | ------------------------------------------- | ------------------------- |
| **Staging**    | `develop`    | Auto deploy qua CI/CD                       | QA test                   |
| **Production** | `main`       | Manual deploy (hoặc CI/CD có approval step) | Smoke test + Monitor logs |

**Checklist sau khi deploy:**

- [x] Kiểm tra các API chính hoạt động ổn.
- [x] Frontend hiển thị đúng.
- [x] Kiểm tra console/log không lỗi.
- [x] Backup database trước deploy (nếu có migration: không tạo nhiều PR có migration cùng lúc, khi migration xong thì nhánh khác phải pull lại dev trước khi tạo migration).

---

## 🌿 II. QUY ĐỊNH NGHỈ PHÉP VỚI MEMBER

### 1. **Nguyên tắc chung**

* Thành viên nghỉ theo quy định của công ty (cuối tuần và các ngày nghỉ theo quy định của nhà nước).
* Nghỉ phải được **báo trước ít nhất 3 ngày làm việc**, trừ trường hợp khẩn cấp.
* Nghỉ dài hơn 3 ngày cần được **PM/Lead phê duyệt** trước.

### 2. **Quy trình xin nghỉ**

1. Gửi thông báo qua Discord/Email cho:

   * Project Manager (PM) (hoặc Tech Lead)
   * HR (nếu có)
2. Ghi rõ:

   * Thời gian nghỉ (từ ngày... đến ngày...)
   * Loại nghỉ (ốm, việc cá nhân…)
   * Người bàn giao (nếu có)

### 3. **Trong giai đoạn có project**

* Nếu nghỉ **trong khi đang chạy project**, cần báo **ít nhất 1 tuần trước** để PM sắp xếp workload.
* Không nghỉ vào giai đoạn **release**, **deploy**, hoặc **client demo** trừ khi có lý do chính đáng.
* Nếu cần nghỉ đột xuất → báo ngay cho Lead qua Discord + update task trên Linear.

---

### 4. **Nghỉ lễ và nghỉ bù**

* Nghỉ lễ theo quy định của Nhà nước.
* Nếu làm việc ngày lễ → được **nghỉ bù 1 ngày** hoặc **tính OT** (theo thỏa thuận team).

