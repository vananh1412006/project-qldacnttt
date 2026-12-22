# 02. MẠNG CÔNG VIỆC PDM VÀ TÍNH TOÁN ĐƯỜNG GĂNG (CPM & PERT-CPM)


- **Nhóm thực hiện:** `nhom03-66httt2` (Nhóm 03 — Lớp `66HTTT2`)
- **Đề tài:** Phân loại cảm xúc qua giọng nói bằng mô hình học sâu (*Speech Emotion Recognition — SER*)
- **Người phụ trách tài liệu (Task 04):** Nguyễn Cao Phước (`phuoc15` — Dev)

---

## 1. Quy ước tính toán CPM (Đơn vị: Ngày lịch, `ES_bắt đầu = 0`)

- **Duyệt xuôi (Forward Pass):**
  - Với `FS + Lag`: $ES_j = \max(EF_i + \text{Lag}_{ij})$
  - Với `SS + Lag`: $ES_j = \max(ES_i + \text{Lag}_{ij})$
  - Với `FF + Lag`: $ES_j = \max(EF_i + \text{Lag}_{ij} - D_j)$
  - $EF_i = ES_i + D_i$, và tổng thời lượng dự án $T_{\text{dự án}} = \max(EF_i)$.
- **Duyệt ngược (Backward Pass):**
  - Với `FS + Lag`: $LF_i = \min(LS_j - \text{Lag}_{ij})$
  - Với `SS + Lag`: $LF_i = \min(LS_j - \text{Lag}_{ij} + D_i)$
  - Với `FF + Lag`: $LF_i = \min(LF_j - \text{Lag}_{ij})$
  - $LS_i = LF_i - D_i$.
- **Dự trữ thời gian:**
  - $\text{Total Float (TF)}_i = LS_i - ES_i = LF_i - EF_i$.
  - $\text{Free Float (FF)}_i = \min_{j \in \text{Succ}(i)} \text{Khoảng đệm tới } j$ (luôn thỏa mãn $0 \le FF_i \le TF_i$).
  - **Đường găng (Critical Path):** Tập các công việc có $TF_i = 0$ nối liên tục từ nút bắt đầu (`1.1.1`) tới nút kết thúc (`5.1.2`).

---

## 2. Bảng tính CPM đầy đủ (100% WBS Cấp 3 — 21 gói `#22`–`#42`)

