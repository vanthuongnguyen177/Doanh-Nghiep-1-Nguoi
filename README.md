# Tìm sản phẩm kinh doanh online — quy trình v2

Agent Skill tiếng Việt giúp nghiên cứu sản phẩm cho người chưa chọn ngành hoặc đã có phạm vi ngành. Phiên bản gói **1.0.0**, quy trình nghiệp vụ **v2**.

## Tải gói

Tải [tim-san-pham-online-v2-v1.0.0.zip](tim-san-pham-online-v2-v1.0.0.zip), sau đó giải nén và giữ nguyên thư mục `tim-san-pham-online-v2`.

Gói có `SKILL.md`, quy trình 14 bước, bảng kiểm nghiệm thu, ví dụ kiểm thử, mẫu Excel 11 tab trống, README, giấy phép và báo cáo kiểm tra. Không chứa hồ sơ người dùng, dữ liệu khách hàng hoặc tài khoản dịch vụ.

## Cài và sử dụng

1. Dùng chức năng nhập ZIP/thư mục hoặc thư mục Agent Skills theo hướng dẫn của nền tảng AI đang sử dụng.
2. Giữ `SKILL.md` ở ngay trong thư mục `tim-san-pham-online-v2`; giữ đầy đủ `references`, `assets` và `examples` đi kèm.
3. Xác minh nền tảng nhận diện tên `tim-san-pham-online-v2` trước khi báo cài thành công. Không ghi đè bản có sẵn khi chưa kiểm tra.
4. Gửi câu lệnh dưới đây để bắt đầu.

> Dùng skill tim-san-pham-online-v2 tìm sản phẩm kinh doanh online. Bắt đầu bước 1, làm từng bước để tôi kiểm tra.

Nếu nền tảng chưa hỗ trợ cài Agent Skills, có thể cho AI đọc `SKILL.md` và tài nguyên đi kèm. Đây là cách đọc hướng dẫn, chưa đồng nghĩa đã cài hoặc được tự động nhận diện.

## Câu lệnh nhờ AI tải và cài

Sau khi thư mục này được phát hành tại kho `vanthuongnguyen177/Doanh-Nghiep-1-Nguoi`, có thể dùng:

```text
Hãy tải gói Agent Skill từ:
https://github.com/vanthuongnguyen177/Doanh-Nghiep-1-Nguoi/raw/refs/heads/main/Tim-San-Pham-Online-V2/tim-san-pham-online-v2-v1.0.0.zip

Đọc và kiểm tra nội dung gói trước khi cài. Giữ nguyên thư mục tim-san-pham-online-v2 và cài theo cơ chế Agent Skills của nền tảng hiện tại. Không ghi đè skill có sẵn khi chưa kiểm tra. Xác minh nhận diện, rồi hướng dẫn cách gọi. Nếu thiếu quyền hoặc nền tảng không hỗ trợ, nói rõ giới hạn; không báo thành công khi chưa xác minh.
```

## Các tiêu chí mặc định

- Mốc ban đầu 50 nhóm; tìm thêm nâng tổng lên 100 rồi 200 nhóm.
- Giá bán lẻ **trên 150.000đ/sản phẩm**; đúng 150.000đ không đạt.
- Lượt tìm tại Việt Nam: chính 3.000–10.000/tháng; biên cho phép 2.100–13.000.
- Mỗi nhóm cần hai mẫu giá từ hai nhà bán độc lập và một đầu mối sản phẩm cụ thể.
- Khảo sát đa kênh, đo đúng nhóm/ngách, không dùng số nhóm rộng để chứng minh ngách.
- Bàn giao Excel đúng mẫu 11 tab, phân biệt dữ kiện đã xác nhận và phần còn thiếu.

Đây là tiêu chí nghiên cứu, không bảo đảm sản phẩm có lợi nhuận. Chưa đủ giá vốn/chi phí thì skill không được kết luận lãi. Người dùng có thể sửa rõ các tiêu chí cho lần chạy mới.

## Khả năng và giới hạn đã kiểm tra

Đã kiểm tra cấu trúc, liên kết tài nguyên, ZIP và một ca độc lập ở bước nhận đầu vào. Chưa xác minh cài đặt trên mọi nền tảng hoặc chạy đủ 14 bước nghiên cứu thực bằng gói này. Khả năng mạng, đo từ khóa, đọc sàn và xuất XLSX tùy môi trường; không bắt buộc dùng một công cụ trả phí cụ thể.

## Kiểm tra file tải về

SHA-256 của ZIP:

```text
EDBB848A7480DA6758E2063FE2DCCF50387077B4E34CFA84F76B5A06FFE13945
```

Giấy phép MIT và phạm vi áp dụng được ghi trong file `LICENSE` bên trong gói. Giấy phép không cấp quyền đối với dữ liệu thị trường hoặc tài liệu của bên thứ ba.
