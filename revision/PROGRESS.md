# Legal-RAG revision progress

| Package | Status | Parent SHA | Commit SHA | Reviewer |
|---|---|---|---|---|
| R01 metric và giao thức | APPROVED_AFTER_R01_FIX | `944965c98c12fbf41b4956371490878fad269b8d` | `b63d7c55846425139c4bf65cbf00de514c9e9e4b` | source/evidence và hash đạt; visual độc lập bảo lưu R06 |
| R01-FIX tên joint và QA provenance | APPROVED_FOR_R02 | `b63d7c55846425139c4bf65cbf00de514c9e9e4b` | `e364dec39767b21157617a4e76d9fd1221190ff5` | source/evidence và hash đạt; visual độc lập bảo lưu R06 |
| R02 kết quả và ca lỗi | APPROVED_FOR_R03 | `e364dec39767b21157617a4e76d9fd1221190ff5` | `46195909a60178456f44fecb09b923832153d676` | source/evidence và hash đạt; visual độc lập bảo lưu R06 |
| R03 thiết kế | APPROVED_FOR_R04 | `46195909a60178456f44fecb09b923832153d676` | `e2e4e4935443256b3941b803ca6d6b1e53512e37` | 5 source blob đúng patch; hash PDF/ZIP đạt; visual chính thức độc lập bảo lưu R06 |
| R04 triển khai | PUSHED_PENDING_REVIEW | `e2e4e4935443256b3941b803ca6d6b1e53512e37` | trả trong chat sau push | patch reviewer áp dụng nguyên văn; audit/build/visual QA đạt; chờ reviewer nghiệm thu |

R01 cập nhật giao thức đánh giá, định nghĩa metric, nhãn Hit@10 và QA/build. R01-FIX phân biệt `joint_strict` với `joint_proxy`, sửa README và khôi phục QA lịch sử. R02 bổ sung bảng baseline/Demo, ứng viên dựng lại riêng, CI, OOD split và ca lỗi từ artifact đã lưu. R03 áp dụng nguyên văn `LEGAL_RAG_REVISION/R03_SOURCE.patch` trên base được chỉ định; không sửa `slides/` hoặc repository hệ thống. R04 do reviewer trực tiếp biên tập Chương 3; agent chỉ áp dụng patch và audit/build/release. Không chạy R05 khi chưa có quyết định reviewer.
