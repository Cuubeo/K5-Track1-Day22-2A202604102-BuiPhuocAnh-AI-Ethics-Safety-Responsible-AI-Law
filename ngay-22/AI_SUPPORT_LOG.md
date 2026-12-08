# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Tìm case | Claude (Claude Code) gợi ý 3 case ngành y tế: Epic Sepsis Model, chatbot Tessa của NEDA, thuật toán Optum (Obermeyer 2019) | Chọn 2 case có nguồn gốc mở được | Optum: AI không mở được bài gốc trên Science hay PubMed (bị chặn hoặc đòi cookie), nên bỏ, không đưa vào bài |
| Đọc nguồn, trích số liệu | Mở bài JAMA [case 1], CBS và NBC [case 2], trích nguyên văn các câu có con số | Tự mở lại 3 link JAMA, CBS, NBC để đối chiếu các con số ở mục 5 của case 1 và case 2 | Chỉ giữ số liệu AI trích được nguyên văn từ trang. Bỏ các số chỉ có trong tóm tắt tự sinh của công cụ (ví dụ "AUC 0,80"). Bỏ số "500–1.000 calo" vì CBS chỉ ghi "up to 1,000 calories" |
| Soạn Snapshot, Brief Case, Harm Map | Viết bản nháp toàn bộ phần cá nhân theo template và RUBRIC | Chọn ngành Y tế, cung cấp thông tin mục 1, yêu cầu soát lại; đọc lại phần Nhận định của tôi ở mục 7 và Snapshot, đồng ý giữ nguyên | Soát lại: ngày gỡ Tessa (30/05/2023) chỉ là suy ra từ "Tuesday" trong NBC nên ghi rõ là suy luận; bỏ harm lens "Misinformation" ở case 1 vì nguồn không đủ căn cứ; Severity của cả 2 case để "Chưa đủ dữ liệu" vì nguồn không xác nhận tổn hại thực tế |
| Bảng tổng hợp của bàn | Đọc repo của Nguyễn Văn Tuấn và Bùi Anh Dũng, chép dòng Mobility và Giáo dục từ bài của hai bạn, viết nháp phần B từ case của ba ngành | Cung cấp tên bàn, thành viên và link repo | Đối chiếu từng ô phần A với Snapshot và Harm Map trong repo của Tuấn và Dũng; không tự thêm case ngoài bài của các bạn |
| Soát lại case 1 | Mở lại bài JAMA, phát hiện bản nháp trước viết cảnh báo như đã gửi thật tới bác sĩ và đếm 6.971 là số cảnh báo | Yêu cầu soát lại | Sửa theo bài gốc: cảnh báo trong nhóm phân tích là giả định, 6.971 là số lượt nằm viện; ghi layer là giả thuyết |
