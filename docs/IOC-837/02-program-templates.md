# FitMate · Danh mục mẫu chương trình tập tại nhà

Task #837 · Bước 2 · Phiên bản thiết kế 0.1

Danh mục này dùng để kiểm tra khả năng ghép hồ sơ với [kế hoạch tuần](01-requirements.md). Tất cả mẫu, buổi và bài dưới đây là **dữ liệu minh họa, trạng thái DRAFT**. Chưa có mẫu được duyệt cho người dùng. Số phút và số hiệp dùng để kiểm tra tính nhất quán của thiết kế, chưa phải hướng dẫn tập luyện cá nhân.

## 1. Cách đọc một mẫu

Mỗi dòng là một `WorkoutTemplate` cho một tuần. Mã mẫu giữ nguyên khi đổi tên. Cột lịch ghi mã buổi theo thứ tự, mỗi mã chiếm một ngày tập riêng. Các ngày còn lại là ngày nghỉ. Mẫu không cố định thứ trong tuần hoặc ngày bắt đầu của một người cụ thể.

Ví dụ, WT-01 có hai buổi S1 rồi S2. Nếu người dùng xác nhận thứ Ba và thứ Sáu, thứ Ba dùng S1, thứ Sáu dùng S2 và năm ngày khác là ngày nghỉ. Có thêm ngày rảnh không làm tăng số buổi.

| Mã | Tên mẫu | Mục tiêu chính | Cấp độ | Buổi/tuần | Phút/buổi | Thiết bị bắt buộc | Lịch buổi | Vận động cần đối chiếu |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| WT-01 | Toàn thân cơ bản | Cải thiện sức khỏe | Mới bắt đầu | 2 | 20 | Không | S1 → S2 | Đứng, bước, gối, tay, hông |
| WT-02 | Vận động ngắn | Duy trì vận động | Mới bắt đầu | 3 | 15 | Không | S3 → S4 → S3 | Đứng, bước, tay |
| WT-03 | Sức bền tại chỗ | Tăng sức bền | Mới bắt đầu | 3 | 20 | Không | S2 → S5 → S2 | Đứng, bước, tay, hông |
| WT-04 | Sức bền phối hợp | Tăng sức bền | Trung cấp | 4 | 25 | Không | S6 → S7 → S6 → S7 | Đứng, bước, gối, tay, hông, nhảy |
| WT-05 | Toàn thân với tạ | Tăng cơ | Trung cấp | 3 | 25 | Tạ đơn | S8 → S9 → S8 | Đứng, bước, gối, tay, hông, tải |
| WT-06 | Làm quen với dây | Tăng cơ | Mới bắt đầu | 2 | 20 | Dây kháng lực | S10 → S11 | Đứng, bước, gối, tay, hông, tải |
| WT-07 | Phối hợp không nhảy | Giảm mỡ | Mới bắt đầu | 3 | 20 | Không | S1 → S5 → S2 | Đứng, bước, gối, tay, hông |
| WT-08 | Vận động theo nhịp | Giảm cân | Mới bắt đầu | 3 | 20 | Không | S2 → S5 → S4B | Đứng, bước, tay, hông |
| WT-09 | Phối hợp với dây | Giảm mỡ | Mới bắt đầu | 3 | 20 | Dây kháng lực | S10 → S5 → S11 | Đứng, bước, gối, tay, hông, tải |
| WT-10 | Sức mạnh toàn thân | Tăng cơ | Nâng cao | 4 | 30 | Tạ đơn | S12 → S13 → S12 → S13 | Đứng, bước, gối, tay, hông, tải |

“Không” ở cột thiết bị nghĩa là không cần dụng cụ chuyên dụng. Các bài dùng tường cần có tường trống và vững. Tạ đơn và dây là hai loại riêng. Không coi loại này là vật thay thế mặc định cho loại kia.

## 2. Cấu trúc buổi và ngân sách thời gian

