# FitMate · Phạm vi tạo kế hoạch tập tại nhà

Task #837 · Bước 1 · Căn cứ bản đặc tả FitMate v0.2 ngày 31/12/2026

## Mục tiêu và ranh giới

Người trưởng thành muốn tập tại nhà có thể dùng hồ sơ của mình để nhận một lịch tập tuần, hiểu vì sao lịch phù hợp và xác nhận trước khi lưu. MVP hướng tới người trưởng thành khỏe mạnh. FitMate không chẩn đoán, điều trị hoặc cam kết kết quả thể chất.

IOC yêu cầu xét **mục tiêu, thiết bị, lịch và hạn chế vận động**. Đặc tả bổ sung kinh nghiệm, thời lượng và sở thích. Chủ dự án đã duyệt quy ước bước 1 và bổ sung yêu cầu về chiều cao, cân nặng sau bản v0.2. Tên trường dưới đây dùng để mô tả nghiệp vụ, chưa phải cấu trúc bảng hoặc hợp đồng API.

| Khái niệm | Ý nghĩa và trách nhiệm |
| --- | --- |
| Hồ sơ | Người dùng khai báo và có thể cập nhật. Hệ thống lấy chủ sở hữu từ tài khoản đã xác thực. |
| Mẫu chương trình (`WorkoutTemplate`) | Khung tái sử dụng do quản trị viên quản lý, có mục tiêu, cấp độ, tần suất, thời lượng và các ngày mẫu. Chỉ dùng mẫu đã duyệt, đang hoạt động cùng bài tập hợp lệ trong thư viện. |
| Kế hoạch (`WorkoutPlan`) | Lịch cá nhân gắn với một mẫu, một người dùng, khoảng ngày và phiên bản cụ thể. Thay đổi lịch cá nhân không sửa mẫu dùng chung. |

Luồng chính theo FLOW-01 và FLOW-02 gồm hoàn tất hồ sơ, yêu cầu tạo kế hoạch, kiểm tra điều kiện, xem lịch đề xuất cùng lý do, rồi xác nhận hoặc điều chỉnh đầu vào. Chỉ lịch đã xác nhận mới trở thành lịch cá nhân. Không tự sinh bài ngoài thư viện.

## Dữ liệu đầu vào

“Bắt buộc” áp dụng khi yêu cầu tạo lịch. Người dùng vẫn có thể lưu hồ sơ chưa hoàn chỉnh. Mục tùy chọn không được trở thành điều kiện chặn tạo lịch.

| Dữ liệu | Mức yêu cầu | Biểu diễn và kiểm tra |
| --- | --- | --- |
| Tuổi hoặc ngày sinh | Bắt buộc để xác định phạm vi | Nhận một trong hai. Tuổi tính theo năm tròn tại ngày bắt đầu tuần. Đề xuất phạm vi từ 18 tuổi. Không dùng ngày sinh ở tương lai. |
| Chiều cao (`heightCm`) | Bắt buộc với mọi mục tiêu | Số dương, đơn vị cm, thuộc hồ sơ PROF-01. |
| Cân nặng hiện tại (`currentWeightKg`) | Bắt buộc với mọi mục tiêu | Số dương, đơn vị kg, thuộc hồ sơ PROF-01. Cho phép kiểm tra và cập nhật trước khi tạo lịch. |
| Cân nặng mong muốn (`targetWeightKg`) | Bắt buộc nếu mục tiêu chính là giảm mỡ hoặc giảm cân | Số dương, đơn vị kg, gắn với mục tiêu PROF-02. Mục tiêu chính khác được phép để trống. |
| Giới tính | Tùy chọn | Chỉ hỏi nếu một phép ước tính thực sự cần. |
| Kinh nghiệm | Bắt buộc | Một cấp độ tự khai báo. Đề xuất mới bắt đầu, trung cấp hoặc nâng cao. Không suy ra từ cân nặng hay tuổi. |
| Mục tiêu chính | Bắt buộc | Chọn một mục tiêu. PROF-02 v0.2 có cải thiện sức khỏe, tăng sức bền, tăng cơ, giảm mỡ và duy trì vận động. Yêu cầu bổ sung bao gồm cả trường hợp giảm cân. |
| Mục tiêu phụ và sở thích | Tùy chọn | Mục tiêu phụ khác mục tiêu chính, thời hạn, nhóm cơ quan tâm và loại hình tập. Chỉ ưu tiên trong phạm vi phù hợp. |
| Ngày có thể tập | Bắt buộc | Tập hợp các thứ trong tuần, không lặp. Dùng thứ Hai = 1 đến Chủ nhật = 7. Ít nhất một ngày. |
| Số buổi mong muốn | Bắt buộc | Số nguyên từ 1 đến số ngày rảnh khác nhau. Đề xuất tối đa một buổi mỗi ngày. Ví dụ có bốn ngày rảnh và muốn tập ba buổi thì chỉ xếp ba buổi. |
| Thời lượng tối đa | Bắt buộc | Số phút nguyên dương cho toàn bộ một buổi, kể cả nghỉ giữa bài. Không tự kéo dài để khớp mẫu. |
| Khung giờ mong muốn | Tùy chọn | Khoảng giờ địa phương có giờ bắt đầu trước giờ kết thúc. Thiếu khung giờ vẫn có thể lập lịch theo ngày. |
| Thiết bị | Bắt buộc xác nhận | Danh sách không trùng, ví dụ thảm, tạ đơn, dây kháng lực. Danh sách rỗng đã xác nhận nghĩa là không dụng cụ. Chưa trả lời là thiếu dữ liệu. |
| Hạn chế vận động | Cho phép bỏ qua câu hỏi tùy chọn | Phân biệt chưa khai báo, xác nhận không có và có hạn chế. Khi có, ghi loại vận động cần tránh, ghi chú tùy chọn. Không suy diễn chẩn đoán từ văn bản tự do. |
| Tuần cần lập | Hệ thống cung cấp | Đề xuất tuần từ thứ Hai đến Chủ nhật theo ngày địa phương. Ghi rõ ngày bắt đầu và kết thúc để đối chiếu lịch. |

