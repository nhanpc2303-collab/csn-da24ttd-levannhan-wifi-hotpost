# Đánh giá và so sánh hiệu suất truyền tải dữ liệu của Wi-Fi Hotspot trên hai hệ điều hành iOS và Android

## 1. Thông tin chung
- **Loại đồ án:** Báo cáo thực tập đồ án cơ sở ngành
- **Đơn vị:** Khoa Công nghệ Thông tin — Trường Kỹ thuật và Công nghệ (Đại học Trà Vinh)
- **Sinh viên thực hiện:** Lê Văn Nhân
- **Lớp:** DA24TTD
- **MSSV:** 110124136
- **Giảng viên hướng dẫn:** ThS. Khấu Văn Nhựt
- **Năm thực hiện:** 2026

---

## 2. Giới thiệu đề tài
Đề tài thực hiện nghiên cứu cơ sở lý thuyết, xây dựng mô hình thực nghiệm kiểm soát (Testbed) và so sánh định lượng hiệu suất truyền tải dữ liệu của tính năng **Wi-Fi Hotspot (Personal Hotspot / Tethering)** giữa hai hệ điều hành **iOS** và **Android**.

Các công cụ đo kiểm được sử dụng gồm: **iPerf3**, **ICMP Ping**, **Wireshark** và các công cụ ghi nhận pin/nhiệt độ hệ thống.

---

## 3. Tóm tắt kết quả nổi bật

| Tiêu chí | iOS Hotspot | Android Hotspot | Nền tảng ưu thế |
| :--- | :---: | :---: | :--- |
| **Local WLAN 5 GHz (1 Client)** | 645.2 Mbps | 712.8 Mbps | Android (+10.48%) |
| **Internet 5G Download (1 Client)** | 285.4 Mbps | 291.0 Mbps | Tương đương (+1.96%) |
| **Local WLAN 5 GHz (4 Clients, tổng)** | 510.0 Mbps | 620.5 Mbps | Android (+21.67%) |
| **Độ trễ RTT (1000 gói ICMP)** | 14.2 ms | 12.8 ms | Android |
| **Độ biến động độ trễ (Jitter)** | 1.8 ms | 3.4 ms | iOS |
| **Tỷ lệ mất gói (UDP 200 Mbps)** | 0.12% | 0.45% | iOS |
| **Hao pin sau 60 phút phát 5G** | 16% | 19% | iOS (-3.0%) |
| **Nhiệt độ bề mặt tối đa** | 41.5°C | 43.8°C | iOS (-2.3°C) |

- **Android** vượt trội về băng thông nội bộ, đa kết nối và khả năng tùy biến/quản trị Soft AP (IP/MAC, giới hạn dung lượng, băng tần).
- **iOS** nổi trội về độ ổn định luồng dữ liệu (Jitter và mất gói thấp), kiểm soát nhiệt và tối ưu pin tốt hơn khi phát liên tục.

---

## 4. Cấu trúc thư mục repository

```text
csn-da24ttd-levannhan-wifi-hotspot/
├── README.md                  # Tài liệu giới thiệu & danh mục hồ sơ nộp
├── bao_cao/
│   ├── Đánh giá và so sánh hiệu suất truyền tải dữ liệu của Wi-Fi Hotspot trên hai hệ điều hành iOS và Android.docx
│   └── ...                    # Bản PDF (nếu có)
├── slide/
│   └── ...                    # File slide thuyết trình (.html / .pptx / .pdf)
├── poster/                    # Poster báo cáo (nếu có)
└── tai_lieu_lien_quan/        # Log đo kiểm, biểu đồ, script (nếu có)
```

---

## 5. Tài liệu tham khảo chính
1. **Apple Inc.** (2024). *Share your Internet connection from iPhone (Personal Hotspot)*. Apple Support Documentation.
2. **Google LLC.** (2024). *Android Open Source Project (AOSP): Wi-Fi Tethering & Soft AP Architecture*. AOSP Documentation.
3. **IEEE Standards Association.** (2021). *IEEE Std 802.11ax-2021*. IEEE.
4. **iPerf Development Team.** (2024). *iPerf3: A TCP, UDP, and SCTP network bandwidth measurement tool*. GitHub Repository.
5. **Wireshark Foundation.** (2024). *Wireshark User's Guide: Network Protocol Analyzer*. Wireshark Documentation.