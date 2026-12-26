# Danh sách repo OCR / TTS / STT tiếng Việt

Danh sách các repository liên quan đến xử lý tiếng Việt bằng OCR, TTS và STT/ASR, được tổng hợp từ bản tin GitHub hằng ngày bắt đầu ngày 24/11/2026.

- **Cập nhật lần cuối:** 26/12/2026
- **Tổng số:** 213 repo

## Quy ước phân loại

- **OCR**: nhận dạng chữ trong ảnh hoặc tài liệu quét.
- **TTS**: chuyển chữ thành giọng nói.
- **STT/ASR**: chuyển giọng nói thành chữ.
- Mỗi repo chỉ xuất hiện một lần, theo chức năng chính. Repo có nhiều chức năng ngang nhau được xếp vào mục **Kết hợp / đa năng**.
- Ngày ghi nhận là ngày repo xuất hiện trong bản tin hằng ngày, không nhất thiết là ngày tạo repo.

## Mục lục

- [OCR — Nhận dạng chữ](#ocr) — 49 repo
- [TTS — Chuyển chữ thành giọng nói](#tts) — 43 repo
- [STT/ASR — Chuyển giọng nói thành chữ](#stt-asr) — 25 repo
- [Kết hợp / đa năng](#ket-hop) — 72 repo
- [Benchmark, nghiên cứu và tài nguyên hỗ trợ](#benchmark) — 24 repo

<a id="ocr"></a>

## OCR — Nhận dạng chữ

- [duckvhuynh/quickcopy](https://github.com/duckvhuynh/quickcopy) — Live Text OCR tiếng Việt trên Windows, viết bằng Rust. *(Ghi nhận 24/11/2026)*
- [tsudev-org/tsuscan](https://github.com/tsudev-org/tsuscan) — Quét và OCR tài liệu tiếng Việt ngay trên thiết bị, đồng bộ mã hóa đầu-cuối. *(Ghi nhận 24/11/2026)*
- [LangTieu/image-extraction-engine](https://github.com/LangTieu/image-extraction-engine) — Động cơ trích xuất hình ảnh dạng mô-đun, gồm OCR và trích bảng tiếng Việt/Anh. *(Ghi nhận 25/11/2026)*
- [lequoccuong141/VN-InvoiceParser](https://github.com/lequoccuong141/VN-InvoiceParser) — OCR và phân tích hóa đơn điện tử tiếng Việt bằng AI/LLM, xuất Excel. *(Ghi nhận 26/11/2026)*
- [NguyenVu01/Versakit-OCR-Pipeline](https://github.com/NguyenVu01/Versakit-OCR-Pipeline) — OCR lai Marker trên GPU và Gemini API cho PDF quét tiếng Việt, xuất Markdown/DOCX. *(Ghi nhận 26/11/2026)*
- [canhhocit/CampusHub-OCR](https://github.com/canhhocit/CampusHub-OCR) — OCR căn cước công dân bằng PaddleOCR và FastAPI. *(Ghi nhận 27/11/2026)*
- [KhoaJayxie/idp-invoice-extraction](https://github.com/KhoaJayxie/idp-invoice-extraction) — Trích xuất hóa đơn bằng PP-OCRv6 trên CUDA, trích trường thông tin và giao diện người dùng rà soát. *(Ghi nhận 27/11/2026)*
- [Meg-0911/OCR](https://github.com/Meg-0911/OCR) — Không gian xây dựng ngữ liệu song song Hán Nôm–Quốc ngữ, OCR cả chữ Nôm và chữ Quốc ngữ. *(Ghi nhận 28/11/2026)*
- [LeTuanAnhHCMUS/Vietnamese-Handwritten-OCR-Fine-Tuning-DeepSeek-OCR](https://github.com/LeTuanAnhHCMUS/Vietnamese-Handwritten-OCR-Fine-Tuning-DeepSeek-OCR) — Tinh chỉnh DeepSeek-OCR bằng LoRA cho chữ viết tay tiếng Việt. *(Ghi nhận 29/11/2026)*
- [AnhTuan2111/trat-ai](https://github.com/AnhTuan2111/trat-ai) — Đọc văn bản hành chính tiếng Việt, trích số ký hiệu, ngày, trích yếu và người ký; chạy CPU bằng PaddleOCR + VietOCR. *(Ghi nhận 30/11/2026)*
- [thoaitr/SnippingTool](https://github.com/thoaitr/SnippingTool) — Chụp màn hình Windows, ghi chú, làm mờ, ghim ảnh và OCR tiếng Việt. *(Ghi nhận 30/11/2026)*
- [batman1m2001-cyber/doc-scan](https://github.com/batman1m2001-cyber/doc-scan) — OCR tài liệu quét tiếng Việt trên CPU bằng PP-OCRv6 + VietOCR trên ONNX Runtime. *(Ghi nhận 01/12/2026)*
- [philipsgn/vn-invoice-extractor](https://github.com/philipsgn/vn-invoice-extractor) — OCR và trích dữ liệu hóa đơn Việt Nam bằng PaddleOCR + VietOCR. *(Ghi nhận 01/12/2026)*
- [nguyenduchai/ViePDF](https://github.com/nguyenduchai/ViePDF) — Ứng dụng PDF native cho macOS, OCR trên máy, chú thích, che thông tin và xử lý trang. *(Ghi nhận 02/12/2026)*
- [NgocMinh000/mineru-vietocr-engine](https://github.com/NgocMinh000/mineru-vietocr-engine) — Động cơ OCR tài liệu tiếng Việt offline, kết hợp pipeline MinerU với bộ nhận dạng VietOCR. *(Ghi nhận 03/12/2026)*
- [phatnguyen196-solverboiz/paper-tally](https://github.com/phatnguyen196-solverboiz/paper-tally) — Kỹ năng cho AI agent trích hóa đơn tiếng Việt bằng OCR local, xuất JSON có kiểm tra và kèm benchmark. *(Ghi nhận 03/12/2026)*
- [phatnguyen196-solverboiz/clause-atlas](https://github.com/phatnguyen196-solverboiz/clause-atlas) — Bàn làm việc bằng chứng cho hợp đồng mẫu tiếng Việt: OCR local, truy hồi song ngữ và trích dẫn kiểm chứng theo trang. *(Ghi nhận 03/12/2026)*

- [khanhnqgiakhang-bot/pdf-sang-word](https://github.com/khanhnqgiakhang-bot/pdf-sang-word) — Chuyển PDF sang Word, gồm PDF quét bằng OCR Tesseract, có tự động cập nhật. *(Ghi nhận 05/12/2026)*
- [nguyenluunhatminh02/OpenDocAI](https://github.com/nguyenluunhatminh02/OpenDocAI) — Động cơ xử lý tài liệu tự host: PDF/ảnh thành đầu ra có cấu trúc, truy vết được, kèm benchmark OCR ưu tiên tiếng Việt. *(Ghi nhận 06/12/2026)*
- [Nuiiie/hoadon2sheet](https://github.com/Nuiiie/hoadon2sheet) — Chuyển hóa đơn PDF/ảnh sang Excel chạy local, có kiểm tra dữ liệu và bước người dùng rà soát. *(Ghi nhận 06/12/2026)*
- [ndkhoa0704/ocr-pipeline](https://github.com/ndkhoa0704/ocr-pipeline) — Ứng dụng web OCR tiếng Việt: máy chủ Bun + TypeScript có giới hạn tần suất, Tesseract (vie) và VietOCR, đóng gói Docker. *(Ghi nhận 07/12/2026)*
- [nhutruong-struct/struct-pdf-to-word](https://github.com/nhutruong-struct/struct-pdf-to-word) — Plugin cho Claude Code/Codex chuyển PDF thành Word chuẩn, giữ nguyên nội dung, công thức và bảng thật, có kiểm tra tự động và rà soát độc lập; gắn chủ đề OCR/TCVN tiếng Việt. *(Ghi nhận 08/12/2026)*
- [devops-king-max/docflow](https://github.com/devops-king-max/docflow) — Kiểm tra hồ sơ tự động bằng OCR PaddleOCR + VietOCR kết hợp AI qua OpenCode Go. *(Ghi nhận 09/12/2026)*
- [dopaminemeocam/FinSightAI](https://github.com/dopaminemeocam/FinSightAI) — Pipeline trích xuất báo cáo tài chính tiếng Việt bằng OCR, nhận dạng cấu trúc bảng và hậu xử lý bằng LLM thành dữ liệu có cấu trúc. *(Ghi nhận 10/12/2026)*
- [NhanHuy07/ocr-hoa-don](https://github.com/NhanHuy07/ocr-hoa-don) — OCR hóa đơn bán lẻ tiếng Việt bằng Streamlit và Tesseract. *(Ghi nhận 10/12/2026)*
- [nhoktinku4/vietocr-gpkd](https://github.com/nhoktinku4/vietocr-gpkd) — OCR Giấy phép kinh doanh (doanh nghiệp và hộ kinh doanh) bằng VietOCR kết hợp Docling Layout Heron và PP-OCRv4 chạy GPU CUDA. *(Ghi nhận 11/12/2026)*
- [mythn2001-maker/scan_app](https://github.com/mythn2001-maker/scan_app) — Quét giấy tờ tự tìm viền, nắn phẳng, thẻ ID/CCCD lên A4, ký tên, OCR tiếng Việt offline, xuất PDF nhẹ hoặc PDF tìm kiếm được. *(Ghi nhận 13/12/2026)*
- [phuocnguyen90/paraOCR](https://github.com/phuocnguyen90/paraOCR) — Pipeline OCR song song thật cho xử lý tài liệu quy mô lớn, hỗ trợ EasyOCR, PaddleOCR và Tesseract, tối ưu cho tiếng Việt, có giao diện web, chạy local hoặc Google Colab. *(Ghi nhận 14/12/2026)*
- [NgocMinh000/ocr-rag-2-chat](https://github.com/NgocMinh000/ocr-rag-2-chat) — Động cơ OCR tài liệu tiếng Việt offline: pipeline MinerU kết hợp bộ nhận dạng VietOCR (mã nguồn công khai, mô hình/bánh xe phân phối riêng). *(Ghi nhận 15/12/2026)*
- [ng-dung12055/hoc-may-nang-cao-ocr-cong-van](https://github.com/ng-dung12055/hoc-may-nang-cao-ocr-cong-van) — Tinh chỉnh VietOCR và soát chính tả sau OCR cho công văn tiếng Việt. *(Ghi nhận 15/12/2026)*
- [PhucDong2006/DACN_Nhan_Dien_Bien_So_Xe](https://github.com/PhucDong2006/DACN_Nhan_Dien_Bien_So_Xe) — Nhận dạng biển số xe Việt Nam bằng YOLOv11n kết hợp VietOCR, đối chứng EasyOCR/OpenCV và lưu lịch sử vào cơ sở dữ liệu. *(Ghi nhận 16/12/2026)*

- [thang1834/ocr-land-forms](https://github.com/thang1834/ocr-land-forms) — Mẫu pipeline OCR biểu mẫu thửa đất tiếng Việt bằng RapidOCR, trích trường thông tin và kiểm tra tính hợp lệ. *(Ghi nhận 17/12/2026)*
- [TuanMinh21/AddressOCR](https://github.com/TuanMinh21/AddressOCR) — Phát hiện và nhận dạng địa chỉ tiếng Việt trên biển hiệu. *(Ghi nhận 17/12/2026)*

- [huynhtoanthang304/vietnamese-receipt-kie](https://github.com/huynhtoanthang304/vietnamese-receipt-kie) — Tinh chỉnh mô hình Qwen-VL bằng QLoRA để trích xuất thông tin hóa đơn tiếng Việt trên bộ MC-OCR 2021. *(Ghi nhận 18/12/2026)*
- [Gnoltd/quet-tai-lieu](https://github.com/Gnoltd/quet-tai-lieu) — Quét tài liệu ngay trong trình duyệt: nắn phẳng, OCR tiếng Việt, xuất PDF. *(Ghi nhận 18/12/2026)*
- [thachtanapsi/read_report](https://github.com/thachtanapsi/read_report) — Thu thập, đọc và đối chiếu báo cáo tài chính Việt Nam, OCR và xuất dữ liệu panel ra Excel. *(Ghi nhận 18/12/2026)*
- [Marx477/QuetTaiLieu](https://github.com/Marx477/QuetTaiLieu) — Quét tài liệu Android với OCR tiếng Việt chạy trên máy, fork từ OpenScan (Apache-2.0). *(Ghi nhận 19/12/2026)*
- [NamAnh-dev/fakebill](https://github.com/NamAnh-dev/fakebill) — Kiểm tra biên lai chuyển khoản giả: OCR tiếng Việt, đọc số tiền bằng chữ, kiểm tra mã CRC của VietQR, đối chiếu nhất quán và phân tích mức lỗi nén ảnh (ELA). *(Ghi nhận 19/12/2026)*
- [QuangNew/VietOCR_Handwriting](https://github.com/QuangNew/VietOCR_Handwriting) — Hệ thống OCR chữ viết tay tiếng Việt đầu-cuối, có tùy chọn sửa lỗi bằng BARTpho, ứng dụng Windows/Android, cổng Raspberry Pi và trang quản trị web. *(Ghi nhận 19/12/2026)*

- [Marx477/QuetTaiLieu-iOS](https://github.com/Marx477/QuetTaiLieu-iOS) — Quét tài liệu iOS native bằng VisionKit, OCR tiếng Việt bằng Vision, xuất PDF A4. *(Ghi nhận 20/12/2026)*
- [tuanbe27/pdf-tools-desktop](https://github.com/tuanbe27/pdf-tools-desktop) — Công cụ PDF trên Windows kèm phòng thí nghiệm OCR tiếng Việt chạy offline. *(Ghi nhận 20/12/2026)*

- [cuongnm221094-a11y/DocScanPro](https://github.com/cuongnm221094-a11y/DocScanPro) — Quét tài liệu Android 100% offline: tự căn chỉnh tài liệu bằng AI (DocAligner LCNet-100 ONNX), OCR tiếng Việt và xuất PDF, có APK trong Releases. *(Ghi nhận 22/12/2026)*
- [teamfuturetime/document-inteligence](https://github.com/teamfuturetime/document-inteligence) — Nền tảng xử lý tài liệu tiếng Việt: OCR chạy local, trích xuất hóa đơn bằng AI, người dùng rà soát và xuất nhiều định dạng, có ứng dụng web và Android. *(Ghi nhận 22/12/2026)*

- [thanhnndev/click-to-do-linux](https://github.com/thanhnndev/click-to-do-linux) — Click to Do cho Linux: phím tắt đóng băng màn hình, bấm vào chữ (OCR tiếng Việt chính xác), liên kết và mã QR để sao chép, che vùng hoặc lấy màu. *(Ghi nhận 23/12/2026)*
- [phucth2309/VNOCR](https://github.com/phucth2309/VNOCR) — OCR sách tiếng Việt kèm sửa chính tả, kết hợp PaddleOCRv6, VietOCR và DeepSeek. *(Ghi nhận 23/12/2026)*
- [tranlynhathao/VN-Receipt-Extraction](https://github.com/tranlynhathao/VN-Receipt-Extraction) — Đọc người bán, địa chỉ, ngày giờ và tổng tiền từ ảnh hóa đơn tiếng Việt, khoanh vị trí từng giá trị trên ảnh; pipeline OCR hai giai đoạn bằng mô hình mở. *(Ghi nhận 23/12/2026)*
- [hoaitruan/waler-21](https://github.com/hoaitruan/waler-21) — Chụp màn hình và OCR tiếng Việt offline siêu nhẹ (mô hình ONNX FP16 6,26 MB), ghim ảnh lên màn hình. *(Ghi nhận 23/12/2026)*

- [conkiubebong/tigr_ocr](https://github.com/conkiubebong/tigr_ocr) — OCR chữ trên màn hình viết thuần bằng ngôn ngữ Tigr, hỗ trợ tiếng Việt và ASCII, chạy trên Windows và Android. *(Ghi nhận 24/12/2026)*

- [wwm100107-creator/quet-chu](https://github.com/wwm100107-creator/quet-chu) — Biến ảnh chụp trang sách thành Word, PDF, văn bản; chạy ngay trên máy, tự ghép hình chụp gần; Windows, Linux, macOS. *(Ghi nhận 25/12/2026)*
<a id="tts"></a>

## TTS — Chuyển chữ thành giọng nói

- [pnnbao97/VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS) — TTS tiếng Việt nhân bản giọng tức thì, chạy trên thiết bị, suy luận CPU thời gian thực, âm thanh 48 kHz. *(Ghi nhận 24/11/2026)*
- [RinNguyens/Parrot-TTS](https://github.com/RinNguyens/Parrot-TTS) — TTS tiếng Việt chạy local, tinh chỉnh từ CosyVoice3. *(Ghi nhận 25/11/2026)*
- [NguyenSiTrung/VieNeuTTSApp](https://github.com/NguyenSiTrung/VieNeuTTSApp) — Ứng dụng desktop offline dùng VieNeu-TTS v3 Turbo, nhân bản giọng và tạo sách nói từ EPUB. *(Ghi nhận 27/11/2026)*
- [chim2le44/nghe-doc-tts](https://github.com/chim2le44/nghe-doc-tts) — Ứng dụng Android đọc sách offline bằng Android TTS và VieNeu-TTS v3 Nano. *(Ghi nhận 27/11/2026)*
- [kanefamily-hamhochoi/vieneu-tts-studio](https://github.com/kanefamily-hamhochoi/vieneu-tts-studio) — Studio VieNeu-TTS 48 kHz, nhân bản giọng zero-shot và tạo podcast nhiều giọng trên web. *(Ghi nhận 28/11/2026)*
- [nguyenthanhmrt/cit-voice-clone](https://github.com/nguyenthanhmrt/cit-voice-clone) — Nhân bản giọng và TTS tiếng Việt 48 kHz offline/cloud bằng VieNeu-TTS v3 Turbo. *(Ghi nhận 29/11/2026)*
- [datmt/tiny-voca-vi](https://github.com/datmt/tiny-voca-vi) — TTS giọng miền Bắc siêu nhẹ khoảng 4,5 triệu tham số, 24 kHz, chạy hoàn toàn trong trình duyệt bằng WASM. *(Ghi nhận 30/11/2026)*
- [Meo-beep/lili-eleven-tts](https://github.com/Meo-beep/lili-eleven-tts) — Backend TTS tiếng Việt dùng ElevenLabs. *(Ghi nhận 01/12/2026)*
- [tuyenht/GiongViet](https://github.com/tuyenht/GiongViet) — Đọc văn bản tiếng Việt offline bằng VieNeu-TTS, hỗ trợ nguồn tệp, clipboard, URL/Drive và chuẩn hóa văn bản hành chính. *(Ghi nhận 02/12/2026)*
- [Mikeung/metalio-4plus-firmware](https://github.com/Mikeung/metalio-4plus-firmware) — Firmware mã nguồn mở cho máy đọc sách Metalio E-Ink 4 Plus: giao diện tiếng Việt, EPUB/TXT, TTS và cập nhật OTA. *(Ghi nhận 03/12/2026)*
- [archi-ai-labs/archi-tts](https://github.com/archi-ai-labs/archi-tts) — TTS tiếng Việt giọng miền Bắc chạy local cho lồng tiếng video qua MCP, dùng giọng VieNeu và nhân bản OmniVoice. *(Ghi nhận 03/12/2026)*
- [sinhsac/vieneu-studio](https://github.com/sinhsac/vieneu-studio) — Studio giọng nói tiếng Việt tự host: TTS 48 kHz, podcast, sách nói MP3, lồng tiếng theo phụ đề SRT, nhân bản giọng và API tương thích OpenAI TTS. *(Ghi nhận 04/12/2026)*

- [webdev-toanpham/vieneu-tts-web](https://github.com/webdev-toanpham/vieneu-tts-web) — TTS tiếng Việt chạy hoàn toàn trong trình duyệt bằng ONNX Runtime Web/WebAssembly, không cần máy chủ hay Python. *(Ghi nhận 05/12/2026)*
- [HoaPham98/Onas-Audio](https://github.com/HoaPham98/Onas-Audio) — Ứng dụng đọc sách nói tiếng Việt/Anh offline trên thiết bị bằng VieNeu-TTS v3 Turbo, viết bằng Flutter và Rust. *(Ghi nhận 05/12/2026)*
- [kuteo-git/vieneu-server](https://github.com/kuteo-git/vieneu-server) — Máy chủ TTS tiếng Việt dùng VieNeu-TTS, phơi qua API âm thanh tương thích OpenAI. *(Ghi nhận 06/12/2026)*
- [sswizzz/SpeakVie](https://github.com/sswizzz/SpeakVie) — Ứng dụng desktop TTS tiếng Việt offline 100%, nhân bản giọng và lồng tiếng theo phụ đề SRT bằng VieNeu-TTS, viết bằng Rust và Python. *(Ghi nhận 06/12/2026)*
- [traxanhnet6/doc-van-ban-mobile](https://github.com/traxanhnet6/doc-van-ban-mobile) — Phần mềm đọc văn bản offline nhiều giọng trên di động bằng VieNeu-TTS. *(Ghi nhận 06/12/2026)*
- [uranium89/azure-tts-agent](https://github.com/uranium89/azure-tts-agent) — TTS Azure cho AI agent: thư viện, CLI và máy chủ MCP, hỗ trợ tiếng Việt và tiếng Anh. *(Ghi nhận 07/12/2026)*
- [klmlt2008khang-hash/vnNaturalVoiceStudio](https://github.com/klmlt2008khang-hash/vnNaturalVoiceStudio) — TTS 25 giọng tiếng Việt tự nhiên nhiều vùng miền, tiện ích bổ sung cho trình đọc màn hình NVDA. *(Ghi nhận 07/12/2026)*
- [rubykachu/agent-real-talk](https://github.com/rubykachu/agent-real-talk) — Đạo diễn giọng nói local cho podcast/truyện/thuyết minh: đưa kịch bản cho agent, nhận audio như người thật nói; tiếng Việt bằng VieNeu-TTS và 10 ngôn ngữ khác bằng Qwen3-TTS. *(Ghi nhận 08/12/2026)*
- [DEHA-GLOBAL-PTE-LTD/sonasi-vietnamese-tts](https://github.com/DEHA-GLOBAL-PTE-LTD/sonasi-vietnamese-tts) — TTS tiếng Việt chạy trên thiết bị cho nền tảng Apple, viết bằng Swift. *(Ghi nhận 08/12/2026)*
- [tuannhh/vieneu-studio](https://github.com/tuannhh/vieneu-studio) — MISA Voice Studio: ứng dụng đọc văn bản tiếng Việt và nhân bản giọng chạy trên Windows, phát triển trên nền VieNeu-TTS. *(Ghi nhận 09/12/2026)*
- [totoro-light/tts-service](https://github.com/totoro-light/tts-service) — Dịch vụ TTS chạy local tương thích OpenAI, dùng Kokoro, Piper và VieNeu cho tiếng Anh, Nhật và Việt, có phát trực tuyến. *(Ghi nhận 10/12/2026)*
- [Linhbhi/viet-tts-c99](https://github.com/Linhbhi/viet-tts-c99) — Động cơ TTS tiếng Việt 5 giọng viết bằng C99 thuần + WASM, không phụ thuộc ngoài, mô hình 1,1–1,7 MB, khoảng 9 lần thời gian thực trên ARM64 NEON. *(Ghi nhận 11/12/2026)*
- [tvpsoft/VoiceOverStremio](https://github.com/tvpsoft/VoiceOverStremio) — Thuyết minh tiếng Việt cho phim Stremio trong IINA: đọc phụ đề tiếng Việt bằng VieNeu-TTS chạy local. *(Ghi nhận 11/12/2026)*
- [tuanpmt/vtts](https://github.com/tuanpmt/vtts) — TTS song ngữ siêu nhỏ chạy trọn trên vi điều khiển ESP32, có giọng Việt + Anh (nam-1, nu-10), mô hình 1,2–2,6 MB, không cần mạng hay đám mây. *(Ghi nhận 12/12/2026)*
- [Cuongyd196/cit-voice-studio](https://github.com/Cuongyd196/cit-voice-studio) — Studio TTS miễn phí chạy offline trên máy cá nhân, giọng tự nhiên tiếng Việt và hơn 30 ngôn ngữ khác. *(Ghi nhận 14/12/2026)*
- [Biubiu82/bambu-breeze](https://github.com/Biubiu82/bambu-breeze) — Mô hình TTS tiếng Việt trọng số mở 82 triệu tham số, tinh chỉnh từ Kokoro-82M, đọc đủ thanh điệu, số/ngày/đơn vị/công thức và chạy nhanh hơn thời gian thực trên CPU. *(Ghi nhận 16/12/2026)*
- [zeroweight-ai/ZeroTTS](https://github.com/zeroweight-ai/ZeroTTS) — TTS tiếng Việt zero-shot nhân bản giọng từ 3 giây âm thanh mẫu, phát trực tuyến thời gian thực trên CPU, không cần GPU. *(Ghi nhận 16/12/2026)*
- [letrungdung224/doc-van-ban](https://github.com/letrungdung224/doc-van-ban) — Đọc văn bản tiếng Việt/Anh bằng giọng sẵn có của trình duyệt trong một file HTML duy nhất, xử lý hoàn toàn trên máy. *(Ghi nhận 16/12/2026)*
- [adamwang99/adam-tts](https://github.com/adamwang99/adam-tts) — TTS tiếng Việt và nhân bản giọng chạy trên máy Windows cá nhân, miễn phí cho mục đích phi thương mại. *(Ghi nhận 17/12/2026)*
- [vuisme/VieNeu-TTS-Rust](https://github.com/vuisme/VieNeu-TTS-Rust) — VieNeu-TTS v3 Turbo viết thuần Rust: TTS tiếng Việt 48 kHz, nhân bản giọng không cần huấn luyện thêm, API HTTP tương thích OpenAI. *(Ghi nhận 19/12/2026)*
- [DongLaoAI/donglao-tts](https://github.com/DongLaoAI/donglao-tts) — TTS Việt–Anh nhân bản giọng không cần huấn luyện thêm, chuyển ngữ giữa chừng câu, phát trực tuyến thời gian thực; công bố 19 ms tới âm đầu tiên và 87 MiB RAM trên CPU. *(Ghi nhận 19/12/2026)*
- [DinhVietKhoi/viet-voice](https://github.com/DinhVietKhoi/viet-voice) — Studio TTS tiếng Việt chạy CPU trên máy, 10 giọng Việt, đọc truyện dài và xuất WAV, không cần GPU. *(Ghi nhận 19/12/2026)*

- [vifast-oss/ViFastTts](https://github.com/vifast-oss/ViFastTts) — Giọng đọc tiếng Việt chạy trên CPU bằng ONNX (mô hình âm học + bộ tổng hợp sóng), chạy local ngay trong trình duyệt qua WASM và ONNX Runtime Web. *(Ghi nhận 22/12/2026)*
- [hauvuvan/OmniVoiceStudio](https://github.com/hauvuvan/OmniVoiceStudio) — Tổng hợp và nhân bản giọng nói AI tiếng Việt cho macOS Apple Silicon. *(Ghi nhận 22/12/2026)*
- [DungDev1204/LoiKe](https://github.com/DungDev1204/LoiKe) — Lời Kể cho Windows: đọc truyện tiếng Việt và xuất MP3 bằng giọng AI ngoại tuyến hoặc trực tuyến. *(Ghi nhận 22/12/2026)*

- [thanh-tl/vieneu-nano-rs](https://github.com/thanh-tl/vieneu-nano-rs) — API TTS tiếng Việt viết bằng Rust + ONNX Runtime tối ưu CPU, tương thích OpenAI, xuất MP3, đóng gói Docker, dựa trên VieNeu-TTS v3 Nano. *(Ghi nhận 24/12/2026)*
- [safari3308/audiobook](https://github.com/safari3308/audiobook) — Studio và trình phát sách nói tự host, dùng dịch vụ VieNeu-TTS để đọc tiếng Việt. *(Ghi nhận 24/12/2026)*

- [luongducthangDS/vi-doc2audio](https://github.com/luongducthangDS/vi-doc2audio) — Tài liệu tiếng Việt thành audio đọc chính xác: chuẩn hoá số/ngày/tiền cho TTS, MP3 + phụ đề. *(Ghi nhận 25/12/2026)*
- [nhatbien/dibinano](https://github.com/nhatbien/dibinano) — Giọng đọc tiếng Việt 1 MB, chạy trên CPU và trình duyệt (ONNX, Apache-2.0). *(Ghi nhận 25/12/2026)*
- [SubeDOD/sao-tts-translator](https://github.com/SubeDOD/sao-tts-translator) — Đọc và dịch phụ đề game/phim theo thời gian thực sang tiếng Việt, 67 giọng offline không cần GPU, phiên âm tên riêng. *(Ghi nhận 26/12/2026)*
- [duchuynh311/F5TTSVoiceClone](https://github.com/duchuynh311/F5TTSVoiceClone) — Nhân bản giọng tiếng Việt zero-shot offline trên Android bằng F5-TTS chạy ONNX Runtime ARM64. *(Ghi nhận 26/12/2026)*

<a id="stt-asr"></a>

## STT/ASR — Chuyển giọng nói thành chữ

- [kaisye/vietnote-asr](https://github.com/kaisye/vietnote-asr) — ASR tiếng Việt có pha tiếng Anh, streaming trên CPU bằng Zipformer 78M và sherpa-onnx. *(Ghi nhận 25/11/2026)*
- [gnolnos/Wyoming-Vietnamese-ASR](https://github.com/gnolnos/Wyoming-Vietnamese-ASR) — ASR tiếng Việt qua giao thức Wyoming cho Home Assistant. *(Ghi nhận 27/11/2026)*
- [protungtq/vietnote-asr-android](https://github.com/protungtq/vietnote-asr-android) — ASR tiếng Việt offline trên Android bằng VietNote-Zipformer-78M và sherpa-onnx. *(Ghi nhận 27/11/2026)*
- [nguyencanhtrung/asr-studio](https://github.com/nguyencanhtrung/asr-studio) — Trích xuất, phân tích và tóm tắt cuộc họp song ngữ Việt–Anh. *(Ghi nhận 27/11/2026)*
- [kiettang974/a-sir](https://github.com/kiettang974/a-sir) — STT tiếng Việt trên thiết bị và tạo biên bản họp bằng AI, xuất Word/Excel. *(Ghi nhận 28/11/2026)*
- [gawgua/minimate-server](https://github.com/gawgua/minimate-server) — Máy chủ FastAPI nhận âm thanh push-to-talk từ ESP32-S3, ASR tiếng Việt bằng Qwen3-ASR và phân loại ý định. *(Ghi nhận 28/11/2026)*
- [gawgua/minimate-esp32s3-client](https://github.com/gawgua/minimate-esp32s3-client) — Client ESP32-S3 push-to-talk với micro INMP441 và màn hình OLED SSD1306. *(Ghi nhận 28/11/2026)*
- [FrxshSpamzL2/QUAN-Transcribe](https://github.com/FrxshSpamzL2/QUAN-Transcribe) — ASR tiếng Việt nhanh bằng mô hình CTC trên EmbeddingGemma 2, nhận dạng trong một lần chạy. *(Ghi nhận 01/12/2026)*
- [nhathoang0110/eliana-asr](https://github.com/nhathoang0110/eliana-asr) — Nhận dạng giọng nói tiếng Việt offline và streaming với cùng một bộ trọng số mô hình. *(Ghi nhận 04/12/2026)*
- [UncleTien/Vietnamese-English-CodeSwitching-ASR](https://github.com/UncleTien/Vietnamese-English-CodeSwitching-ASR) — Nghiên cứu cải thiện nhận dạng từ khóa tiếng Anh trong lời nói tiếng Việt có chuyển mã ngôn ngữ. *(Ghi nhận 04/12/2026)*
- [apase95/PhoWhisper-Live](https://github.com/apase95/PhoWhisper-Live) — STT tiếng Việt bằng PhoWhisper-small và CTranslate2, hướng tới streaming thời gian thực. *(Ghi nhận 04/12/2026)*

- [NgocMinh000/stt-ensemble](https://github.com/NgocMinh000/stt-ensemble) — STT tiếng Việt kết hợp nhiều mô hình: Cohere Transcribe, Gipformer và Pyannote. *(Ghi nhận 07/12/2026)*
- [trinhhgiang/VieAccentASR-KD](https://github.com/trinhhgiang/VieAccentASR-KD) — Chưng cất tri thức bền vững theo nhóm cho ASR tiếng Việt đa phương ngữ, dùng wav2vec2 + CTC-DRO. *(Ghi nhận 08/12/2026)*
- [webdev-toanpham/whisper-web](https://github.com/webdev-toanpham/whisper-web) — Nhận dạng giọng nói tiếng Việt ngay trong trình duyệt bằng PhoWhisper-small của VinAI, tinh chỉnh trên 844 giờ tiếng Việt. *(Ghi nhận 09/12/2026)*
- [minhtilab/voicenote](https://github.com/minhtilab/voicenote) — Ghi chú dán và quản lý việc siêu nhẹ trên Windows (khoảng 26 MB RAM), có đọc chính tả tiếng Việt. *(Ghi nhận 09/12/2026)*
- [xulytiengviet/BoxSpeech](https://github.com/xulytiengviet/BoxSpeech) — BoxSpeech-nano: mô hình ASR tiếng Việt chỉ 14M tham số, bản int8 nặng 20 MB, chạy offline trên điện thoại hoặc CPU yếu không cần gọi API. *(Ghi nhận 11/12/2026)*
- [hoannh2004/qwen3-asr-vi](https://github.com/hoannh2004/qwen3-asr-vi) — Tinh chỉnh Qwen3-ASR-0.6B cho tiếng Việt chen tiếng Anh, đánh giá WER/CS-WER trên 6 tập công khai, demo Colab + Gradio, mô hình trên Hugging Face. *(Ghi nhận 11/12/2026)*
- [TuyenNguyenTran/meeting-transcripts-vi](https://github.com/TuyenNguyenTran/meeting-transcripts-vi) — Chuyển ghi âm họp tiếng Việt thành biên bản gắn tên người nói tự động bằng Soniox và dấu vân giọng pyannote chạy local. *(Ghi nhận 12/12/2026)*
- [AdeliaHoang/Vi-Asian-Streaming-ASR-NeMo](https://github.com/AdeliaHoang/Vi-Asian-Streaming-ASR-NeMo) — Nhận dạng giọng nói thời gian thực tiếng Việt và đa ngôn ngữ châu Á, tinh chỉnh NVIDIA NeMo FastConformer, tối ưu bằng TensorRT. *(Ghi nhận 14/12/2026)*
- [Violetta147/PBL6](https://github.com/Violetta147/PBL6) — Nguyên mẫu nghiên cứu phụ đề chuyển giọng nói tiếng Việt thành chữ trên kính thông minh. *(Ghi nhận 15/12/2026)*
- [wblekhoa/speakease](https://github.com/wblekhoa/speakease) — Đọc chính tả trên macOS ưu tiên tiếng Việt: giữ phím, nói, chữ được dán ở bất cứ đâu; nhận dạng trên thiết bị và làm sạch bằng Apple Intelligence. *(Ghi nhận 15/12/2026)*

- [drquochoai/Flowtype-by-bsquochoainew](https://github.com/drquochoai/Flowtype-by-bsquochoainew) — Đọc chính tả trên Windows: giữ phím tắt rồi nói, Gemini Live chuyển giọng thành chữ, AI biên tập/dịch rồi tự dán vào ô đang gõ; Tauri 2 + Rust, một file exe khoảng 4 MB. *(Ghi nhận 17/12/2026)*

- [nguyenthanhnam14112-wq/ViSlim](https://github.com/nguyenthanhnam14112-wq/ViSlim) — ASR tiếng Việt đa phương ngữ chạy offline, ưu tiên riêng tư: nén mô hình 967 MB xuống 137,6 MB ONNX 4-bit, WER 9,89%, kèm ứng dụng Flutter. *(Ghi nhận 18/12/2026)*

- [TBHNhien/voice-bridge](https://github.com/TBHNhien/voice-bridge) — Ứng dụng web chuyển giọng nói thành chữ song ngữ Việt–Anh bằng Faster-Whisper chạy local, tùy chọn API Groq/Gemini. *(Ghi nhận 20/12/2026)*

- [tranlynhathao/VN-Medical-Speech-Recognition](https://github.com/tranlynhathao/VN-Medical-Speech-Recognition) — Chép lời giọng nói y tế tiếng Việt lẫn tên thuốc tiếng Anh ngay trong trình duyệt, mô hình 450M tham số tinh chỉnh nhãn đã sửa, lưu 4-bit. *(Ghi nhận 26/12/2026)*

<a id="ket-hop"></a>

## Kết hợp / đa năng

Nhóm này gồm các repo kết hợp nhiều chức năng như OCR + dịch, STT + TTS, xử lý video, lồng tiếng, studio đa năng hoặc AI chạy trên thiết bị.

- [PhamTienThang2510/MangaForge](https://github.com/PhamTienThang2510/MangaForge) — Dịch truyện tranh mã nguồn mở: OCR, xóa chữ gốc, dịch theo ngữ cảnh và chèn chữ tiếng Việt. *(Ghi nhận 25/11/2026)*
- [Phuc2405/converter](https://github.com/Phuc2405/converter) — OCR PDF/Word tiếng Việt và chép lời video ngay trên thiết bị. *(Ghi nhận 26/11/2026)*
- [dovanviet04112004/esp-sr](https://github.com/dovanviet04112004/esp-sr) — Chuỗi xử lý giọng nói tiếng Việt trên vi điều khiển ESP32-S3. *(Ghi nhận 26/11/2026)*
- [anhtahaylove/thanh-am-studio](https://github.com/anhtahaylove/thanh-am-studio) — Studio TTS/STT tiếng Việt chạy local trên Windows bằng Tauri, Rust và React. *(Ghi nhận 26/11/2026)*
- [Sleepy2608/PDF-Lingua](https://github.com/Sleepy2608/PDF-Lingua) — Trích xuất chữ từ PDF, dịch, tóm tắt và hỏi đáp bằng AI; OCR bằng Tesseract. *(Ghi nhận 27/11/2026)*
- [bupznguyen/bds-video-generator](https://github.com/bupznguyen/bds-video-generator) — Tự động tạo video ngắn bất động sản 9:16 bằng Remotion, ảnh vệ tinh Esri và VieNeu-TTS offline. *(Ghi nhận 28/11/2026)*
- [TRANDONGXYZ/ReelRecipeExtractor](https://github.com/TRANDONGXYZ/ReelRecipeExtractor) — Ứng dụng macOS trích nguyên liệu và cách nấu từ video nấu ăn Facebook tiếng Việt bằng nhận dạng giọng nói, OCR và Apple Intelligence. *(Ghi nhận 29/11/2026)*
- [erjokoi-tech/Media2MD-Studio](https://github.com/erjokoi-tech/Media2MD-Studio) — Chuyển video, audio, tài liệu, PDF quét OCR tiếng Việt và liên kết YouTube/TikTok/Reels sang Markdown/Text. *(Ghi nhận 29/11/2026)*
- [dinhnguyenminhhoang/comic-video-studio-](https://github.com/dinhnguyenminhhoang/comic-video-studio-) — Ứng dụng desktop Tauri + Rust biến chương truyện tranh thành video thuyết minh YouTube bằng xử lý ảnh local, AI viết kịch bản, TTS và FFmpeg. *(Ghi nhận 29/11/2026)*
- [HThiuhiu/live-translate](https://github.com/HThiuhiu/live-translate) — Dịch giọng nói tiếng Anh sang tiếng Việt gần thời gian thực trên Windows, chạy local trên CPU. *(Ghi nhận 29/11/2026)*
- [ngav1491/open-notebook](https://github.com/ngav1491/open-notebook) — Fork Open Notebook với giao diện tiếng Việt, tìm kiếm toàn văn, OCR tiếng Việt, chat RAG và phân quyền MCP. *(Ghi nhận 30/11/2026)*
- [quanganh208/chatofy](https://github.com/quanganh208/chatofy) — Dịch giọng nói thời gian thực Việt–Anh–Trung và họp video có dịch trực tiếp, tự host trên CPU. *(Ghi nhận 30/11/2026)*
- [kenzings-ng/VietHoaTruyen](https://github.com/kenzings-ng/VietHoaTruyen) — Việt hóa truyện tranh trên Windows: tải từ liên kết/PDF, OCR, dịch bằng Gemini và dán chữ lên tranh. *(Ghi nhận 01/12/2026)*
- [namtit2932k/dubtool](https://github.com/namtit2932k/dubtool) — Lồng tiếng và tạo phụ đề video đa ngôn ngữ sang tiếng Việt trên Windows, ASR/TTS offline. *(Ghi nhận 01/12/2026)*
- [HuuThang0512/vidub](https://github.com/HuuThang0512/vidub) — Tạo phụ đề và lồng tiếng video tiếng Việt bằng Whisper, Gemini và VieNeu/Edge TTS. *(Ghi nhận 01/12/2026)*
- [hanssamapro/antigravity-video-translate](https://github.com/hanssamapro/antigravity-video-translate) — Kỹ năng dịch video cho Antigravity: faster-whisper tạo phụ đề, dịch Trung–Việt, che phụ đề gốc và lồng tiếng Edge-TTS. *(Ghi nhận 02/12/2026)*
- [ducdinh-codehub/rn-easy-ai](https://github.com/ducdinh-codehub/rn-easy-ai) — AI trên thiết bị cho React Native: TTS tiếng Việt, xác minh giọng nói, OCR tiếng Việt và suy luận ONNX offline. *(Ghi nhận 02/12/2026)*
- [leesanhoon/game-vietnamese-narrator](https://github.com/leesanhoon/game-vietnamese-narrator) — Đọc phụ đề tiếng Việt trong game thành giọng nói, offline trên GPU với độ trễ thấp. *(Ghi nhận 03/12/2026)*
- [phatnguyen196-solverboiz/tabletalk-vi](https://github.com/phatnguyen196-solverboiz/tabletalk-vi) — Đặt bàn bằng giọng nói tiếng Việt, cho phép ngắt lời, dùng Vosk STT streaming và Piper TTS local. *(Ghi nhận 03/12/2026)*
- [tranngocduvnvp/yt-dubbing](https://github.com/tranngocduvnvp/yt-dubbing) — Tự động lồng tiếng YouTube từ tiếng Anh sang tiếng Việt, canh từng câu theo vị trí trong video và xuất phụ đề song ngữ. *(Ghi nhận 03/12/2026)*
- [KL-GreenCrab/AI-Video-Studio](https://github.com/KL-GreenCrab/AI-Video-Studio) — Ứng dụng desktop tăng cường video, tải Douyin, nhận dạng giọng nói Trung/Anh, OCR và dịch phụ đề sang tiếng Việt. *(Ghi nhận 04/12/2026)*

- [truongbang/MotionFly](https://github.com/truongbang/MotionFly) — Plugin Claude Code làm video tiếng Việt trọn gói: kịch bản, giọng VieNeu, nhạc nền, dựng hình bằng code và phụ đề. *(Ghi nhận 05/12/2026)*
- [quynhneo/pdf_to_audio_book](https://github.com/quynhneo/pdf_to_audio_book) — Chuyển sách PDF, kể cả bản quét qua OCR, thành sách nói MP3 chia theo chương bằng giọng thần kinh tiếng Việt và tiếng Anh. *(Ghi nhận 06/12/2026)*
- [Wangamrt/LabelWise](https://github.com/Wangamrt/LabelWise) — Hỏi đáp nhãn thực phẩm đa phương thức bằng RAG có trích dẫn kiểm chứng (CLIP, BLIP, OCR, FLAN-T5), tiếng Việt và tiếng Anh. *(Ghi nhận 07/12/2026)*
- [rakusvn-tttuan/viet-voice](https://github.com/rakusvn-tttuan/viet-voice) — Giọng nói tiếng Việt tự host kết hợp TTS và STT. *(Ghi nhận 07/12/2026)*
- [kietnguyen-0902/vi-pdf-summarizer](https://github.com/kietnguyen-0902/vi-pdf-summarizer) — Tóm tắt PDF/ảnh tài liệu tiếng Việt đầu-cuối bằng Smart OCR Router (Qwen2.5-VL-3B), Qwen2.5-7B-Instruct và lớp kiểm chứng sự thật 3 tầng. *(Ghi nhận 08/12/2026)*
- [oocsng/context-that-remembers](https://github.com/oocsng/context-that-remembers) — Dịch manga Nhật sang tiếng Việt, theo dõi ai xưng hô với ai qua các trang và hồi tưởng; có OCR. *(Ghi nhận 08/12/2026)*
- [tlphaphach/loop-talr](https://github.com/tlphaphach/loop-talr) — Quy trình 3 bước chi phí 0 cho nhà sáng tạo Việt: sinh truyện bằng AI miễn phí, tổng hợp thuyết minh TTS tiếng Việt, ghép với video nền lặp. *(Ghi nhận 08/12/2026)*
- [moch1oka/PDFTranslator](https://github.com/moch1oka/PDFTranslator) — Dịch PDF theo cách BallonsTranslator: phát hiện chữ, OCR, xóa chữ gốc, dịch, xếp chữ và vẽ lại, mặc định Anh sang Việt. *(Ghi nhận 09/12/2026)*
- [ductruongvu23/video-remake-vi](https://github.com/ductruongvu23/video-remake-vi) — Dựng lại video thành bản tiếng Việt: chép lời, viết lại giữ ý, giọng VieNeu-TTS và đồ họa chuyển động; kỹ năng cho Claude Code/Codex. *(Ghi nhận 09/12/2026)*
- [minhtilab/esp32-firmware](https://github.com/minhtilab/esp32-firmware) — Firmware ESP32-S3 cho giọng nói AI và IoT: STT/TTS tiếng Việt, âm thanh hai codec và cập nhật qua mạng. *(Ghi nhận 09/12/2026)*
- [nihs-labs/flash-trans-ai](https://github.com/nihs-labs/flash-trans-ai) — Dịch màn hình thời gian thực Việt/Anh/Nhật, OCR và dịch chạy hoàn toàn offline trên CPU. *(Ghi nhận 10/12/2026)*
- [luongvancong/video-vietsub](https://github.com/luongvancong/video-vietsub) — Biến video thành bản thuyết minh tiếng Việt kèm phụ đề mềm, dùng whisper.cpp, DeepSeek và TTS. *(Ghi nhận 10/12/2026)*
- [williamdomm/live-translator](https://github.com/williamdomm/live-translator) — Dịch phim trên thiết bị, ưu tiên riêng tư: nhận dạng giọng nói Whisper/Cohere, dịch bằng LLM local và TTS thần kinh thành phụ đề/lồng tiếng thời gian thực. *(Ghi nhận 10/12/2026)*
- [AnhNgo18/TA-LiveSub](https://github.com/AnhNgo18/TA-LiveSub) — Dịch phụ đề game và video thời gian thực sang tiếng Việt, đọc bằng giọng AI. *(Ghi nhận 11/12/2026)*
- [TakiAcademy-AI/taki-converter](https://github.com/TakiAcademy-AI/taki-converter) — Chuyển tài liệu hàng loạt ngay trên máy (Word, Excel, PowerPoint, PDF, ảnh) kèm OCR tiếng Việt, mã nguồn AGPL-3.0. *(Ghi nhận 12/12/2026)*
- [navihat/video-studio](https://github.com/navihat/video-studio) — Website tạo video chạy hoàn toàn local với giọng đọc tiếng Việt VieNeu-TTS và nhân bản giọng, dùng được cho mục đích thương mại. *(Ghi nhận 12/12/2026)*
- [nngocnd/receptionist-robot](https://github.com/nngocnd/receptionist-robot) — Robot lễ tân hội thoại giọng nói Việt/Anh bằng LiveKit Agents, có từ đánh thức, nhận dạng giọng và bộ nhớ dài hạn trên Postgres. *(Ghi nhận 12/12/2026)*
- [ekt0810/so-cong-no-ai](https://github.com/ekt0810/so-cong-no-ai) — Ứng dụng Android Sổ Công Nợ AI: OCR ảnh thật, quản lý công nợ, VietQR và ESP32. *(Ghi nhận 12/12/2026)*
- [MachHongHai/HaizFlow](https://github.com/MachHongHai/HaizFlow) — Ứng dụng Windows miễn phí tải, dịch, tạo phụ đề và lồng tiếng video bằng mô hình local, nhân bản giọng, xử lý hàng loạt và che phụ đề gốc bằng OCR. *(Ghi nhận 12/12/2026)*
- [htcuong27/subtitle-translator](https://github.com/htcuong27/subtitle-translator) — Ứng dụng web chạy trên máy và CLI tạo phụ đề tiếng Việt/Anh bằng Whisper, OCR và AI; chọn vùng OCR, chỉnh SRT, xử lý hàng loạt, xuất MP4. *(Ghi nhận 13/12/2026)*
- [ThienTan142/DOANTN](https://github.com/ThienTan142/DOANTN) — Nhận dạng ngôn ngữ ký hiệu tiếng Việt liên tục bằng CTC, tra gloss thành chữ và phát giọng tiếng Việt cục bộ. *(Ghi nhận 13/12/2026)*
- [qvinh8726/VietSub-Studio](https://github.com/qvinh8726/VietSub-Studio) — Quy trình Windows mã nguồn mở: OCR phụ đề video Douyin/MP4, xem trước vùng cắt chỉnh được, hàng đợi tuần tự, dịch bằng Gemini Notebook thành phụ đề SRT tiếng Việt đã kiểm chứng. *(Ghi nhận 14/12/2026)*
- [thanhpham1108/viet-story-video](https://github.com/thanhpham1108/viet-story-video) — Kỹ năng cho Codex dựng phim kể chuyện tiếng Việt với VieNeu, hoạt họa, bản đồ và phụ đề đồng bộ; năm mẫu cho sách, Qur’an, Kinh Thánh, lịch sử và xã hội. *(Ghi nhận 14/12/2026)*
- [bao1scada/tiktok-video-automation](https://github.com/bao1scada/tiktok-video-automation) — Tạo video dọc TikTok/Shorts tự động quanh MoneyPrinterTurbo, kịch bản tiếng Việt UTF-8, thuyết minh TTS và dựng bằng FFmpeg. *(Ghi nhận 14/12/2026)*
- [vietcodexcom/vietcodex-api-mcp](https://github.com/vietcodexcom/vietcodex-api-mcp) — Máy chủ MCP (chuẩn kết nối cho AI agent) từ xa cho VietCodex Unified API: OCR phụ đề cứng video, ASR âm thanh, OCR bảng PDF tiếng Việt. *(Ghi nhận 15/12/2026)*
- [congtam88/Tamkun](https://github.com/congtam88/Tamkun) — Dịch truyện tranh Nhật/Trung sang tiếng Việt trực tiếp trên màn hình Windows, dò vùng chữ bằng OpenCV và dịch qua Gemini/Groq/OpenRouter, không cần GPU rời. *(Ghi nhận 16/12/2026)*

- [dearboy9x9/Kiendle-ereader-Android](https://github.com/dearboy9x9/Kiendle-ereader-Android) — Ứng dụng Android đọc sách và nghe truyện AI tiếng Việt (EPUB, PDF, PRC, MOBI, DOCX, CBZ), lật trang 2D, tua ±10 giây ở màn hình khóa, miễn phí, không quảng cáo. *(Ghi nhận 17/12/2026)*
- [minhhoang2007/offline-vietnamese-voice-assistant](https://github.com/minhhoang2007/offline-vietnamese-voice-assistant) — Trợ lý giọng nói tiếng Việt hoàn toàn offline trên Samsung Galaxy A15: Qwen3.5-0.8B, Zipformer-vi tinh chỉnh và VieNeu-TTS INT8, lớp phủ Android. *(Ghi nhận 17/12/2026)*

- [ttamZ1/SnapTranslate](https://github.com/ttamZ1/SnapTranslate) — Dịch vùng màn hình Windows và Android không cần API key, chỉ giữ dữ liệu trong RAM: OCR offline RapidOCR/WinRT/ML Kit, lớp phủ dịch tại chỗ và TTS. *(Ghi nhận 18/12/2026)*
- [nguyentatkiem/voxreader](https://github.com/nguyentatkiem/voxreader) — VoxReader: ứng dụng Flutter đọc sách và web bằng giọng AI offline (VieNeu v3 Turbo, Piper, Kokoro-82M), kèm OCR, ghi chú và dịch. *(Ghi nhận 18/12/2026)*
- [subelips/avdub-pipeline](https://github.com/subelips/avdub-pipeline) — Quy trình 3 giai đoạn tự động bản địa hóa và lồng tiếng video bằng Whisper, Demucs, Qwen-VL và VieNeu-TTS. *(Ghi nhận 18/12/2026)*
- [Nhwt666/Yomira](https://github.com/Nhwt666/Yomira) — Tiện ích trình duyệt dịch truyện tranh có ngữ cảnh: dò chữ bằng PP-OCRv5 chạy local trên WebGPU/WASM, bộ nhớ dòng thời gian 4 lớp và dán chữ che khung thông minh; có chủ đề tiếng Việt. *(Ghi nhận 19/12/2026)*

- [mthangtr/cabin](https://github.com/mthangtr/cabin) — Tiện ích Chrome lồng tiếng Việt cho video YouTube tiếng Anh bằng VieNeu-TTS chạy local, phát đồng bộ và dịch qua Codex CLI hoặc Claude Code. *(Ghi nhận 20/12/2026)*
- [vanthuonghi/avatar-vietvoice-auto](https://github.com/vanthuonghi/avatar-vietvoice-auto) — Sinh video avatar 2D nhép miệng kèm giọng Việt bằng VietVoice-TTS trên CPU ONNX, tự động trên GitHub Actions. *(Ghi nhận 20/12/2026)*
- [hotamago/islet](https://github.com/hotamago/islet) — Trợ lý giọng nói dạng đảo động cho GNOME Shell: daemon Rust với từ đánh thức, ASR và lệnh tiếng Việt, kèm phiên Claude Code. *(Ghi nhận 20/12/2026)*

- [dex593/manga-skills](https://github.com/dex593/manga-skills) — Hai Agent Skill cho OCR, dịch và kiểm tra manga Nhật–Việt và Anh–Việt, cài bằng npx skills. *(Ghi nhận 21/12/2026)*
- [QuocAnhtapcode/vietsub-local](https://github.com/QuocAnhtapcode/vietsub-local) — Dịch phụ đề phim Nhật và Anh sang tiếng Việt, chạy hoàn toàn trên máy. *(Ghi nhận 21/12/2026)*
- [hieutrangoc-boop/gemma4-viet-tutor](https://github.com/hieutrangoc-boop/gemma4-viet-tutor) — Gia sư tiếng Anh cho người Việt có giọng nói, dùng Ollama, Gemma 4 và TTS nơ-ron song ngữ. *(Ghi nhận 21/12/2026)*

- [DuyAlpha3008/discord-voice-studio](https://github.com/DuyAlpha3008/discord-voice-studio) — Bot giọng nói AI tiếng Việt trên Discord chạy local kèm web studio: faster-whisper, VieNeu-TTS và Ollama/Gemini. *(Ghi nhận 22/12/2026)*
- [ngothientoan3004-star/pdf-for-claude](https://github.com/ngothientoan3004-star/pdf-for-claude) — Bộ công cụ PDF tiếng Việt chạy ngay trong trình duyệt (sửa, ghép, nén, chuyển đổi, xoay, cắt trang và nhận dạng chữ), file không tải lên máy chủ, kèm plugin cho Claude. *(Ghi nhận 22/12/2026)*

- [Hank62-dev/meetly-ai-poc](https://github.com/Hank62-dev/meetly-ai-poc) — Phòng họp AI thử nghiệm: phụ đề trực tiếp, dịch Việt–Anh và tóm tắt cuộc họp, dựng bằng LiveKit, Gemini, React và .NET. *(Ghi nhận 23/12/2026)*
- [apase95/OpenInterview](https://github.com/apase95/OpenInterview) — Phỏng vấn AI tiếng Việt thời gian thực theo chuỗi STT, RAG (truy hồi tài liệu để trả lời) và TTS. *(Ghi nhận 23/12/2026)*

- [shin-valterra-frontend/GlossLens](https://github.com/shin-valterra-frontend/GlossLens) — Phụ đề và giọng đọc tiếng Việt trực tiếp cho mọi nội dung máy tính phát, chạy local không cần tài khoản. *(Ghi nhận 24/12/2026)*
- [phamminhdang429/vox-lens](https://github.com/phamminhdang429/vox-lens) — Biến ảnh tiếng Việt thành giọng nói bằng OCR local (RapidOCR + VietOCR) và TTS nơ-ron VieNeu-TTS. *(Ghi nhận 24/12/2026)*

- [MTun2212/vi-pdf](https://github.com/MTun2212/vi-pdf) — Trình đọc PDF Windows mã nguồn mở (AGPL-3.0), sửa giữ font 4 tầng, OCR tiếng Việt offline trên CPU và trợ lý AI tùy chọn. *(Ghi nhận 25/12/2026)*
- [luongducthangDS/vi-subtitle-studio](https://github.com/luongducthangDS/vi-subtitle-studio) — Phụ đề và bản dịch cho video tiếng Việt: ASR có dấu thời gian, cắt cue theo luật đọc, dịch Việt→Anh. *(Ghi nhận 25/12/2026)*
- [vuminhieu/speech-bee](https://github.com/vuminhieu/speech-bee) — Ứng dụng Windows tiếng Việt chạy ngay trên máy: đọc văn bản thành giọng nói, tạo giọng riêng từ bản ghi, chép lời âm thanh, lồng tiếng và làm phụ đề Việt cho video tiếng Anh. *(Ghi nhận 26/12/2026)*
- [viettranx/emree-app](https://github.com/viettranx/emree-app) — AI chạy ngay trên máy tính cá nhân (chat, dịch, biên bản họp, báo cáo) có OCR, chép lời và đọc thành giọng nói, chủ đề tiếng Việt. *(Ghi nhận 26/12/2026)*
- [dungnvps/douyin-rednote-downloader](https://github.com/dungnvps/douyin-rednote-downloader) — Studio Windows tải video Douyin/Xiaohongshu không watermark, trích phụ đề bằng OCR/Whisper, tách người nói và lồng tiếng Việt bằng VieNeu-TTS. *(Ghi nhận 26/12/2026)*
- [foxmoonmc5-ux/kinh-dich-ai](https://github.com/foxmoonmc5-ux/kinh-dich-ai) — Web quét chữ từ ảnh (OCR) và dịch trực tiếp Trung/Hàn/Nhật sang tiếng Việt và tiếng Anh. *(Ghi nhận 26/12/2026)*
- [phuongnt/ClipVault](https://github.com/phuongnt/ClipVault) — Quản lý clipboard Windows bằng Rust/Slint: tìm kiếm tiếng Việt, đoạn mẫu, OCR, hàng đợi dán và AI local hoặc đám mây tùy chọn. *(Ghi nhận 26/12/2026)*

<a id="benchmark"></a>

## Benchmark, nghiên cứu và tài nguyên hỗ trợ

- [pnnbao97/sea-g2p](https://github.com/pnnbao97/sea-g2p) — Chuyển chữ thành âm vị nhanh cho các ngôn ngữ Đông Nam Á, gồm tiếng Việt; viết bằng Rust. *(Ghi nhận 27/11/2026)*
- [reallyyy/ViRegional-ASR-Bench](https://github.com/reallyyy/ViRegional-ASR-Bench) — Benchmark ASR tiếng Việt theo vùng Bắc/Trung/Nam, đo tỷ lệ từ nhận sai trên bộ dữ liệu ViMD. *(Ghi nhận 02/12/2026)*
- [nhathoang0110/vi-asr-bench](https://github.com/nhathoang0110/vi-asr-bench) — Bộ khung đánh giá tái lập được cho ASR tiếng Việt với 14 bộ kiểm thử và 28 hệ thống được chạy lại. *(Ghi nhận 04/12/2026)*
- [ductruongvu23/ghi-giang-models](https://github.com/ductruongvu23/ghi-giang-models) — Mô hình PhoWhisper của VinAI chuyển sang định dạng ggml q5_1 cho whisper.cpp. *(Ghi nhận 06/12/2026)*
- [PhanAnh1001/vietnamese-asr-noise-bench](https://github.com/PhanAnh1001/vietnamese-asr-noise-bench) — Đo ASR tiếng Việt trong nhiễu: WER của PhoWhisper trên VIVOS, độ chính xác VAD và ý định theo tỷ số tín hiệu trên nhiễu. *(Ghi nhận 11/12/2026)*
- [quangpnhe17/speech-ai-lab-v3](https://github.com/quangpnhe17/speech-ai-lab-v3) — Phòng thí nghiệm nghiên cứu và benchmark chuyển giọng nói tiếng Việt thành chữ. *(Ghi nhận 15/12/2026)*
- [TanKhoiTV/kavi-benchmark](https://github.com/TanKhoiTV/kavi-benchmark) — Bộ khung benchmark và kết quả công bố cho dịch giọng nói Việt–Anh hoàn toàn offline trên thiết bị Snapdragon 8 Gen 2 (VAD → ASR → dịch máy → TTS). *(Ghi nhận 16/12/2026)*
- [BigBearUH/phowhisper-models](https://github.com/BigBearUH/phowhisper-models) — Mô hình PhoWhisper của VinAI chuyển sang định dạng ggml cho whisper.cpp, giấy phép BSD-3-Clause. *(Ghi nhận 17/12/2026)*
- [vectornguyen76/awesome-voice-agents](https://github.com/vectornguyen76/awesome-voice-agents) — Danh sách chọn lọc framework, mô hình và công cụ mã nguồn mở xây dựng trợ lý giọng nói AI (STT, TTS, thoại hai chiều, điện thoại, ESP32, robot), kiểm tra hằng tuần, có mục tiếng Việt. *(Ghi nhận 18/12/2026)*
- [7inh/vietnamese-tts-compare](https://github.com/7inh/vietnamese-tts-compare) — So sánh giọng TTS tiếng Việt F5-TTS, VieNeu, ZeroTTS và Edge TTS trên cùng một đoạn văn, kèm tỷ lệ từ sai khi nghe lại. *(Ghi nhận 19/12/2026)*
- [tuandung222/modern-tts-lectures-winter-2026](https://github.com/tuandung222/modern-tts-lectures-winter-2026) — Khóa học thực hành TTS 20 bài giảng kèm notebook Colab chạy sẵn, từ phổ mel tới mô hình ngôn ngữ codec, nhân bản giọng và phát trực tuyến (Anh + Việt). *(Ghi nhận 19/12/2026)*
- [tuandung222/modern-asr-lectures-winter-2026](https://github.com/tuandung222/modern-asr-lectures-winter-2026) — Khóa học ASR hiện đại từ nguyên lý đầu tiên tới kỹ thuật mới nhất 2026: CTC, transducer, mô hình ngôn ngữ giọng nói, phát trực tuyến và lượng tử hóa (Anh + Việt). *(Ghi nhận 19/12/2026)*
- [tuandung222/awesome-vietnamese-tts](https://github.com/tuandung222/awesome-vietnamese-tts) — Danh sách chọn lọc hướng nghiên cứu về dữ liệu, benchmark, bài báo, mô hình và công cụ TTS tiếng Việt. *(Ghi nhận 20/12/2026)*
- [tuandung222/awesome-vietnamese-asr](https://github.com/tuandung222/awesome-vietnamese-asr) — Danh sách chọn lọc hướng nghiên cứu về dữ liệu, benchmark, bài báo, mô hình và công cụ ASR tiếng Việt. *(Ghi nhận 20/12/2026)*
- [QuocBao2106/ASR-HMM-DNN-vs-Whisper](https://github.com/QuocBao2106/ASR-HMM-DNN-vs-Whisper) — So sánh Vosk (lai HMM/DNN) với Faster-Whisper (ASR đầu-cuối) trên bộ dữ liệu lệnh tiếng Việt nhỏ. *(Ghi nhận 20/12/2026)*
- [tuandung222/speech-data-engineering-foundations-winter-2026](https://github.com/tuandung222/speech-data-engineering-foundations-winter-2026) — Bài giảng tiếng Việt về nền tảng kỹ thuật dữ liệu giọng nói cho ASR và TTS: định dạng âm thanh, DuckDB, VAD (dò đoạn có tiếng nói), kiểm tra chất lượng âm thanh, chuẩn hóa văn bản tiếng Việt và chia tập theo người nói. *(Ghi nhận 21/12/2026)*
- [vuontoithanhcong2020/vietnamese-expressive-speech-benchmark](https://github.com/vuontoithanhcong2020/vietnamese-expressive-speech-benchmark) — Lược đồ đánh giá mở, thang chấm mù 6 trục và bộ công cụ điều khiển ngữ điệu cho tổng hợp giọng nói tiếng Việt biểu cảm. *(Ghi nhận 21/12/2026)*
- [vuontoithanhcong2020/vietnamese-prosody-script-kit](https://github.com/vuontoithanhcong2020/vietnamese-prosody-script-kit) — Bộ công cụ Python và JS không phụ thuộc ngoài cho TTS tiếng Việt: làm sạch Unicode NFC, ước lượng thời gian đọc, gợi ý ngắt hơi, kiểm tra 6 thanh điệu và chia đoạn cho TTS. *(Ghi nhận 22/12/2026)*
- [balx/vi-tts-bench](https://github.com/balx/vi-tts-bench) — Benchmark mở cho TTS tiếng Việt: cùng câu, cùng giọng nhân bản, chấm bằng Whisper large-v3 có xét dấu thanh. *(Ghi nhận 23/12/2026)*
- [tuandung222/asr-training-toolkits-winter-2026](https://github.com/tuandung222/asr-training-toolkits-winter-2026) — Giáo trình tiếng Việt và phòng thực hành CPU về bộ công cụ huấn luyện ASR: icefall/k2/lhotse (Zipformer), NVIDIA NeMo (FastConformer-TDT) và WeNet. *(Ghi nhận 23/12/2026)*
- [tuandung222/asr-benchmarking-and-review-winter-2026](https://github.com/tuandung222/asr-benchmarking-and-review-winter-2026) — Giáo trình tiếng Việt và phòng thực hành CPU về benchmark ASR offline/streaming và rà soát báo cáo: WER/CER, kiểm định thống kê, độ trễ và cổng ký duyệt tự động. *(Ghi nhận 24/12/2026)*
- [giangluu161-cloud/historical-vietnamese-newspaper-ocr](https://github.com/giangluu161-cloud/historical-vietnamese-newspaper-ocr) — Đánh giá OCR báo tiếng Việt lịch sử 1929–1936 bằng Tesseract, PaddleOCR và Qwen-VL, kèm tiền xử lý ảnh, phân tích bố cục và thử nghiệm độ phân giải. *(Ghi nhận 25/12/2026)*
- [hien078/hnhocean-tts-finetune](https://github.com/hien078/hnhocean-tts-finetune) — Pipeline tinh chỉnh LoRA và toàn phần + lượng tử hóa GGUF Q4_K_M chạy CPU cho TTS tiếng Việt (Qwen2-0.5B + NeuCodec, WER 30,10% → 18,37%). *(Ghi nhận 25/12/2026)*
- [luongducthangDS/vi-asr-bench](https://github.com/luongducthangDS/vi-asr-bench) — Benchmark độc lập ASR tiếng Việt mở trên CPU: WER/CER có khoảng tin cậy, độ bền nhiễu/tốc độ/8 kHz, web demo. *(Ghi nhận 25/12/2026)*
