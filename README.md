# Phân tích dữ liệu thương mại điện tử Olist

Hai dự án phân tích trên bộ dữ liệu công khai Brazilian E-Commerce của Olist (99.441 đơn hàng, 2016–2018).

## Dự án 1: Phân tích doanh thu và hành vi khách hàng bằng SQL
Thư mục: [du-an-1-sql/](du-an-1-sql/)

Làm sạch dữ liệu bằng SQL và trả lời 8 câu hỏi kinh doanh: xu hướng doanh thu theo tháng, danh mục bán chạy, tỷ lệ khách quay lại, cơ cấu thanh toán, mức tập trung người bán và hiệu quả theo bang. Phát hiện chính: 97% khách hàng chỉ mua một lần, và tỷ lệ giao trễ tăng lên 12–19% trong các tháng cao điểm.

## Dự án 2: Nguyên nhân khiến khách hàng chấm điểm thấp
Thư mục: [du-an-2-python/](du-an-2-python/)

Dùng pandas, matplotlib và numpy để tìm yếu tố ảnh hưởng nhiều nhất đến điểm đánh giá. Giao trễ làm điểm trung bình giảm từ 4,29 xuống 2,27. Phí vận chuyển gần như không ảnh hưởng. Hồi quy tuyến tính kiểm soát các yếu tố khác cho thấy giao trễ làm giảm khoảng 2 điểm.

## Báo cáo
[report/BaoCao_2_Du_An_Olist.pdf](report/BaoCao_2_Du_An_Olist.pdf): báo cáo 6 trang gồm biểu đồ, phát hiện và đề xuất cho cả hai dự án.

## Cách chạy lại
1. Tải 8 file CSV từ Kaggle và đặt vào thư mục data/ (xem [data/README.md](data/README.md)).
2. Chạy theo thứ tự, mỗi lệnh trong đúng thư mục:

```bash
cd du-an-1-sql
python3 load_raw.py ../data
python3 run_queries.py
python3 make_charts.py

cd ../du-an-2-python
python3 analysis.py ../du-an-1-sql/olist.db
```

Yêu cầu: Python 3 với pandas, matplotlib, numpy và Pillow.

## Giấy phép
Dữ liệu thuộc Olist, phát hành theo CC BY-NC-SA 4.0. Mã nguồn trong repository này dùng cho mục đích học tập và trình bày portfolio.
