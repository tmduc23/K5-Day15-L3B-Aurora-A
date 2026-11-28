# Reflection — Trần Minh Đức

1. Vai trò + phần mình làm (trỏ tới file / commit):
   Mình là đội trưởng nhóm Aurora, phụ trách PM (chia việc, nộp CP1–CP4), đào data pre-class, canvas / spec, agent lượt 4 và tính năng ôn tập. Mình điền `canvas.md` (7 dòng A1), `TEAMS.md`, `spec.md` §0–§1 ở CP1 (commit `3ad6811`), rồi `spec.md` §2–§6, `cost/personas.yaml`, `README.md`, `AGENTS.md` ở CP3 (commit `40c6f15`). Mình đào chat log BTC và bình luận YouTube (`evidence/data-mining.md`, `evidence/count_time_btc.py`): 656/1091 (60%) lượt trả lời kéo theo tua lại / hỏi tiếp, 765/1091 (70%) câu trả lời không dẫn mốc bài nào, mỗi lần tìm lại mất trung vị 0,9 phút. Từ đó impact ≈ 22 giờ học viên / tháng (cận dưới). Ở CP4 (commit `be5e969`), mình tách bước chọn đoạn và bước trả lời trong `codebase/agent.py`, đưa lượt 4 lên 23/26 (88%), chạy mô phỏng `cost/simulate-3.csv` và làm slide demo. Sau CP4, mình thêm tính năng ôn tập (commit `db96658`, `8095d2a`, `733783e`): tạo đề `codebase/quiz.py`, trang web tải video `codebase/web.py`, ngân hàng 147 câu `data/question_bank.json` (B1 58 · B2 42 · V1 47).

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   Mình dùng Claude Code để viết script đếm data (`count_chat_btc.py`, `count_comments.py`, `count_time_btc.py`), soạn nháp `spec.md` / `eval/report.md` / `cost/cost-estimate.md` từ số đã chạy, sửa code agent, viết tính năng ôn tập và làm slide. Chỗ phải sửa:
   - Bản CP3 dùng con số "5 phút / lần tìm lại" do tự ước tính, ra 122 giờ / tháng. Mình bắt đo lại từ data BTC, ra 0,9 phút, nên impact chỉ còn ≈ 22 giờ.
   - Lần đầu chạy `build_bank.py`, AI loại hết, ra 0 câu, vì model trả `ma_doan` dạng chuỗi và thiếu trường. Mình đọc log, thêm bước chuẩn hoá và ví dụ JSON cho từng loại câu (commit `8095d2a`).
   - Link tham khảo chỉ được lấy từ `data/references.csv` đã kiểm mở được, không để model tự viết URL.

   Bài học: số AI đưa ra phải truy được về file nguồn, không có nguồn thì ghi rõ "tự ước tính".

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   B20 là câu hỏi thật từ bình luận: "training set và test set là gì, cần bao nhiêu dữ liệu cho train / validation / test?". Câu này trượt cả 4 lượt. Lượt nào trợ giảng cũng trả "không có trong bài" cho cả câu, trong khi B2-12 có nói mạng học trên dữ liệu có nhãn rồi kiểm trên ảnh mới chưa thấy (đúng khoảng 96%). Chỉ phần "cần bao nhiêu dữ liệu" là bài không nói. Lượt 3 thêm bước rà lại, lượt 4 tách bước chọn đoạn, vẫn không sửa được. Câu hỏi thật của học viên hay lẫn phần có trong bài với phần ngoài bài, và model có xu hướng từ chối cả câu. Lỗi này không sai kiến thức nhưng bắt học viên tự tua tìm lại, đúng pain 60% mà sản phẩm muốn bớt. Mình học được: khi đào data, nên đếm riêng nhóm câu "nửa trong nửa ngoài bài" và đưa thêm loại câu này vào bộ câu thử từ CP2. Khi viết spec, phải ghi rõ luật "trả lời phần có trong bài, nói rõ phần nào bài không đề cập" thay vì chỉ có hai lựa chọn trả lời hoặc từ chối.
