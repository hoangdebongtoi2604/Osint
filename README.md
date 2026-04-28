Lộ trình OSINT này mình tham khảo từ Administration and Security VN
Link nhóm : https://t.me/AdSecVN
# 🥷 Lộ Trình Học OSINT: Từ Người Mới → Chuyên Gia

> OSINT là kỹ năng thu thập, phân tích và tổng hợp thông tin từ các nguồn công khai một cách hợp pháp, có đạo đức và có mục đích rõ ràng.

---

## 📌 Tổng Quan Lộ Trình

Lộ trình này chia thành 5 giai đoạn chính:

1. **Giai đoạn 1:** Nền tảng
2. **Giai đoạn 2:** Kỹ năng cơ bản
3. **Giai đoạn 3:** Trung cấp
4. **Giai đoạn 4:** Nâng cao
5. **Giai đoạn 5:** Chuyên nghiệp & Nghề nghiệp

---

# 🧱 Giai đoạn 1: Nền tảng

**Thời gian:** 1–2 tuần

## 1. Hiểu về OSINT & Pháp lý / Đạo đức

### Nội dung cần học

- OSINT là gì?
- Các nhánh phổ biến trong OSINT:
  - SOCMINT — Social Media Intelligence
  - GEOINT — Geospatial Intelligence
  - IMINT — Image Intelligence
  - TECHINT — Technical Intelligence
- Quyền riêng tư và giới hạn pháp lý
- Đạo đức khi sử dụng dữ liệu công khai
- OPSEC dành cho người điều tra

### Mục tiêu

Sau phần này, người học cần hiểu rằng OSINT không phải là doxxing, stalking hay xâm phạm đời tư. OSINT phải được thực hiện trong phạm vi hợp pháp, có mục đích chính đáng và tôn trọng quyền riêng tư.

---

## 2. Tư duy phân tích

### Nội dung cần học

- Dao cạo Occam
- Tránh thiên kiến nhận thức
- Không kết luận quá sớm
- Luôn kiểm chứng thông tin từ nhiều nguồn
- Biết phân biệt:
  - Dữ kiện
  - Giả thuyết
  - Suy luận
  - Kết luận

### Công cụ hỗ trợ

- GitMind
- XMind
- Miro
- Obsidian Canvas

---

## 3. Chuẩn bị công cụ cơ bản

### Trình duyệt

- Firefox
- Firefox Multi-Account Containers
- Brave
- Chrome / Chromium

### Công cụ bảo vệ môi trường điều tra

- VPN
- Proxy
- Máy ảo
- Trình duyệt tách biệt profile

### Công cụ ghi chú

- Notion
- Obsidian
- Joplin
- Google Docs

---

# 🔎 Giai đoạn 2: Kỹ năng cơ bản

**Thời gian:** 2–4 tuần

## 1. Google Dorks & Tìm kiếm nâng cao

### Nội dung cần học

Các toán tử tìm kiếm quan trọng:

```bash
site:
intitle:
inurl:
filetype:
ext:
cache:
"exact phrase"
-
*
OR
```

### Ví dụ

```bash
site:example.com filetype:pdf
intitle:"index of"
inurl:admin
"example username" OR "example email"
```

### Mục tiêu

Biết cách tìm thông tin chính xác hơn thay vì chỉ search Google theo kiểu thông thường.

---

## 2. Tra cứu Username & Email

### Công cụ

- WhatsMyName
- Namechk
- Sherlock
- Holehe
- EmailRep
- Have I Been Pwned

### Kỹ năng cần có

- Kiểm tra username xuất hiện ở đâu
- Kiểm tra email có từng bị lộ trong breach không
- Tìm mối liên hệ giữa username, email và tài khoản mạng xã hội
- Không kết luận chỉ dựa trên một nguồn duy nhất

---

## 3. Tìm người & hồ sơ cá nhân

### Nội dung cần học

- Phân tích hồ sơ công khai
- Tìm liên kết giữa các tài khoản
- Kiểm tra ảnh đại diện
- Kiểm tra bio, username, tên hiển thị
- Phân tích thời gian đăng bài
- Phân tích mối quan hệ công khai

### Lưu ý đạo đức

Chỉ phân tích dữ liệu công khai và không sử dụng thông tin để quấy rối, đe dọa, lừa đảo hoặc xâm phạm đời tư người khác.

---

## 4. Tìm kiếm hình ảnh ngược

### Công cụ

- Google Lens
- TinEye
- Yandex Images
- Bing Visual Search

### Metadata

Công cụ thường dùng:

```bash
exiftool image.jpg
```

