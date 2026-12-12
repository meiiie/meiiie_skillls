# Ready-to-Use Frontier Research Prompt Templates

Copy and paste any prompt below into Antigravity, Claude Code, Codex, Cursor, or any research/coding agent. Install both `nobel-frontier-research` and `deterministic-codebase` from `meiiie_skillls` first for best results, or paste the prompt directly as a standalone system/kickoff brief.

---

## Prompt 1 — Master Autonomous Frontier Research Kickoff (Any Domain)

> Dùng cho mọi đề tài nghiên cứu / AI / Robotics / Audio / Systems / Vision / Khoa học muốn đi từ gốc rễ lý thuyết → kỹ thuật chuẩn sạch → đột phá sáng chế → bài báo & biểu đồ đạt chuẩn xuất bản.

```text
Áp dụng đầy đủ hai skill `nobel-frontier-research` và `deterministic-codebase` cho dự án [TÊN ĐỀ TÀI / MỤC TIÊU CỦA BẠN] tại thư mục [ĐƯỜNG DẪN THƯ MỤC].

1. TẦM NHÌN & TIÊU CHUẨN ĐỈNH CAO (NORTH STAR):
- Không coi yêu cầu đồ án hay đề bài mẫu là giới hạn cuối cùng; chỉ coi đó là điểm khởi đầu.
- Không coi bài báo Q1 / A* (NeurIPS, ICML, ICLR, IEEE T-RO, IJRR, Interspeech, ICASSP, SOSP...) là đích cuối cùng — đó là cột mốc trên hành trình khám phá thật sự, sáng chế cơ chế/thuật toán mới và hướng tới đóng góp giá trị bền vững cho nhân loại (tâm thế chuẩn Nobel / Turing).
- Tuyệt đối KHÔNG tự phong "Nobel", "SOTA" hay "đột phá" khi chưa có chứng minh toán học/thực nghiệm, kiểm tra prior-art và số liệu khóa cứng.

2. LIÊM CHÍNH KHOA HỌC TUYỆT ĐỐI (KHÔNG TÔ HỒNG):
- Báo cáo thẳng thắn mọi thất bại, suy giảm (regression), top-5 ca tệ nhất, đuôi trễ p99/p99.9 và khoảng cách thật so với SOTA mạnh nhất.
- Cấm tuyệt đối rò rỉ dữ liệu (zero data leakage) và cấm chọn lọc ca đẹp (zero cherry-picking): tách cứng train / mid-train / val / test bằng kiểm thử tự động; khóa 1 cấu hình tham số duy nhất cho toàn bộ benchmark.
- Tách bạch rõ "hạng cân" (League Separation): streaming nhân quả vs offline, zero-shot vs seen, phần cứng thực tế vs cluster lớn.
- Kiểm tra Prior Art nghiêm khắc trước khi đặt tên hay nhận sáng chế: lập bảng `Prior Art vs. Genuine Delta`, ghi nhận đầy đủ tác giả gốc.
- Duy trì sổ nhật ký thực nghiệm theo trình tự thời gian `decisions.tsv` (ghi đủ cả nhánh thất bại và lý do revert).
- Mọi báo cáo và bài báo bắt buộc có mục "Giới hạn trung thực còn tồn tại & Những điều công trình này KHÔNG chứng minh".

3. QUY TRÌNH TỰ HÀNH ĐẾN KHI HOÀN THIỆN:
- Bước 0: Kiểm tra thật cấu hình phần cứng máy hiện tại; đọc sâu sách giáo khoa kinh điển, bài báo nền tảng, SOTA mới nhất và các repo mã nguồn mở hàng đầu trong lĩnh vực.
- Bước 1: Thiết kế kiến trúc sạch, mô-đun hóa theo `deterministic-codebase` (Layers 1–6: kiểu dữ liệu chặt, lint/static analysis 0 cảnh báo, boundary & leakage tests, contract/differential tests, runtime bounds, 1 lệnh `verify` duy nhất + CI), chạy baseline end-to-end thật.
- Bước 2: Giải phẫu điểm nghẽn cấu trúc trên các thử thách khắc nghiệt nhất (OOD, nhiễu cực đoan, ngữ cảnh dài, độ trễ đuôi, sụp đổ mô hình...).
- Bước 3: Liên tục đặt giả thuyết có thể bác bỏ -> thiết kế sáng chế/cơ chế mới -> đo thực nghiệm đa seed -> chạy bảng ablation đầy đủ -> giữ cái thắng ròng, bỏ và ghi nhận cái thua vào `decisions.tsv`.
- Bước 4: Tự phản biện qua 4 góc nhìn đối kháng (Reviewer #2 khó tính, Kỹ sư hệ thống Production, Nhà toán học/Lý thuyết, Người dùng thực tế) + stress test đối kháng + profiling phần cứng thật.
- Bước 5: Xuất bản hoàn chỉnh:
  (a) Toàn bộ biểu đồ chất lượng xuất bản sinh tự động từ file JSON số liệu đã khóa (không gõ tay), kiểm tra trực quan từng ảnh;
  (b) Bản thảo bài báo khoa học LaTeX + BibTeX chuẩn double-blind (không lộ danh tính cá nhân/team trong thân bài);
  (c) Báo cáo kiểm toán trực quan HTML rõ ràng, trung thực tuyệt đối (số liệu `tabular-nums`, bố cục phẳng sạch, đối chiếu thật).

Bạn có toàn quyền tự hành liên tục cho tới khi mọi tiêu chí kiểm chứng thực tế đều đạt. Trình bày ngắn gọn, đi thẳng vào kết quả/lệnh/số liệu/artifact, không xã giao thừa. /goal
```

