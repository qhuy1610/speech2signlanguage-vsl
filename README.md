# Hệ thống chuyển giọng nói tiếng Việt sang Ngôn ngữ Ký hiệu (Avatar 3D)

Nhận giọng nói tiếng Việt, chuyển thành chuỗi biểu diễn bằng avatar 3D, hỗ trợ người học ngôn ngữ ký hiệu.

<img width="1920" height="1080" alt="Nội dung đoạn văn bản của bạn (1)" src="https://github.com/user-attachments/assets/7f3958c4-b30c-4d67-9e55-4e2ad28e32bd" />


## Quy trình

1. **Speech to text**: thu giọng nói qua WO Mic, chuyển thành văn bản
2. **Chuẩn hóa**: chữ thường, khoảng trắng, dấu câu
3. **Text → Gloss**: mô hình (ViT5 fine-tune) chuyển câu thành chuỗi gloss
4. **Ánh xạ Gloss → NPZ**: mỗi gloss tương ứng một nhãn của 1 video biểu diễn từ đó
5. **Đọc tọa độ**: pose, tay trái, tay phải
6. **Ghép chuyển động**: xử lý và nối các ký hiệu, hiển thị bằng avatar 3D Xbot

**Ví dụ:** "Hôm nay tôi đi đến bệnh viện" → `hôm_nay tôi đi bệnh_viện` → chuỗi chuyển động trên avatar 3D

## Dữ liệu

- **Text → Gloss:** ~15.000 cặp câu - gloss gán nhãn thủ công, 3.175 ký hiệu
- **Chuyển động:** ~4.000 video ( có 1 số từ có phân biệt Bắc - Trung - Nam)


## Demo
<img width="917" height="403" alt="Screenshot 2026-12-19 002943" src="https://github.com/user-attachments/assets/ceee645e-b3ec-43a5-bb69-449e4b160aff" />

## Video 

[Video demo sản phẩm](https://youtu.be/pf5nkIXftvY?si=jFd4JJ1Wl71PgdSb)