### Mục tiêu

Biết cách kiểm tra nguồn gốc ảnh, ảnh đã từng xuất hiện ở đâu và có metadata hữu ích hay không.

---

# 🧠 Giai đoạn 3: Trung cấp

**Thời gian:** 4–6 tuần

## 1. Thành thạo công cụ Recon

### Công cụ tổng hợp

- Maltego
- Recon-ng
- SpiderFoot

### Công cụ tìm kiếm hạ tầng Internet

- Shodan
- Censys
- ZoomEye

### Công cụ recon domain

- theHarvester
- Amass
- Subfinder
- Assetfinder

### Mục tiêu

Có khả năng thu thập thông tin về domain, email, subdomain, IP, dịch vụ public và hạ tầng công khai của một tổ chức.

---

## 2. Social Media OSINT

### Nền tảng cần biết

- Twitter / X
- Instagram
- LinkedIn
- Facebook
- TikTok
- Reddit
- Telegram public channels

### Kỹ năng cần học

- Phân tích bài đăng công khai
- Phân tích thời gian đăng
- Phân tích ảnh, video, caption
- Tìm manh mối địa lý từ nội dung công khai
- So sánh thông tin giữa nhiều nền tảng

---

## 3. Domain & IP Intelligence

### Nội dung cần học

- WHOIS lookup
- DNS enumeration
- Reverse DNS
- Passive DNS
- Certificate Transparency logs
- ASN lookup
- IP reputation

### Công cụ

- SecurityTrails
- DNSDumpster
- ViewDNS
- crt.sh
- VirusTotal
- AbuseIPDB
- GreyNoise

---

## 4. Phân tích dữ liệu

### Công cụ

- Excel
- Google Sheets
- Python
- Jupyter Notebook

### Kỹ năng

- Lọc dữ liệu
- Sắp xếp dữ liệu
- Loại bỏ trùng lặp
- Tạo timeline
- Tạo bảng IOC
- Trực quan hóa dữ liệu cơ bản

### Python cơ bản nên học

```python
import pandas as pd

df = pd.read_csv("data.csv")
print(df.head())
print(df["domain"].value_counts())
```

---

# 🛰️ Giai đoạn 4: Nâng cao

**Thời gian:** 6–8 tuần

## 1. GEOINT & Phân tích ảnh vệ tinh

### Công cụ

- Google Earth
- Google Maps
- Sentinel Hub
- NASA Worldview
- Mapillary
- OpenStreetMap

### Kỹ năng cần học

- So sánh địa hình
- Nhận diện đường, sông, núi, biển
- Phân tích bóng đổ
- Phân tích hướng mặt trời
- So sánh ảnh vệ tinh theo thời gian
- Xác định vị trí từ ảnh công khai

---

## 2. Dark Web & Threat Intelligence

### Nội dung cần học

- Khái niệm về Tor
- OPSEC khi nghiên cứu threat intelligence
- Theo dõi nguồn leak công khai
- Theo dõi báo cáo threat intelligence
- Phân tích IOC:
  - IP
  - Domain
  - Hash
  - Email
  - Wallet address

### Lưu ý

Không mua bán dữ liệu, không truy cập nội dung bất hợp pháp, không tham gia diễn đàn tội phạm và không tương tác với tác nhân đe dọa.

---

## 3. Tự động hóa & Tool riêng

### Nội dung cần học

- Python cho OSINT
- Requests
- BeautifulSoup
- Pandas
- API integration
- Regex
- CLI tools

### Ví dụ thư viện Python

```bash
pip install requests beautifulsoup4 pandas
```

### Ví dụ code cơ bản

```python
import requests

url = "https://example.com"
response = requests.get(url)

print(response.status_code)
print(response.text[:500])
```

### API OSINT có thể tìm hiểu

- Hunter.io
- Shodan API
- Censys API
- VirusTotal API
- SecurityTrails API

---

## 4. Mô phỏng đối thủ

### Nội dung cần học

- External Attack Surface Management
- Recon cho pentest
- OSINT trong Red Team
- OSINT trong Purple Team
- OSINT trong Threat Intelligence
- OSINT trong DFIR / SOC

### Kỹ năng báo cáo

Một báo cáo OSINT tốt nên có:

- Mục tiêu điều tra
- Phạm vi điều tra
- Nguồn dữ liệu
- Phương pháp thực hiện
- Timeline
- Bằng chứng
- Đánh giá độ tin cậy
- Kết luận
- Khuyến nghị

---

# 🎯 Giai đoạn 5: Chuyên nghiệp & Nghề nghiệp