| Mã WBS | Issue | Duration `D` (ngày) | $\sigma_D$ (ngày) | Predecessors (`PDM`) | `ES` | `EF` | `LS` | `LF` | `TF` | `FF` | Đường găng (`TF = 0`)? |
| :--- | :---: | ---: | ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `1.1.1` | `#22` | 5 | 0.70 | — | 0 | 5 | 0 | 5 | 0 | 0 | **Có** |
| `1.1.2` | `#23` | 5 | 0.64 | `1.1.1 (SS+2)` | 2 | 7 | 2 | 7 | 0 | 0 | **Có** |
| `1.1.3` | `#24` | 6 | 0.70 | `1.1.1 (SS+2)` | 2 | 8 | 21 | 27 | 19 | 16 | Không |
| `1.2.1` | `#25` | 6 | 0.90 | `1.1.2 (FS-1)` | 6 | 12 | 6 | 12 | 0 | 0 | **Có** |
| `1.2.2` | `#26` | 5 | 0.70 | `1.2.1 (SS+2)` | 8 | 13 | 9 | 14 | 1 | 1 | Không |
| `2.1.1` | `#27` | 5 | 0.72 | `1.2.1 (SS+3)`, `1.2.2 (FF+0)` | 9 | 14 | 9 | 14 | 0 | 0 | **Có** |
| `2.2.1` | `#28` | 8 | 1.26 | `2.1.1 (FS-2)` | 12 | 20 | 12 | 20 | 0 | 0 | **Có** |
| `2.2.2` | `#29` | 6 | 0.85 | `2.2.1 (SS+3)` | 15 | 21 | 16 | 22 | 1 | 0 | Không |
| `2.2.3` | `#30` | 9 | 1.44 | `2.1.1 (FS+0)`, `2.2.1 (SS+4)` | 16 | 25 | 16 | 25 | 0 | 0 | **Có** |
| `2.2.4` | `#31` | 7 | 0.88 | `2.2.2 (FS+0)`, `2.2.3 (FS-2)` | 23 | 30 | 26 | 33 | 3 | 3 | Không |
| `3.1.1` | `#32` | 7 | 0.88 | `2.2.2 (FS+0)`, `2.2.3 (FS-3)` | 22 | 29 | 22 | 29 | 0 | 0 | **Có** |
| `3.1.2` | `#33` | 6 | 0.95 | `1.1.3 (FS+0)`, `3.1.1 (SS+2)` | 24 | 30 | 27 | 33 | 3 | 3 | Không |
| `3.1.3` | `#34` | 7 | 0.88 | `3.1.1 (SS+2)` | 24 | 31 | 24 | 31 | 0 | 0 | **Có** |
| `3.1.4` | `#35` | 8 | 1.17 | `3.1.1 (SS+2)`, `4.1.1 (SS+3)` | 24 | 32 | 25 | 33 | 1 | 1 | Không |
| `4.1.1` | `#36` | 6 | 0.90 | `2.2.2 (SS+3)` | 18 | 24 | 19 | 25 | 1 | 0 | Không |
| `4.2.1` | `#37` | 7 | 0.93 | `4.1.1 (SS+1)` | 19 | 26 | 20 | 27 | 1 | 0 | Không |
| `4.2.2` | `#38` | 7 | 0.95 | `4.2.1 (SS+1)` | 20 | 27 | 21 | 28 | 1 | 0 | Không |
| `4.2.3` | `#39` | 8 | 0.95 | `4.2.1 (FS-2)` | 24 | 32 | 25 | 33 | 1 | 1 | Không |
| `4.2.4` | `#40` | 6 | 0.70 | `4.2.2 (FS-1)` | 26 | 32 | 27 | 33 | 1 | 1 | Không |
| `5.1.1` | `#41` | 6 | 0.70 | `2.2.4 (FF+1)`, `3.1.3 (FS-3)`, `3.1.4 (FF+1)`, `4.2.3 (FF+1)`, `4.2.4 (FF+1)` | 28 | 34 | 28 | 34 | 0 | 0 | **Có** |
| `5.1.2` | `#42` | 13 | 1.63 | `3.1.1 (SS+0)`, `3.1.2 (FF+2)`, `5.1.1 (FF+1)` | 22 | 35 | 22 | 35 | 0 | 0 | **Có** |

- **Tổng thời lượng dự án ($T_{\text{dự án}}$):** **`35 ngày lịch`** (`2026-12-07` đến hết `2027-01-10`).
- **Chuỗi Đường găng (`TF = 0`, 10 gói):** `1.1.1 (#22)` $\rightarrow$ `1.1.2 (#23)` $\rightarrow$ `1.2.1 (#25)` $\rightarrow$ `2.1.1 (#27)` $\rightarrow$ `2.2.1 (#28)` $\rightarrow$ `2.2.3 (#30)` $\rightarrow$ `3.1.1 (#32)` $\rightarrow$ `3.1.3 (#34)` $\rightarrow$ `5.1.1 (#41)` $\rightarrow$ `5.1.2 (#42)`.
- **Kiểm tra điều kiện biên Float:** Toàn bộ 21 gói đều thỏa mãn $0 \le FF_i \le TF_i$.

---

## 3. Sơ đồ mạng công việc PDM (Mermaid Flowchart LR)

> Các nút **viền đỏ đậm nền hồng nhạt** và các mũi tên **nét liền đỏ (`==>`)** biểu diễn chuỗi **Đường găng (`Critical Path`, `TF = 0`)**; các nút màu xanh là gói không găng (`TF > 0`).