---

## Prompt 2 — Dedicated Worked Playbook & Kickoff Prompt for Đề 18 Audio (Speech / Voice / Audio AI)

> Thiết kế chuyên biệt cho các bạn làm **Đề 18 Audio** (tổng hợp/chuyển đổi/xử lý tiếng nói, giữ chất giọng xuyên suốt, mid-training / continual adaptation, tách bạch timbre–prosody–nội dung, streaming độ trễ thấp, chống ảo giác / sụp đổ dưới nhiễu OOD).

```text
Áp dụng đầy đủ hai skill `nobel-frontier-research` và `deterministic-codebase` (đặc biệt `references/python-ml-audio-playbook.md`) để thực hiện nghiên cứu & kỹ thuật đỉnh cao cho **Đề 18 Audio**: [MÔ TẢ NGẮN YÊU CẦU CỤ THỂ CỦA ĐỀ 18 — ví dụ: giữ chất giọng xuyên suốt đa lượt/dài hạn, TTS/VC/Speech-to-Speech streaming, mid-training tiếng Việt/đa ngữ, khử nhiễu/tách nguồn...]. Thư mục làm việc: [ĐƯỜNG DẪN].

1. MỤC TIÊU & TÂM THẾ:
- Không dừng ở mức "chạy được demo đề 18". Hướng tới chất lượng vượt chuẩn bài báo Interspeech / ICASSP / NeurIPS / IEEE TASLP và sáng chế cơ chế mới giải quyết tận gốc các bài toán khó nhất của Audio AI (giữ vững bản sắc chất giọng xuyên suốt hàng chục phút/đa cảm xúc, triệt tiêu trôi giọng timbre drift, không ảo giác/lặp chữ/nuốt âm, và đạt độ trễ streaming thực tế).
- Lấy mục tiêu khám phá và đóng góp thực thụ cho nhân loại (tầm nhìn Nobel / Turing) làm kim chỉ nam, nhưng giữ liêm chính khoa học tuyệt đối: KHÔNG tô hồng, KHÔNG gian lận dữ liệu, KHÔNG tự phong đột phá khi chưa chứng minh được.

2. KHẢO SÁT NỀN TẢNG & SOTA (BẮT BUỘC LÀM TRƯỚC KHI CODE):
- Kiểm tra cấu hình máy thật (GPU VRAM, CPU, RAM, ổ cứng, CUDA/PyTorch/ffmpeg).
- Khảo sát sâu tài liệu kinh điển & SOTA Audio/Speech mới nhất liên quan trực tiếp đề 18:
  * Biểu diễn & Codec âm thanh (neural audio codecs, semantic vs acoustic tokens, flow matching / diffusion / autoregressive / hybrid architectures).
  * Bản sắc giọng nói & giữ chất giọng xuyên suốt (speaker embeddings, timbre-prosody-content disentanglement, long-context memory / state-space / recurrent speaker anchoring, mid-training & continual adaptation chống catastrophic forgetting).
  * Xử lý thời gian thực & chống ảo giác (causal streaming, chunk boundary overlap-add / phase continuity, alignment monotonicity & hallucination firewalls).
- Lập bảng **Prior Art vs. Open Bottlenecks** rõ ràng trước khi đề xuất kiến trúc.

3. KIẾN TRÚC SẠCH & DETERMINISTIC CODEBASE (LAYERS 1–6):
- Phân tách rõ các tầng: `domain/` (typed configs, manifests, schemas), `dsp/` (STFT/mel/resampling/loudness tất định), `models/` (pure nn.Module), `train/` (pretrain / mid-train / fine-tune), `eval/` (frozen benchmark suite), `serve/` (causal streaming engine).
- Bắt buộc có bộ test kiểm chứng tự động (`tools/verify.py` + CI):
  * **Zero-Leakage Split Test**: chứng minh bằng code `speaker_id`, `utterance_hash` và `normalized_text` giữa train / mid-train / val / test hoàn toàn rời nhau (khi đánh giá zero-shot / unseen speaker).
  * **Streaming vs. Offline Differential Test**: chứng minh suy luận streaming từng chunk (20/40/80 ms) khớp với causal offline, không click/pop ở biên chunk.
  * **Audio & Tensor Contract Test**: khóa sample rate, kênh, độ dài biên, finite values, peak <= 1.0, khóa seed tất định.
  * **Metric Sanity / Mutation Test**: cố ý bơm nhiễu 0 dB, đổi nhầm giọng người khác, cắt khung hình và chứng minh pipeline chấm điểm phát hiện ngay sự suy giảm.

4. BỘ CHỈ SỐ ĐÁNH GIÁ TOÀN DIỆN & TÁCH HẠNG CÂN (KHÔNG CHỈ NHÌN 1 CON SỐ):
Tách rõ hạng cân (Causal Streaming vs Offline; Seen vs Unseen Zero-Shot Speaker; Tiếng Việt có dấu/thanh điệu vs Đa ngữ/Code-switching; Clean vs Noisy OOD) và đo ĐẦY ĐỦ:
- **Độ nhất quán chất giọng xuyên suốt (Voice / Timbre Consistency):**
  * SECS / Speaker Cosine Similarity (ECAPA-TDNN / WavLM-SV) toàn đoạn VÀ **Timbre Drift Slope** theo thời gian (đầu đoạn vs giữa đoạn vs cuối đoạn dài 1–10 phút, đa cảm xúc, đa lượt hội thoại).
  * Speaker Verification EER và độ ổn định qua chuyển đổi cảm xúc/tốc độ nói.
- **Chất lượng âm học & độ tự nhiên:** UTMOS / DNSMOS (SIG, BAK, OVRL), PESQ, STOI/ESTOI, MCD, F0-RMSE (đặc biệt quan trọng với thanh điệu tiếng Việt!), Log-Spectral Distance.
- **Độ chính xác nội dung & chống ảo giác:** WER / CER (dùng ASR độc lập đã khóa version), tỷ lệ bỏ từ / lặp từ / im lặng vô hạn / hallucination rate dưới prompt khó.
- **Hiệu năng thời gian thực:** RTF (Real-Time Factor), TTFA (Time-To-First-Audio), độ trễ từng chunk `p50 / p95 / p99 / p99.9`, VRAM đỉnh và RAM đỉnh.
- **Khả năng chịu đựng khắc nghiệt (Adversarial / OOD Stress Matrix):**
  * Giọng tham chiếu ngắn (1.5s / 3s) và bị nhiễu nền (SNR 20 -> 0 dB, vang phòng RIR).
  * Câu siêu dài, ngữ cảnh đa lượt, phát âm khó, tên riêng, số liệu, chuyển ngữ (code-switching), mất gói tin (packet loss 5%–30%).
- **Bắt buộc báo cáo `mean ± std`, `median`, `p95`, `p99.9` VÀ phân tích Top-5 mẫu tệ nhất kèm file audio thật để nghe đối chứng** (chống Goodhart's Law!).

5. VÒNG LẶP KHÁM PHÁ, MID-TRAINING & SÁNG CHẾ:
- Thiết kế các thử nghiệm có kiểm soát (ablation đầy đủ cho từng kỹ thuật: ví dụ chiến lược mid-training, cơ chế neo chất giọng dài hạn, cơ chế chống trôi prosody/timbre, hoặc hàng rào chống ảo giác) và ghi đầy đủ mọi nhánh thắng/thua vào `decisions.tsv`.
- So sánh sòng phẳng với ít nhất 2–3 baseline mạnh (cả mở nguồn SOTA lẫn ablation tự rút gọn) trên CÙNG tập test đã khóa.

6. SẢN PHẨM ĐẦU RA CUỐI CÙNG:
- Code sạch, 0 cảnh báo lint/type, chạy được end-to-end bằng 1 lệnh tái lập hoàn toàn.
- Bộ biểu đồ xuất bản sinh trực tiếp từ JSON kết quả (timbre consistency theo thời gian, trade-off chất lượng vs độ trễ TTFA/p99.9, ma trận OOD SNR/packet-loss, bảng ablation, spectrogram/F0 đối chiếu thực).
- Bản thảo bài báo LaTeX + BibTeX chuẩn double-blind (đặt tên phương pháp mang tính học thuật rõ ràng, không rò rỉ danh tính cá nhân/team) + mục Giới hạn trung thực.
- Báo cáo HTML trực quan (rõ ràng, không tô hồng, nhúng/gắn link mẫu audio so sánh A/B thật và top-5 ca lỗi).

Tự hành liên tục cho tới khi hoàn chỉnh toàn bộ và mọi kiểm chứng thực tế đều pass. /goal
```

