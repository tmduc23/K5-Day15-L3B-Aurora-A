# Reflection — Trần Minh Đức

> Làm ở guide bước 5.3. Mỗi người một file: chép file này thành `reflection/<ten-khong-dau>.md` (viết thường, không dấu). Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.

1. Vai trò + phần mình làm (trỏ tới file / commit):
   Đội trưởng: chia việc (`TEAMS.md`), nộp các checkpoint, giữ `canvas.md` và `spec.md` khớp với số liệu đã chạy (CP1 `3ad6811`, CP3 `40c6f15`).
   Đào data pre-class: `evidence/data-mining.md` mục A2 và `evidence/count_time_btc.py`. Mình đo được 70% (765/1091) câu trả lời của trợ giảng hiện tại không dẫn mốc bài nào, và mỗi lần phải tìm lại mất trung vị 0,9 phút. Số này thay cho con số "5 phút" tự ước tính ở CP3, nên impact giảm từ 122 xuống ≈ 22 giờ/tháng (cận dưới).
   CP4 (`be5e969`): đẩy lượt 4 lên 23/26 (88%) bằng cách tách bước chọn đoạn và bước trả lời trong `codebase/agent.py`, chạy `cost/simulate-3.csv`, làm slide demo.
   Sau CP4: tính năng ôn tập (`db96658`, `8095d2a`) gồm `codebase/quiz.py`, `build_bank.py`, `video_source.py`, `web.py`. Ngân hàng 147 câu (B1 58 · B2 42 · V1 47) nằm ở `data/question_bank.json`.

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   Mình dùng Claude Code để viết script đếm data, soạn nháp `spec.md` / `eval/report.md` từ số đã chạy, sửa code agent, viết tính năng ôn tập và làm slide.
   Những chỗ phải sửa lại output của AI:
   (a) AI để nguyên số "5 phút / lần" tự ước tính. Mình bắt đo lại từ data BTC, ra 0,9 phút, impact giảm gần 6 lần.
   (b) Lần đầu chạy `build_bank.py` bị loại hết 0 câu. Nguyên nhân là model trả `ma_doan` dạng chuỗi và thiếu trường. Mình phải đọc log, thêm bước chuẩn hoá và ví dụ JSON cho từng loại câu.
   (c) Slide AI soạn còn để lại dòng "phần chưa xong" không đúng thực tế, mình phải bỏ.
   (d) AI chấm cột `pass`, nên Nhài phải kiểm tay lại lượt 2 và lượt 4. Mọi URL tham khảo chỉ được lấy từ `data/references.csv` đã kiểm, model không được tự viết link.

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   B21 là câu hỏi thật của học viên: "why you added the negative gradient vector…?". Lượt 1, agent trả "không có trong bài", trong khi B2-07/B2-08 giải thích rõ; một phần lỗi do transcript bài 2 là bản dịch máy. Lượt 3 thêm bước "rà lại" trên cùng 39 đoạn nhưng vẫn trượt.
   Bài học 1: hỏi lại cùng model trên cùng ngữ cảnh không đổi được kết luận, phải đổi ngữ cảnh. Lượt 4 tách bước chọn ≤6 đoạn rồi mới trả lời thì B21 qua.
   Bài học 2: khi kiểm tay, câu trả lời lượt 4 vẫn có ý "bài không nói rõ", nhưng vẫn qua `pass_criterion` vì tiêu chí chỉ kiểm có ý chính và mã hợp lệ. Lần sau mình sẽ đặt tiêu chí kiểm cả khẳng định mâu thuẫn với đoạn trích ngay từ CP2, và chạy lặp ≥3 lần trước khi tin một con số như 88%.