```mermaid
flowchart LR
    classDef crit fill:#FCE8E6,stroke:#B60205,stroke-width:2.5px,color:#7A0B0B,font-weight:bold;
    classDef norm fill:#EBF0FA,stroke:#3E5CA8,stroke-width:1.5px,color:#1E2433;

    N111["1.1.1 (#22) | D=5d<br/>ES:0 EF:5 | TF:0"]:::crit
    N112["1.1.2 (#23) | D=5d<br/>ES:2 EF:7 | TF:0"]:::crit
    N113["1.1.3 (#24) | D=6d<br/>ES:2 EF:8 | TF:19"]:::norm
    N121["1.2.1 (#25) | D=6d<br/>ES:6 EF:12 | TF:0"]:::crit
    N122["1.2.2 (#26) | D=5d<br/>ES:8 EF:13 | TF:1"]:::norm

    N211["2.1.1 (#27) | D=5d<br/>ES:9 EF:14 | TF:0"]:::crit
    N221["2.2.1 (#28) | D=8d<br/>ES:12 EF:20 | TF:0"]:::crit
    N222["2.2.2 (#29) | D=6d<br/>ES:15 EF:21 | TF:1"]:::norm
    N223["2.2.3 (#30) | D=9d<br/>ES:16 EF:25 | TF:0"]:::crit
    N224["2.2.4 (#31) | D=7d<br/>ES:23 EF:30 | TF:3"]:::norm

    N311["3.1.1 (#32) | D=7d<br/>ES:22 EF:29 | TF:0"]:::crit
    N312["3.1.2 (#33) | D=6d<br/>ES:24 EF:30 | TF:3"]:::norm
    N313["3.1.3 (#34) | D=7d<br/>ES:24 EF:31 | TF:0"]:::crit
    N314["3.1.4 (#35) | D=8d<br/>ES:24 EF:32 | TF:1"]:::norm

    N411["4.1.1 (#36) | D=6d<br/>ES:18 EF:24 | TF:1"]:::norm
    N421["4.2.1 (#37) | D=7d<br/>ES:19 EF:26 | TF:1"]:::norm
    N422["4.2.2 (#38) | D=7d<br/>ES:20 EF:27 | TF:1"]:::norm
    N423["4.2.3 (#39) | D=8d<br/>ES:24 EF:32 | TF:1"]:::norm
    N424["4.2.4 (#40) | D=6d<br/>ES:26 EF:32 | TF:1"]:::norm

    N511["5.1.1 (#41) | D=6d<br/>ES:28 EF:34 | TF:0"]:::crit
    N512["5.1.2 (#42) | D=13d<br/>ES:22 EF:35 | TF:0"]:::crit

    N111 == "SS+2" ==> N112
    N111 -- "SS+2" --> N113
    N112 == "FS-1" ==> N121
    N121 -- "SS+2" --> N122
    N121 == "SS+3" ==> N211
    N122 -- "FF+0" --> N211

    N211 == "FS-2" ==> N221
    N211 -- "FS+0" --> N223
    N221 -- "SS+3" --> N222
    N221 == "SS+4" ==> N223
    N222 -- "FS+0" --> N224
    N223 -- "FS-2" --> N224

    N222 -- "FS+0" --> N311
    N223 == "FS-3" ==> N311
    N113 -- "FS+0" --> N312
    N311 -- "SS+2" --> N312
    N311 == "SS+2" ==> N313
    N311 -- "SS+2" --> N314

    N222 -- "SS+3" --> N411
    N411 -- "SS+3" --> N314
    N411 -- "SS+1" --> N421
    N421 -- "SS+1" --> N422
    N421 -- "FS-2" --> N423
    N422 -- "FS-1" --> N424

    N224 -- "FF+1" --> N511
    N313 == "FS-3" ==> N511
    N314 -- "FF+1" --> N511
    N423 -- "FF+1" --> N511
    N424 -- "FF+1" --> N511

    N311 -- "SS+0" --> N512
    N312 -- "FF+2" --> N512
    N511 == "FF+1" ==> N512

    linkStyle 0,2,4,6,9,13,16,25,31 stroke:#B60205,stroke-width:2.5px;
```

---

## 4. Tính xác suất hoàn thành đúng hạn trên Đường găng (PERT + CPM `Z-score`)