---

## Prompt 3 — Ruthless Reviewer #2 Self-Audit & Prior-Art Reality Check

> Dùng giữa chừng hoặc trước khi công bố kết quả để tự kiểm toán cực kỳ nghiêm khắc, chặn mọi ảo tưởng tự khen hay lỗ hổng khoa học.

```text
Áp dụng `nobel-frontier-research` (đặc biệt `references/scientific-integrity-gates.md`) để thực hiện một đợt kiểm toán khoa học cực kỳ khắc nghiệt đối với dự án hiện tại tại [ĐƯỜNG DẪN]. Đứng trên 4 vai trò đối kháng: (1) Reviewer #2 khó tính của tạp chí Q1/A*, (2) Kỹ sư hệ thống Production, (3) Nhà toán học/lý thuyết, (4) Người dùng thực tế.

Kiểm tra trực tiếp mã nguồn, log thực nghiệm và số liệu thật (không đoán) để trả lời trung thực tuyệt đối:
1. **Rò rỉ & Thiên lệch:** Có bất kỳ dấu vết data leakage, tuning trên tập test, cherry-picking, hoặc trộn hạng cân (league mixing) nào không?
2. **Prior Art vs. Sáng chế thật:** So với các công trình kinh điển và SOTA mới nhất, phần nào chỉ là kỹ thuật lắp ghép/tối ưu, và phần nào (nếu có) là sáng chế thật sự có đóng góp mới? Lập bảng đối chiếu thẳng thắn.
3. **Điểm yếu nặng nhất:** Chỉ đích danh 3–5 giới hạn nghiêm trọng nhất hiện tại (ca tệ nhất, đuôi trễ p99.9, giả định lý thuyết chưa chứng minh, lỗi generalization OOD).
4. **Sức khỏe mã nguồn (`deterministic-codebase`):** Kiểm tra 7 lớp — còn lỗ hổng phi tất định, file God-object, thiếu test hợp đồng/differential/mutation, hay thiếu CI gate nào không?
5. **Lộ trình đột phá tiếp theo:** Đề xuất 2–3 hướng giải quyết tận gốc (kèm giả thuyết kiểm chứng được và tiêu chí đạt/trượt rõ ràng) để vượt qua các giới hạn khó nhất trên.

Cấm tô hồng, cấm khen xã giao. Chỉ nêu sự thật có bằng chứng từ file/lệnh/số liệu.
```

