# Legal-RAG revision progress

| Package | Status | Parent SHA | Commit SHA | Reviewer |
|---|---|---|---|---|
| R01 metric và giao thức | APPROVED_AFTER_R01_FIX | `944965c98c12fbf41b4956371490878fad269b8d` | `b63d7c55846425139c4bf65cbf00de514c9e9e4b` | source/evidence và hash đạt; visual độc lập bảo lưu R06 |
| R01-FIX tên joint và QA provenance | APPROVED_FOR_R02 | `b63d7c55846425139c4bf65cbf00de514c9e9e4b` | `e364dec39767b21157617a4e76d9fd1221190ff5` | source/evidence và hash đạt; visual độc lập bảo lưu R06 |
| R02 kết quả và ca lỗi | PUSHED_PENDING_REVIEW | `e364dec39767b21157617a4e76d9fd1221190ff5` | `46195909a60178456f44fecb09b923832153d676` | chờ nghiệm thu độc lập |
| R03 thiết kế | PUSHED_PENDING_REVIEW | `46195909a60178456f44fecb09b923832153d676` | trả trong chat sau push | áp dụng patch theo chỉ thị trực tiếp của người dùng; chờ reviewer nghiệm thu |

R01 cập nhật giao thức đánh giá, định nghĩa metric, nhãn Hit@10 và QA/build. R01-FIX phân biệt `joint_strict` với `joint_proxy`, sửa README và khôi phục QA lịch sử. R02 bổ sung bảng baseline/Demo, ứng viên dựng lại riêng, CI, OOD split và ca lỗi từ artifact đã lưu. R03 áp dụng nguyên văn `LEGAL_RAG_REVISION/R03_SOURCE.patch` trên base được chỉ định; không sửa `slides/` hoặc repository hệ thống. Chưa chạy R04.
