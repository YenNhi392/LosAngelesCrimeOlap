# Los Angeles Crime – Kho dữ liệu, OLAP và Khai thác dữ liệu

Đồ án môn **Kho dữ liệu và OLAP**: xây dựng kho dữ liệu tội phạm thành phố Los Angeles trên SQL Server, nạp dữ liệu bằng SSIS, dựng khối OLAP bằng SSAS, truy vấn bằng MDX / Cube Browser / Excel Pivot, trực quan hóa bằng Power BI và mở rộng thêm phần khai thác dữ liệu bằng Python.

## Mục lục

- [Dữ liệu nguồn](#dữ-liệu-nguồn)
- [Kiến trúc](#kiến-trúc)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Mô hình kho dữ liệu](#mô-hình-kho-dữ-liệu)
- [Khối OLAP (SSAS)](#khối-olap-ssas)
- [Khai thác dữ liệu](#khai-thác-dữ-liệu)
- [Hướng dẫn chạy lại](#hướng-dẫn-chạy-lại)
- [Công nghệ sử dụng](#công-nghệ-sử-dụng)

## Dữ liệu nguồn

Bộ dữ liệu **Crime Data from 2020 to Present** do Sở Cảnh sát Los Angeles (LAPD) công bố trên cổng dữ liệu mở của thành phố:
<https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-Present/2nf4-7z5p>

Đồ án dùng file `LosAngelesCrimeRaw.csv` (khoảng 944 nghìn dòng, giai đoạn 2020–2024). File gốc quá lớn nên **không được đưa lên repo**, cần tải về trước khi chạy.

Mỗi dòng là một hồ sơ vụ việc (`DR_NO`) với các thông tin: ngày xảy ra / ngày báo cáo, giờ xảy ra, khu vực (Area) và phân khu (District), mã tội phạm chính và tối đa 3 mã phụ, phân loại Part 1 / Part 2, nạn nhân (tuổi, giới tính, nguồn gốc), loại địa điểm, vũ khí, trạng thái hồ sơ, mã phương thức thủ đoạn (MO Code), địa chỉ và tọa độ.

## Kiến trúc

```mermaid
flowchart LR
    A[LosAngelesCrimeRaw.csv] -->|SSIS: làm sạch, chuyển đổi, Lookup| B[(SQL Server<br/>LosAngelesCrime_DataWarehouse)]
    B --> C[SSAS Multidimensional<br/>LosAngelesCrimeCube]
    C --> D[MDX / Cube Browser / Excel Pivot]
    C --> E[Power BI]
    A --> F[Python Notebook<br/>Khai thác dữ liệu]
    F -->|CSV kết quả| B
```

## Cấu trúc thư mục

```text
LosAngelesCrimeOlap/
├── LALCrime_DW.sql              # Script tạo các bảng Dim / Fact / Bridge
├── SSIS/
│   ├── LosAngelesCrimeCheck/    # Project ETL chính (package 1.dtsx: 15 data flow nạp Dim → Fact → Bridge)
│   ├── LOSANGLESCRIME/          # Project SSIS thử nghiệm nạp DIM_DATE
│   └── LosAngelesCrimeCheck.zip # Bản nén của project ETL
├── SSAS/SSAS/                   # Project SSAS: Data Source, DSV, 12 dimension, cube LosAngelesCrimeCube
├── Report Power BI.pbix         # Báo cáo Power BI kết nối tới cube
└── DataMining/
    ├── Data_Mining_LA_Crime.ipynb   # Notebook khai thác dữ liệu
    └── ket_qua/                     # Kết quả xuất ra
        ├── uu_tien_tuan_tra.csv     # Top ô (phân khu × khung giờ) ưu tiên tuần tra tuần kế tiếp
        ├── ty_le_bao_phu.csv        # Tỷ lệ bao phủ số vụ theo mức lực lượng tuần tra
        └── cum_diem_nong.csv        # Hồ sơ các cụm điểm nóng (DBSCAN + K-Means)
```

## Mô hình kho dữ liệu

Thiết kế dạng **bông tuyết (snowflake)** có thêm bảng cầu nối (bridge). Hạt dữ liệu của bảng fact: **một dòng = một hồ sơ vụ việc (`DR_NO`)**.

| Bảng | Nội dung |
|---|---|
| `FACTCRIME` | Khóa các chiều, `DR_NO`, `REPORTDELAYDAYS` (số ngày chậm báo cáo), `CRIMECOUNT` |
| `DIMDATE` | Ngày, tháng, quý, năm, thứ, cuối tuần. Dùng 2 vai trò: ngày xảy ra (`OCCDATEKEY`) và ngày báo cáo (`RPTDDATEKEY`) |
| `DIMTIME` | Giờ, phút, khung giờ trong ngày |
| `DIMAREA` → `DIMDISTRICT` → `DIMLOCATION` | Khu vực → phân khu → địa chỉ và tọa độ |
| `DIMCRIMECATEGORY` → `DIMCRIME` | Nhóm Part 1 / Part 2 → mã và mô tả tội phạm |
| `DIMVICTIM` | Nhóm tuổi, giới tính, nguồn gốc nạn nhân |
| `DIMWEAPON`, `DIMSTATUS`, `DIMPREMISE` | Vũ khí, trạng thái hồ sơ, loại địa điểm |
| `DIMMOCODE` | Mã phương thức, thủ đoạn phạm tội |
| `BRIDGEFACTCRIME` | Một vụ ↔ nhiều mã tội phạm (`CRIMEORDER` 1–4) |
| `BRIDGECRIMEMOCODE` | Một vụ ↔ nhiều MO Code |

## Khối OLAP (SSAS)

Cube `LosAngelesCrimeCube` gồm 3 measure group: `FACTCRIME`, `BRIDGEFACTCRIME`, `BRIDGECRIMEMOCODE`.

| Measure | Ý nghĩa |
|---|---|
| `Crime Count` | Số hồ sơ vụ việc |
| `Total Report Delay Days` | Tổng số ngày chậm báo cáo |
| `Average Report Delay Days` | Số ngày chậm báo cáo trung bình (calculated measure) |
| `BRIDGEFACTCRIME Count` | Số lượt mã tội phạm (một vụ có thể có nhiều mã) |
| `BRIDGECRIMEMOCODE Count` | Số lượt ghi nhận MO Code |

> Lưu ý: các measure đếm qua bảng bridge là **số lượt**, không phải số vụ duy nhất – cộng theo nhiều mã có thể đếm trùng một vụ.

Bộ câu truy vấn phân tích theo thời gian, địa bàn (Area → District), nhóm tội phạm, trạng thái xử lý, nạn nhân, vũ khí, loại địa điểm, khung giờ, độ trễ báo cáo, MO Code, Top N theo nhóm, tỷ trọng và tăng trưởng giữa các năm. Mỗi câu được thực hiện và đối chiếu bằng MDX, Cube Browser và Excel Pivot.

## Khai thác dữ liệu

Notebook `DataMining/Data_Mining_LA_Crime.ipynb` giải quyết bài toán **hỗ trợ phân bổ lực lượng tuần tra**:

**Phần A – Phân lớp: dự báo điểm nóng tuần tới**
- Gom dữ liệu thành các ô *phân khu × khung giờ × tuần*, tạo đặc trưng chỉ từ các tuần trước (tránh rò rỉ dữ liệu), gán nhãn điểm nóng.
- Chia train/test theo thời gian; so sánh Baseline (trung bình 12 tuần), Decision Tree và Random Forest bằng ROC, ma trận nhầm lẫn và tỷ lệ bao phủ.
- Xuất danh sách ô ưu tiên tuần tra cho tuần kế tiếp và kiểm chứng với dữ liệu thật tuần đầu năm 2024.

Tỷ lệ số vụ (%) nằm trong các ô được cảnh báo, theo phần trăm số ô được tuần tra (`ket_qua/ty_le_bao_phu.csv`):

| Phương pháp | 1% | 2% | 5% | 10% | 20% |
|---|---|---|---|---|---|
| Tuần trước | 5.10 | 8.43 | 15.88 | 25.35 | 40.08 |
| Baseline TB 12 tuần | 6.40 | 10.43 | 19.85 | 31.33 | 48.00 |
| Decision Tree | 6.10 | 10.23 | 19.85 | 31.89 | 48.93 |
| Random Forest | 6.38 | 10.51 | 20.09 | 31.92 | 49.15 |

**Phần B – Gom cụm**
- **DBSCAN** tìm các cụm điểm nóng theo tọa độ trong năm 2023.
- **K-Means** phân loại các cụm theo đặc điểm (tỷ lệ Part 1, ban đêm, cuối tuần, có vũ khí, liên quan xe, trộm cắp, hành hung, loại địa điểm…).

Kết quả được xuất ra CSV để nạp lại vào SQL Server / Power BI.

## Hướng dẫn chạy lại

**Yêu cầu:** Windows, SQL Server, SQL Server Analysis Services (chế độ Multidimensional), Visual Studio có extension *SQL Server Integration Services Projects* và *Analysis Services Projects*, Power BI Desktop, Python 3 + Jupyter.

1. **Tạo database**
   ```sql
   CREATE DATABASE LosAngelesCrime_DataWarehouse;
   ```
   Sau đó chạy `LALCrime_DW.sql` trên database này.
   > ⚠️ Script bắt đầu bằng `DROP TABLE IF EXISTS` cho toàn bộ bảng – sẽ xóa dữ liệu cũ nếu chạy lại trên database đã có dữ liệu.

2. **Nạp dữ liệu (SSIS)**
   - Mở `SSIS/LosAngelesCrimeCheck/LosAngelesCrimeCheck.slnx`.
   - Sửa Connection Manager trỏ tới file nguồn trên máy và SQL Server của bạn.
   - Chạy `package 1.dtsx` (thứ tự nạp: Dimension → `FACTCRIME` → Bridge).

3. **Dựng cube (SSAS)**
   - Mở `SSAS/SSAS/SSAS.slnx`.
   - Sửa Data Source `LOSANGELESCRIME DATAWAREHOUSE` và Deployment Target theo server của bạn.
   - **Build → Deploy → Process Full**.

4. **Power BI**: mở `Report Power BI.pbix`, đổi nguồn dữ liệu sang server SSAS của bạn rồi **Refresh**.

5. **Khai thác dữ liệu**
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   ```
   Đặt `LosAngelesCrimeRaw.csv` cạnh notebook (hoặc sửa đường dẫn trong ô đọc dữ liệu), rồi chạy lần lượt các ô trong `Data_Mining_LA_Crime.ipynb`.

## Công nghệ sử dụng

SQL Server · SSIS · SSAS Multidimensional · MDX · Excel Pivot · Power BI · Python (pandas, scikit-learn, matplotlib, seaborn)