### Kiểm tra trước khi tạo kế hoạch

Chiều cao và cân nặng hiện tại là tiêu chí đánh giá khi chọn mẫu và thiết kế nội dung buổi tập, kết hợp với kinh nghiệm và các điều kiện vận động. Cân nặng mong muốn mô tả đích người dùng đặt ra. Không tự suy ra mục tiêu cân nặng hoặc cường độ tập từ chênh lệch số kg.

Khi người dùng đổi mục tiêu chính, kiểm tra lại yêu cầu nhập cân nặng mong muốn. Nếu thiếu hoặc sai bất kỳ số đo bắt buộc nào, chỉ rõ trường cần sửa, giữ hồ sơ nháp và chưa tạo lịch. Không yêu cầu nhập lại cân nặng hiện tại nếu hồ sơ đã có giá trị hợp lệ được người dùng xác nhận.

Đối với dữ liệu hạn chế chưa khai báo, giữ trạng thái chưa rõ và cho phép xem lại câu hỏi. Không coi đây là xác nhận không có hạn chế. Nếu chưa đủ căn cứ kiểm tra một bài, không tự động đưa bài đó vào lịch. Khi có cảnh báo rủi ro, hiển thị khuyến nghị tham khảo chuyên gia theo PROF-04.

## Dữ liệu đầu ra

| Kết quả | Nội dung người dùng nhận được |
| --- | --- |
| Có lịch đề xuất | Giải thích cách hồ sơ thể chất, mục tiêu, cấp độ, thiết bị, lịch và hạn chế ảnh hưởng đến lựa chọn mẫu và bài tập. Hiển thị tuần, số buổi, ngày tập và ngày nghỉ. Cho phép xác nhận hoặc sửa điều kiện. |
| Thiếu hoặc sai dữ liệu | Chỉ rõ trường cần bổ sung hoặc sửa, giữ các câu trả lời hợp lệ. Ví dụ yêu cầu bốn buổi nhưng chỉ có ba ngày rảnh thì cần điều chỉnh một trong hai thông tin. |
| Chưa thể xác định mức phù hợp | Nêu điều kiện chưa kiểm tra được hoặc cảnh báo cần xem xét. Không tự gỡ hạn chế hoặc lưu lịch có bài chưa đủ căn cứ. |
| Không có mẫu phù hợp | Giải thích điều kiện không đáp ứng, cho phép người dùng chủ động sửa đầu vào. Nếu thư viện thiếu nội dung hợp lệ, báo chưa có chương trình khả dụng. Giữ kế hoạch hiện hành nếu có. |

### Nội dung tối thiểu của một kế hoạch

- **Tuần** có người sở hữu, tham chiếu mẫu, phiên bản, trạng thái xác nhận, khoảng ngày và số buổi. Chỉ chủ tài khoản xem được kế hoạch cá nhân.
- **Ngày** có ngày cụ thể và loại ngày tập hoặc ngày nghỉ. Ngày nghỉ không tính là bỏ lỡ. PLAN-02 hiển thị trạng thái sắp tới, đã hoàn thành hoặc bỏ lỡ cho ngày tập theo dữ liệu thực tế.
- **Buổi** có nhóm cơ hoặc trọng tâm, tổng số phút dự kiến, thiết bị cần dùng và danh sách bài theo thứ tự.
- **Bài** có mã hoặc tham chiếu thư viện, tên, số hiệp và số lần mỗi hiệp hoặc thời lượng tính bằng giây tùy loại, thời gian nghỉ nếu có. Không nhầm số giây của bài với số phút của buổi.

## Căn cứ kiểm tra cho các bước sau

| Nguồn trong spec v0.2 | Điều cần đối chiếu |
| --- | --- |
| Tong quan B24:B25, Cong nghe & NFR dòng 18 | Phạm vi người dùng và mẫu được kiểm duyệt. |
| Dac ta chuc nang dòng 8–12, PROF-01 đến PROF-05 | Tách thông tin hồ sơ, điều kiện bắt buộc và sở thích. |
| Dac ta chuc nang dòng 13–14 và 34, PLAN-01, PLAN-02, ADMIN-04 | Chọn mẫu đang hoạt động, giải thích lựa chọn, hiển thị lịch và chi tiết từng buổi. |
| Quy trinh dòng 5–6, Du lieu dòng 6–15 | Từ hồ sơ đến kế hoạch đã xác nhận, có thể truy ngược về mẫu. |

Ở bước kiểm thử thiết kế, mỗi hồ sơ trong 5 hồ sơ giả lập phải có đầu vào, mẫu mong đợi, lý do và lịch tuần đủ chi tiết để đối chiếu từng buổi. Kiểm tra riêng tình huống không có mẫu phù hợp. Chỉ ghi nhận nghiệm thu sau khi mentor đồng ý.

Danh mục mẫu, ERD, thứ tự lọc và xếp hạng, bộ hồ sơ cụ thể và wireframe thuộc các bước sau. Bước này chưa triển khai API, database hay giao diện Flutter.
