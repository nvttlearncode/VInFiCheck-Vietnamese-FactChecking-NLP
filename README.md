# VInFiCheck — Vietnamese Fact-Checking & Financial Verification (NLP)

Đồ án học phần Xử lý Ngôn ngữ Tự nhiên (NLP): xây dựng pipeline chuẩn bị dữ liệu, sinh tóm tắt/tham chiếu, fine-tune mô hình kiểm chứng thông tin tiếng Việt (**VInFiCheck**) và giao diện demo **Gradio**.

## Nội dung chính

- prepare_dataset_pipeline.ipynb — Pipeline tiền xử lý và chuẩn hóa dữ liệu
- structured_dataset_gen(c).ipynb — Sinh tập dữ liệu có cấu trúc
- summary_gen(c).ipynb — Sinh tóm tắt phục vụ kiểm chứng
- eval_and_reference_gen.ipynb — Đánh giá và sinh câu tham chiếu
- inficheck_finetune_result.ipynb — Fine-tune mô hình và tổng hợp kết quả *(HF tokens đã được ẩn — vui lòng nạp qua biến môi trường HF_TOKEN)*
- VInFiCheck_Gradio_v2.ipynb — Giao diện demo tương tác bằng Gradio
- TH_NLP_Thuat_Tri_Toan_CK.docx — Báo cáo cuối kỳ

## Bảo mật

Tất cả Hugging Face token đã được loại bỏ khỏi notebook. Hãy cấu hình qua Colab/Kaggle Secrets hoặc biến môi trường trước khi chạy.