Mỗi buổi bắt đầu bằng K và kết thúc bằng H. Phần giữa gồm các mã bài theo thứ tự trong bảng. K và H đều được tính vào thời lượng và điều kiện vận động.

- **K — Khởi động, 5 phút**. E01 trong 180 giây rồi E02 trong 120 giây.
- **Một vòng chính, 5 phút**. Thực hiện lần lượt 5 bài. Mỗi bài một hiệp 30 giây rồi 30 giây nghỉ hoặc chuyển động tác, kể cả sau bài cuối. Lặp nguyên vòng theo cột số vòng. Với bài đổi bên, thời gian đã bao gồm cả hai bên.
- **H — Kết thúc, 5 phút**. E01 với nhịp chậm trong 120 giây rồi E03 trong 180 giây.

Tổng phút mỗi buổi bằng 10 cộng 5 nhân số vòng. Ví dụ S8 có 3 vòng nên mỗi bài chính có 3 hiệp, thời lượng cả buổi là 25 phút. Không tự cắt phần nghỉ để khớp giới hạn thời gian.

| Mã buổi | Trọng tâm | Năm bài chính theo thứ tự | Số vòng | Tổng phút |
| --- | --- | --- | ---: | ---: |
| S1 | Chân và thân trên | E04 E05 E06 E02 E01 | 2 | 20 |
| S2 | Nhịp bước và thân trên | E01 E04 E07 E02 E08 | 2 | 20 |
| S3 | Duy trì nhịp bước | E01 E04 E02 E08 E01 | 1 | 15 |
| S4 | Vai và phối hợp tay chân | E02 E08 E01 E04 E02 | 1 | 15 |
| S4B | Vai và phối hợp tay chân | E02 E08 E01 E04 E02 | 2 | 20 |
| S5 | Sức bền toàn thân | E04 E07 E08 E01 E02 | 2 | 20 |
| S6 | Phối hợp có bật nhảy | E01 E09 E04 E05 E08 | 3 | 25 |
| S7 | Chân và hông | E07 E05 E01 E04 E08 | 3 | 25 |
| S8 | Chân và lưng với tạ | E10 E11 E04 E07 E12 | 3 | 25 |
| S9 | Tay và hông với tạ | E12 E07 E11 E05 E04 | 3 | 25 |
| S10 | Lưng và chân với dây | E13 E05 E04 E14 E01 | 2 | 20 |
| S11 | Hông và tay với dây | E07 E14 E04 E13 E08 | 2 | 20 |
| S12 | Chân và hông với tạ | E10 E07 E11 E05 E12 | 4 | 30 |
| S13 | Lưng và tay với tạ | E11 E12 E04 E10 E07 | 4 | 30 |

## 3. Bài tập được tham chiếu

Các nhãn chỉ mô tả yêu cầu vận động nổi bật để kiểm tra xung đột. “Gối” chỉ động tác gập gối chịu lực rõ như squat, “tay” gồm vận động vai hoặc chống tay, “tải” chỉ lực cản từ dụng cụ. Không có nhãn gối không đồng nghĩa bài phù hợp với mọi vấn đề ở đầu gối. Tất cả các buổi đều cần đứng, bước và vận động tay do có K và H.

| Mã bài | Tên | Thiết bị | Nhãn vận động |
| --- | --- | --- | --- |
| E01 | Đi bộ tại chỗ | Không | Đứng, bước |
| E02 | Xoay vai khi đứng | Không | Đứng, tay |
| E03 | Đứng thả lỏng và điều hòa nhịp thở | Không | Đứng |
| E04 | Bước ngang chạm chân | Không | Đứng, bước |
| E05 | Squat không tạ | Không | Đứng, gối, hông |
| E06 | Chống đẩy vào tường | Không | Đứng, tay |
| E07 | Gập người từ hông | Không | Đứng, hông |
| E08 | Chạm gót phía trước luân phiên | Không | Đứng, bước |
| E09 | Bật nhảy dang tay chân | Không | Đứng, nhảy, gối, tay |
| E10 | Squat ôm tạ đơn | Tạ đơn | Đứng, gối, hông, tay, tải |
| E11 | Kéo tạ đơn khi gập hông | Tạ đơn | Đứng, tay, hông, tải |
| E12 | Cuốn tạ đơn khi đứng | Tạ đơn | Đứng, tay, tải |
| E13 | Kéo giãn dây ngang ngực | Dây kháng lực | Đứng, tay, tải |
| E14 | Cuốn tay với dây kháng lực | Dây kháng lực | Đứng, tay, tải |