---

## Prompt 4 — Publication-Ready LaTeX Paper, Reproducible Charts & HTML Audit Report

> Dùng sau khi toàn bộ số liệu thực nghiệm đã khóa xong để xuất bản đồng bộ bài báo LaTeX, biểu đồ chuẩn tạp chí và báo cáo HTML rõ ràng.

```text
Áp dụng `nobel-frontier-research` và `meiiie-explain-clearly` để xuất bản bộ sản phẩm học thuật hoàn chỉnh từ các file JSON thực nghiệm đã khóa tại [ĐƯỜNG DẪN JSON / THƯ MỤC DỰ ÁN]:

1. **Biểu đồ chuẩn xuất bản (Programmatic Figures):**
   - Viết script sinh toàn bộ biểu đồ độ phân giải cao (300 DPI PNG / SVG) đọc TRỰC TIẾP từ các file JSON thực nghiệm đã khóa (cấm gõ cứng số liệu).
   - Mở và kiểm tra trực quan từng ảnh sau khi render: không chồng chữ, trục rõ đơn vị, ký hiệu rõ hạng cân, bảng màu tương phản sạch.
2. **Bản thảo bài báo LaTeX + BibTeX (`paper/`):**
   - Viết đầy đủ các mục chuẩn hội nghị/tạp chí hàng đầu (Abstract, Introduction, Related Work & Prior Art Table, Problem Formulation, Method & Theoretical Analysis, Experimental Setup & Zero-Leakage Protocol, Main Results across Leagues, Ablations & Adversarial Stress Tests, Honest Remaining Limitations, Conclusion).
   - Đặt tên thuật toán/hệ thống sạch chuẩn double-blind (không lọt thông tin cá nhân/team/repo).
   - Mọi trích dẫn trong `.bib` phải là bài báo/sách có thật, đúng tác giả và năm xuất bản.
3. **Báo cáo kiểm toán HTML trực quan (`HTML Clearly`):**
   - Thiết kế phẳng sắc nét (viền 1px, số liệu `tabular-nums`, hỗ trợ light/dark mode, không trang trí rườm rà), trình bày trung thực cả kết quả thắng lẫn top ca tệ nhất và giới hạn còn lại.
   - Kiểm tra trực quan bằng trình duyệt thật trước khi bàn giao.
```
