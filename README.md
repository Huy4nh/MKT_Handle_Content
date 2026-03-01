# MKT_Handle_Content (n8n)

Pipeline thu thập – chuẩn hoá – tổng hợp nội dung Marketing từ nhiều nguồn (X/Twitter + Extension/Webhook + Custom Data) và lưu vào Google Sheets để review, sau đó tạo “Synthetic Content” phục vụ viết bài / chiến lược / training.

---

## 1) Tổng quan

**Mục tiêu**
- Tự động thu thập nội dung từ các profile X (Twitter).
- Nhận nội dung nhập tay qua Extension/Webhook.
- Dịch sang tiếng Việt + gán Topic (AI).
- Review thủ công bằng Google Sheets (Status).
- Khi đủ dữ liệu đã duyệt (`Accept`), workflow “Synthetic” tự tổng hợp và ghi ra “Synthetic Data”.

**3 workflow n8n**
1. `X_MKT_Data.json` – Crawler X → ghi vào sheet `X Content`
2. `Extention_MKT_Data.json` – Webhook ingest → ghi vào sheet `Extension Data`
3. `Synthetic_MKT_Data.json` – Tổng hợp khi đủ `Accept` → ghi vào sheet `Synthetic Data`

---

## 2) Kiến trúc dữ liệu (Google Sheets)

Spreadsheet: `MKT_Data` (đặt tên tuỳ bạn, nhưng cần đúng cấu hình trong workflow)

### 2.1. Sheet: `X Profile Link`
Dùng làm danh sách nguồn để crawler chạy.
- `Link Profile`: URL profile X (vd: `https://x.com/<username>`)
- `Name`: username (workflow tự tách)
- `ID`: user id (workflow lấy từ API X)
- `Type`: nhãn phân loại (tuỳ bạn)

### 2.2. Sheet: `X Content`
Nơi lưu tweet đã crawl + dịch.
- `ID` (tweet id)
- `Raw_Content`
- `VN_Content`
- `Likes`, `Retweets`, `Replies`, `Quotes`
- `Author`, `Author ID`
- `Date` (dd/MM/yyyy HH:mm)
- `Status` (`Waiting | Accept | Done`)

### 2.3. Sheet: `Extension Data`
Nơi lưu dữ liệu từ webhook/extension.
- `STT`
- `Raw_Content`
- `VN_Content`
- `Topic`
- `Timestamp`
- `Status` (`Waiting | Accept | Done`)

### 2.4. Sheet: `Custom Data`
Dùng như nguồn nhập tay khác (logic tương tự Extension).
- `STT`
- `Raw_Content`
- `VN_Content`
- `Topic`
- `Timestamp`
- `Status`

### 2.5. Sheet: `Synthetic Data`
Output tổng hợp.
- `Content`
- `Source` (`X | extension | custom`)
- `Date`
- `Status` (thường set `Waiting` để review tiếp)

---

## 3) Quy ước Status

- `Waiting`: dữ liệu mới, chờ review.
- `Accept`: đã duyệt để đem đi tổng hợp.
- `Done`: đã được Synthetic workflow xử lý xong.

> Quy trình chuẩn: `Waiting` → (review) → `Accept` → (Synthetic chạy) → `Done`

---

## 4) Workflow chi tiết

### 4.1. X_MKT_Data (Crawler X)
**Chức năng**
- Đọc `X Profile Link`
- Lấy user id từ username
- Lấy tối đa 5 tweet gần nhất
- Dịch sang tiếng Việt (Gemini)
- Append vào `X Content` (Status=`Waiting`)
- Có `Wait ~45 phút` để hạn chế rate-limit

**Lưu ý quan trọng**
- Bearer Token X API đang đặt trực tiếp trong node HTTP Request → nên chuyển sang Credentials/ENV để an toàn.
- Logic “check trùng” hiện tại cần rà lại (khuyến nghị check trùng theo `X Content.ID` thay vì sheet profile).

---

### 4.2. Extention_MKT_Data (Webhook ingest)
**Chức năng**
- Nhận POST từ webhook (`body.test`)
- Dịch sang tiếng Việt (Gemini)
- Tạo `Topic` ngắn (Gemini)
- Check trùng theo `Raw_Content` trong `Extension Data`
- Append vào `Extension Data` (Status=`Waiting`)

**Test webhook**
> Thay `<your-n8n-domain>` bằng domain n8n của bạn.
```bash
curl -X POST 'https://<your-n8n-domain>/webhook/dea8d22a-1cc9-474f-b4ac-c2bfa1523b56' \
  -H 'Content-Type: application/json' \
  -d '{"test":"Nội dung cần nhập..."}'