Chỉ tính tổng phương sai thời lượng của **10 gói thuộc Đường găng (`CP`)**:
- **Chuỗi Đường găng:** `1.1.1 -> 1.1.2 -> 1.2.1 -> 2.1.1 -> 2.2.1 -> 2.2.3 -> 3.1.1 -> 3.1.3 -> 5.1.1 -> 5.1.2`
- **Tổng thời lượng kỳ vọng Đường găng ($D_{CP}$):** **`35 ngày lịch`** (khớp $T_{\text{dự án}} = EF_{\max} = 35$).
- **Tổng phương sai thời lượng Đường găng ($\sum_{i \in CP} \sigma_{D,i}^2$):**

| Gói trên Đường găng | Issue | `D` (ngày) | $\sigma_D$ (ngày) | $\sigma_D^2$ ($\text{ngày}^2$) |
| :--- | :---: | ---: | ---: | ---: |
| `1.1.1` Chọn dataset & nhãn chuẩn | `#22` | 5 | 0.70 | 0.4900 |
| `1.1.2` Chia tập Train/Val/Test | `#23` | 5 | 0.64 | 0.4096 |
| `1.2.1` Pipeline tiền xử lý audio | `#25` | 6 | 0.90 | 0.8100 |
| `2.1.1` Trích xuất đặc trưng âm học | `#27` | 5 | 0.72 | 0.5184 |
| `2.2.1` Huấn luyện CNN baseline | `#28` | 8 | 1.26 | 1.5876 |
| `2.2.3` Huấn luyện CNN-BiLSTM / Wav2Vec2 | `#30` | 9 | 1.44 | 2.0736 |
| `3.1.1` Đánh giá định lượng Test | `#32` | 7 | 0.88 | 0.7744 |
| `3.1.3` Phân tích lỗi (Error Analysis) | `#34` | 7 | 0.88 | 0.7744 |
| `5.1.1` Đóng gói mã nguồn & README | `#41` | 6 | 0.70 | 0.4900 |
| `5.1.2` Báo cáo tổng kết & Slide bảo vệ | `#42` | 13 | 1.63 | 2.6569 |
| **Tổng hợp Đường găng (`CP`)** | **10 gói** | **$D_{CP} = 35$** | — | **$\sum \sigma_{D,i}^2 = 10.5849$** |

- **Độ lệch chuẩn Đường găng:**
  $$\sigma_{CP} = \sqrt{10.5849} = \mathbf{3.25\text{ ngày}}$$
- **Chỉ số $Z$-score ứng với hạn chót mục tiêu $T_{\text{mục tiêu}} = 35\text{ ngày}$ (`2027-01-10`):**
  $$Z = \frac{T_{\text{mục tiêu}} - D_{CP}}{\sigma_{CP}} = \frac{35 - 35}{3.25} = \mathbf{0.00} \implies P(X \le 35) = \mathbf{50.00\%}$$
- **Nhận xét quản trị rủi ro (điều kiện `P < 85%`):**
  - Với $P(X \le 35) = 50.00\% < 85\%$, kế hoạch cơ sở `35 ngày` **chưa có đệm an toàn trên đường găng** (nếu muốn đạt mức tin cậy `95%` ứng với $Z = +1.645$ mà không nén tiến độ thì cần $35 + 1.645 \times 3.25 \approx 40.35$ ngày, tức trễ tới `2027-01-16`).
  - Do đó, ở tệp `03_bieu_do_gantt_va_toi_uu_tien_do.md`, nhóm bắt buộc phải thiết kế phương án nén tiến độ tập trung vào các nút găng có $\sigma_D$ lớn nhất là **`2.2.3` (`#30`, $\sigma_D = 1.44\text{ ngày}$)**, **`5.1.2` (`#42`, $\sigma_D = 1.63\text{ ngày}$)** và **`2.2.1` (`#28`, $\sigma_D = 1.26\text{ ngày}$)** — đồng thời mô phỏng kịch bản xử lý khi **`2.2.3 (#30)` bị trễ +7 ngày**.
