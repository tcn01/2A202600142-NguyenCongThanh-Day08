# Báo Cáo Cá Nhân — Lab Day 08: RAG Pipeline

**Họ và tên:** Nguyễn Công Thành
**Vai trò trong nhóm:** Eval Owner
**Ngày nộp:** 2026-04-13
**Độ dài:** ~680 từ

---

## 1. Tôi đã làm gì trong lab này?

Tôi phụ trách phần evaluation. 

Cụ thể, tôi thiết kế bộ `test_questions.json` gồm 10 câu hỏi với độ khó từ easy đến hard, phân chia theo 5 category: SLA, Refund, Access Control, HR Policy và Insufficient Context. Với mỗi câu tôi xác định `expected_answer` và `expected_sources` làm ground truth để đo `context_recall` tự động.

Trong `eval.py`, tôi implement 4 hàm scoring: `score_faithfulness`, `score_answer_relevance`, `score_context_recall`, và `score_completeness`. Ba metrics đầu dùng heuristic keyword-overlap (Jaccard) để chạy được hoàn toàn offline, đồng thời tự động upgrade sang LLM-as-Judge khi có API key. Ngoài ra tôi viết `run_scorecard`, `compare_ab` và `generate_scorecard_md` để in kết quả và xuất file markdown.

Công việc của tôi phụ thuộc trực tiếp vào output của `rag_answer()` do Retrieval Owner viết — nếu pipeline trả về `chunks_used` sai format thì toàn bộ scoring sẽ tính sai. Chúng tôi phải đồng nhau về schema của dict trả về trước khi tôi viết eval.

---

## 2. Điều tôi hiểu rõ hơn sau lab này

**Context Recall là metric độc lập với generation.** Trước lab này tôi nghĩ "pipeline tốt" đồng nghĩa với "câu trả lời đúng". Nhưng khi chạy scorecard thật, tôi thấy `context_recall` của baseline đạt 5.00/5 — tức retriever luôn tìm được đúng tài liệu — trong khi `completeness` chỉ đạt 2.10/5. Hai con số này nói lên điều hoàn toàn khác nhau: retriever không phải vấn đề, vấn đề là generation không biết trích xuất thông tin quan trọng từ context đã có sẵn.

Điều này thay đổi cách tôi debug. Thay vì nghĩ ngay đến "thêm tài liệu" hay "đổi model embed", tôi nên nhìn vào prompt grounding trước — vì context đã đúng rồi, chỉ là generation chưa dùng hết.

**Scoring offline bằng keyword-overlap có giới hạn rõ ràng.** Jaccard overlap đo sự trùng lặp từ ngữ, không đo ý nghĩa. Câu trả lời "P1 cần phản hồi trong 15 phút" và "First response SLA for P1 is 15 minutes" có overlap gần bằng 0 dù nghĩa giống hệt nhau. Điều này khiến `score_relevance` bị underestimate trong một số câu, và tôi phải ghi chú rõ trong scorecard rằng điểm heuristic offline là lower bound, không phải điểm tuyệt đối.

---

## 3. Điều tôi ngạc nhiên hoặc gặp khó khăn

Điều tôi không ngờ nhất là **q06 (Escalation P1) bị điểm thấp dù tài liệu có đủ thông tin.** Baseline trả về đoạn về laptop thay vì đoạn về SLA escalation — dù `context_recall = 5` cho thấy source đúng được retrieve. Khi trace lại, tôi phát hiện chunk chứa "10 phút escalation" nằm ở rank 3 trong dense retrieval, nhưng extractive answer lại pick chunk rank 1 (FAQ về laptop) vì overlap từ "sự cố" xuất hiện nhiều trong FAQ hơn.

Giả thuyết ban đầu của tôi là "nếu retriever lấy đúng source thì generation sẽ trả lời đúng". Thực tế không phải vậy — việc chunk nào được chọn vào top-3 rất quan trọng, và rank 1 không nhất thiết là chunk trả lời trực tiếp nhất. Đây là lý do rerank có ý nghĩa thực tế, không chỉ là kỹ thuật thêm cho đẹp.

Khó khăn kỹ thuật là parse JSON từ response của LLM-as-Judge không ổn định — model đôi khi trả về markdown code block thay vì JSON thuần. Tôi phải dùng regex `re.search(r'\{.*?\}', raw, re.DOTALL)` để extract, kèm thêm fallback về `None` nếu parse lỗi.

---

## 4. Phân tích một câu hỏi trong scorecard

**Câu hỏi:** `q05` — "Tài khoản bị khóa sau bao nhiêu lần đăng nhập sai?"

**Baseline:** F=3, R=2, Rc=5, C=1 — tổng 11/20.

Đây là câu easy nhất trong bộ test, expected answer chỉ có một con số: "5 lần". Thế nhưng baseline trả về đoạn về reset mật khẩu (Q: Tôi quên mật khẩu... A: Truy cập https://sso...) thay vì câu trực tiếp về khóa tài khoản.

**Lỗi nằm ở retrieval, không phải generation.** `context_recall = 5` xác nhận source `helpdesk-faq.md` đã được retrieve. Nhưng trong file FAQ, câu hỏi về "khóa tài khoản" và câu hỏi về "quên mật khẩu" nằm cùng section, TF-IDF không phân biệt được vì cả hai đều chứa các từ "tài khoản", "mật khẩu", "đăng nhập". Chunk được chọn (rank 1) là chunk đầu của Section 1 — chứa câu về quên mật khẩu — thay vì câu hỏi thứ hai cùng section.

**Variant (hybrid + rerank):** điểm không thay đổi (3/2/5/1). Hybrid không giúp ích vì BM25 cũng bị ambiguous với cùng keyword pool. Đây là bài học quan trọng: chunking theo section thay vì theo từng Q&A pair khiến nhiều câu hỏi không liên quan bị nhét chung một chunk, gây retrieval noise ngay từ đầu.

**Fix đề xuất:** chunk FAQ theo từng cặp Q&A riêng lẻ thay vì theo section. Một chunk = một câu hỏi + một câu trả lời. Điều này sẽ cải thiện precision mà không cần đổi retrieval strategy.

---

## 5. Nếu có thêm thời gian, tôi sẽ làm gì?

Tôi sẽ thử hai cải tiến cụ thể dựa trên kết quả scorecard:

Một là, **chunk lại file FAQ theo từng cặp Q&A** vì scorecard cho thấy q05, q06 — đều query vào FAQ hoặc section dày — bị nhiễu do chunk quá lớn. Tôi dự kiến `completeness` của q05 sẽ tăng từ 1 lên ít nhất 3.

Hai là, **implement LLM-as-Judge thật cho `score_relevance`** vì metric này hiện tại chỉ đạt 2.80/5 trung bình và bị underestimate do Jaccard không bắt được paraphrase. Với LLM judge, điểm sẽ phản ánh đúng hơn chất lượng thực của answer — đặc biệt quan trọng cho câu q01 (SLA P1) vốn đã trả lời đúng nội dung nhưng bị chấm thấp relevance.

---

*File: `reports/individual/eval_owner.md`*