## 1. Case Study & Dự án thực tế

### Nguồn tham khảo

- Bellingcat
- OSINT Curious
- Trace Labs
- Sector035
- IntelTechniques
- CyberDefenders
- TryHackMe OSINT rooms
- Hack The Box Sherlocks

### Dự án nên làm

- Điều tra một domain công khai
- Phân tích footprint của một tổ chức giả lập
- Geolocation từ ảnh
- Viết báo cáo OSINT hoàn chỉnh
- Tham gia OSINT CTF
- Làm timeline từ dữ liệu công khai

---

## 2. Chứng chỉ nên học

### Chứng chỉ thực chiến

- TCM Security Practical OSINT
- SANS FOR578
- GIAC GOSI
- Basel Institute OSINT courses

### Miễn phí / giá rẻ

- TryHackMe OSINT
- CyberDefenders OSINT labs
- Bellingcat guides
- OSINT Framework

---

## 3. Học liên tục

### Cộng đồng

- OSINT Curious
- Bellingcat Discord
- Trace Labs
- Reddit r/OSINT
- Twitter / X OSINT community

### Newsletter / Nguồn cập nhật

- Sector035 Week in OSINT
- Bellingcat Newsletter
- IntelTechniques Blog
- OSINT Combine
- SANS DFIR Blog

### Framework

- OSINT Framework
- Awesome OSINT GitHub repositories
- Maltego Transform Hub
- SpiderFoot HX resources

---

# 🏁 Mục tiêu cuối cùng

Sau khi hoàn thành lộ trình này, người học có thể:

- Thu thập thông tin công khai một cách hợp pháp
- Phân tích dữ liệu từ nhiều nguồn khác nhau
- Kiểm chứng thông tin trước khi kết luận
- Điều tra cá nhân, tổ chức hoặc hạ tầng trong phạm vi hợp pháp
- Sử dụng OSINT cho Pentest, Threat Intelligence, DFIR, SOC và Investigations
- Viết báo cáo điều tra chuyên nghiệp
- Trình bày bằng chứng rõ ràng, có nguồn, có timeline

---

# ✅ Checklist học tập

## Nền tảng

- [ ] Hiểu OSINT là gì
- [ ] Hiểu giới hạn pháp lý và đạo đức
- [ ] Biết OPSEC cơ bản
- [ ] Biết dùng mindmap

## Cơ bản

- [ ] Biết Google Dorks
- [ ] Biết tra username
- [ ] Biết tra email
- [ ] Biết reverse image search
- [ ] Biết dùng ExifTool

## Trung cấp

- [ ] Biết dùng Maltego
- [ ] Biết dùng Recon-ng
- [ ] Biết dùng SpiderFoot
- [ ] Biết tra WHOIS / DNS / Passive DNS
- [ ] Biết dùng Shodan / Censys

## Nâng cao

- [ ] Biết GEOINT cơ bản
- [ ] Biết phân tích ảnh vệ tinh
- [ ] Biết viết script Python hỗ trợ OSINT
- [ ] Biết dùng API OSINT
- [ ] Biết tạo báo cáo điều tra

## Chuyên nghiệp

- [ ] Làm ít nhất 3 OSINT CTF
- [ ] Viết ít nhất 3 write-up
- [ ] Làm ít nhất 1 case study hoàn chỉnh
- [ ] Có portfolio OSINT trên GitHub
- [ ] Biết trình bày kết quả điều tra chuyên nghiệp

---

# 📚 Tài nguyên tham khảo

## Website

- OSINT Framework
- Bellingcat
- IntelTechniques
- OSINT Curious
- Sector035
- Trace Labs

## Công cụ

- Maltego
- Recon-ng
- SpiderFoot
- Shodan
- Censys
- ZoomEye
- theHarvester
- Amass
- ExifTool
- Google Earth
- Sentinel Hub

## CTF / Lab

- Trace Labs
- TryHackMe OSINT
- CyberDefenders
- Hack The Box Sherlocks
- PicoCTF OSINT
- OSINT Exercise

---

# ⚠️ Nguyên tắc quan trọng

OSINT phải được sử dụng có trách nhiệm.

Không sử dụng kỹ năng OSINT để:

- Quấy rối người khác
- Doxxing
- Xâm phạm đời tư
- Lừa đảo
- Theo dõi cá nhân trái phép
- Truy cập trái phép hệ thống
- Mua bán hoặc phát tán dữ liệu bị rò rỉ

OSINT tốt là OSINT có bằng chứng, có đạo đức, có phạm vi rõ ràng và có khả năng kiểm chứng.