## 4. Điều kiện sử dụng và giới hạn

| Nội dung đối chiếu | Yêu cầu đối với danh mục |
| --- | --- |
| Phê duyệt | Theo ADMIN-04, chỉ đưa mẫu đã duyệt và đang hoạt động vào lựa chọn thực tế. Mọi bài tham chiếu phải còn hoạt động và được duyệt, kể cả K và H. Nếu thiếu bài, cần bài thay thế đã duyệt đáp ứng cùng điều kiện hoặc chuyển quản trị viên rà soát. |
| Hồ sơ và mục tiêu | Theo bước 1, bắt buộc chiều cao và cân nặng hiện tại với mọi mẫu. WT-07, WT-08 và WT-09 yêu cầu thêm cân nặng mong muốn. Giảm mỡ và giảm cân được tách theo mục tiêu khai báo, không cam kết mức giảm. |
| Kích thước và tải | Đối chiếu chiều cao với khoảng trống và tầm vận động cần thiết, cân nặng với giới hạn chịu tải của thiết bị nếu có thông số. Khi thiếu căn cứ, cần xác nhận thêm. Không quy đổi số đo thành cấp độ, mức tạ hoặc cường độ. Chưa đặt ngưỡng nhân trắc cho các mẫu nháp. |
| Lịch | Số buổi phải khớp số buổi mong muốn và có đủ ngày rảnh riêng biệt. Mỗi buổi nằm trong thời lượng tối đa, tối đa một buổi mỗi ngày. Giờ mong muốn là tùy chọn. |
| Hạn chế | Kiểm tra từng bài và điều kiện không gian. Ví dụ WT-04 có E09 nên không dùng khi cần tránh nhảy. Chưa khai báo khác với xác nhận không có hạn chế. Không suy ra mức phù hợp từ việc thiếu nhãn. |
| Không có mẫu | Nếu không còn lựa chọn hợp lệ, nêu lý do và giữ kế hoạch hiện hành. Không tự giảm số buổi, bỏ điều kiện hoặc tự sinh bài ngoài thư viện. |

## 5. Phạm vi bao phủ

Danh mục minh họa sáu mục tiêu, ba cấp độ, ba cấu hình thiết bị và bốn mức thời lượng. WT-07 và WT-09 có cùng mục tiêu, cấp độ, lịch và thời lượng để kiểm tra ảnh hưởng của thiết bị. Người có dây có thể đáp ứng điều kiện thiết bị của cả hai. Cách ưu tiên khi có nhiều lựa chọn thuộc bước 4.

Danh mục chưa bao phủ mọi tổ hợp, chẳng hạn một buổi mỗi tuần, buổi dưới 15 phút hoặc người cần tránh tư thế đứng. Đây là các khoảng trống cần báo rõ khi thử thiết kế. Không tự suy rộng rằng một mẫu sẽ phù hợp với mọi hồ sơ cùng mục tiêu.

**Căn cứ** — FitMate Specification v0.2, sheet Dac ta chuc nang (PROF-01 đến PROF-05, PLAN-01, PLAN-04, ADMIN-04), Quy trinh (FLOW-02), Du lieu (WorkoutTemplate, TemplateDay) và các quyết định bổ sung tại bước 1. Số lượng mẫu và nội dung từng buổi là đề xuất của bước 2.
