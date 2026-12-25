# Địa cầu dân số (Population globe)

**Trang đang chạy: https://worldpoplive.netlify.app/**

Trang web trực quan hóa dân số thế giới, tỉ lệ sinh và tỉ lệ tử của 229 quốc gia và vùng lãnh thổ trên một quả địa cầu xoay được.

- Bộ đếm dân số thế giới và từng nước chạy từng giây (ngoại suy từ số liệu gốc, không phải số đếm thực).
- Tô màu theo tăng tự nhiên, tỉ lệ sinh hoặc tỉ lệ tử; lọc theo khu vực; tìm kiếm; bảng xếp hạng sắp xếp được.
- Giao diện 11 ngôn ngữ: Tiếng Việt, English, 中文, हिन्दी, Español, Français, العربية, বাংলা, Português, Русский, اردو.

## Tệp

| Tệp | Nội dung |
|---|---|
| `index.html` | Trang, kiểu dáng, mã nguồn và số liệu các nước |
| `i18n.js` | Chuỗi giao diện của từng ngôn ngữ |
| `world.json` | Bản đồ nền (TopoJSON, world-atlas 110m) |

## Chạy trên máy

Trang tải `world.json` bằng `fetch`, nên cần mở qua một máy chủ tĩnh thay vì mở file trực tiếp:

```bash
python3 -m http.server 8000
```

Sau đó mở `http://localhost:8000`.

## Nguồn số liệu

- Dân số, tỉ lệ sinh, tỉ lệ tử, tăng trưởng: CIA World Factbook (ước tính 2024–2025), bản JSON tại [factbook/factbook.json](https://github.com/factbook/factbook.json).
- Bản đồ nền: [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth).
- Thư viện: D3 7.9.0, topojson-client 3.1.0 (tải từ CDN).
