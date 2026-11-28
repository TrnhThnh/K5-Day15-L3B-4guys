# Reflection - Lưu Nguyễn Chí Đức

## 1. Vai trò và phần việc

Mình làm phần code và agent: luồng xử lý trong `codebase/agent.py`, nối model ở `codebase/ai.py`, thiết kế ở [spec §4](../spec.md), và demo trực tiếp.
Mình chọn thêm hướng đơn giao vào bệnh viện vì muốn nhắm vào người thật sự cần, như người nằm viện cần có đồ ăn đúng chế độ.
Ở CP2 mình dựng spec §0-§7, sơ đồ, bản chạy thử ở chế độ giả và bộ câu thử đầu tiên (commit `608f821`).
Lượt 2 được 24/24 nhưng đo trên chính bộ câu đã dùng để sửa lỗi, nên mình thêm 6 câu giữ riêng H01-H06, viết [`eval/stability.py`](../eval/stability.py) chạy mỗi câu 3 lần (commit `a076a05`) và [`eval/trace.py`](../eval/trace.py) để mở trace khi giám khảo hỏi.
Sau CP4 mình tự thử demo và thấy 4 chỗ chưa ổn: nhắc 2 đơn thì agent chỉ trả lời 1, có lúc hoàn tiền mà không xin lỗi, nháp hoàn không báo cho ai duyệt, và người xem không biết trong đơn có gì.
Mình sửa cả 4 (xử lý nhiều đơn, luôn xin lỗi và cảm ơn, mã yêu cầu và hàng chờ duyệt, tab Đơn hàng và Chờ duyệt), rồi chạy lượt 4, 5 để kiểm hồi quy (commit `3d6974b`, `a0e909f`).

## 2. AI hỗ trợ và chỗ phải sửa

Mình dùng Claude Code để viết phần lớn code và tài liệu, và để nghiên cứu xem nên giữ D1 hay chuyển sang D2; mình quyết hướng, chia việc và kiểm kết quả trên trace.
Bản đầu của `eval/stability.py` chỉ so loại hành động nên báo 30/30 câu khớp; soát trace thì thấy H04 có lần chuyển người mức `normal` thay vì `high`, nên phải sửa phép kiểm để so cả mức ưu tiên, số đúng là 29/30.
Bộ câu giữ riêng lúc đầu có 8 câu, đưa tổng lên 32, vượt khung 20-30 câu của đề, nên cắt còn 6.
Model viết "60000đ" thay vì "60.000đ" mà hậu kiểm vẫn cho qua vì cùng chữ số, nên mình cho code đưa sẵn chuỗi số tiền đã định dạng để model chép.

## 3. Bài học từ H04

H04 là đơn giao vào bệnh viện cho người vừa mổ, phải kiêng dầu mỡ, mà món giao tới lại trái chế độ.
Agent lần nào cũng chuyển nhân viên, nhưng 2/6 lần chỉ để mức `normal`, vì mức ưu tiên lại dựa vào nhãn `wrong_item` model gắn ở bước trích ý (`python eval/trace.py run-3 H04`).
Bài học của mình: quyết định liên quan an toàn thì đừng để đi qua nhãn của model; nhóm đã cho code quyết tiền nhưng vẫn để model quyết gián tiếp mức ưu tiên.
Sau CP4 mình chuyển hẳn quyết định này sang code: đơn bệnh viện có `diet_note` mà khiếu nại không phải thiếu món thì luôn mức `high`; độ ổn định 4 và 5 cho H04 ra `high` cả 6 lần.
Vì sửa theo chính câu này nên H04 không còn tính là câu giữ riêng; kết quả phần giữ riêng vẫn là 5/6 của lượt 3.
