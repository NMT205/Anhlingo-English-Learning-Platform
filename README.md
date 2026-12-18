# Anhlingo – English Learning Platform

Nền tảng học tiếng Anh gồm **web (React)**, **backend API (Node.js/Express)** và **ứng dụng Android (Java)**, dùng chung một cơ sở dữ liệu PostgreSQL. Hệ thống có hai nhóm người dùng: **người học** (học theo lộ trình, flashcard, từ điển, luyện đề, streak, bảng xếp hạng) và **quản trị viên** (người dùng, phân quyền, đề thi, cấu hình hệ thống, giám sát).

![Frontend](https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite-61DAFB?logo=react&logoColor=white)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express%205-339933?logo=nodedotjs&logoColor=white)
![Database](https://img.shields.io/badge/Database-PostgreSQL%2015-4169E1?logo=postgresql&logoColor=white)
![Queue](https://img.shields.io/badge/Queue-Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Mobile](https://img.shields.io/badge/Mobile-Android%20(Java)-3DDC84?logo=android&logoColor=white)

<!-- Thêm ảnh chụp màn hình ở đây, ví dụ:
## Ảnh minh họa
| Trang chủ | Lộ trình | Flashcard | Làm đề |
|---|---|---|---|
| ![](docs/img/home.png) | ![](docs/img/path.png) | ![](docs/img/flashcard.png) | ![](docs/img/exam.png) |
-->

## Tính năng

### Chung
- Đăng ký, đăng nhập bằng JWT lưu trong cookie; phiên đăng nhập lưu ở Redis.
- Phân quyền theo vai trò (`ADMIN`, `STUDENT`) và quyền chi tiết như `MANAGE_USERS`, `MANAGE_EXAMS`, `TAKE_EXAMS`, `VIEW_DICTIONARY`.
- Giao diện web responsive (có thanh điều hướng dưới cho mobile); app Android có chế độ tối.

### Dành cho người học
- **Onboarding và bài kiểm tra đầu vào:** chọn mục tiêu học, làm bài placement để xác định trình độ.
- **Lộ trình học:** các chủ đề mở khóa dần theo độ thành thạo của chủ đề trước (ngưỡng cấu hình được).
- **Bài học theo chủ đề:** học từ vựng rồi làm câu hỏi trắc nghiệm kiểm tra; phiên học được lưu trên server để tiếp tục giữa các thiết bị.
- **Flashcard:** ôn tập theo thuật toán lặp lại ngắt quãng (SuperMemo), có mục tiêu ôn mỗi ngày và thưởng khi thành thạo từ.
- **Từ điển Anh–Việt:** tra nhanh, tách nghĩa theo từng sense, phân loại theo chủ đề; luyện phát âm.
- **Luyện đề:** danh sách đề theo chủ đề, làm bài có đồng hồ, cảnh báo rời màn hình, nộp bài, xem lại đáp án và nhận phản hồi AI.
- **Streak, XP, thành tích, bảng xếp hạng** và thống kê hoạt động hằng ngày.
- **Từ yếu:** gom các từ hay sai để ôn lại (trên Android).

### Dành cho quản trị viên
- **Dashboard** tổng quan học tập và vận hành.
- **Quản lý người dùng, vai trò và quyền.**
- **Quản lý đề thi** và **sinh đề bằng AI** (Groq) theo chủ đề.
- **Cấu hình hệ thống** (ngưỡng mở khóa, số từ mỗi bài, số câu mỗi bài, mục tiêu flashcard, XP, ...).
- **Nhật ký API:** thống kê request lưu trong MongoDB.
- **Giám sát worker Kafka.**

## Công nghệ sử dụng

| Thành phần | Chi tiết |
|---|---|
| Frontend | React 19, Vite, Redux Toolkit, React Router 7, Tailwind CSS 4, Axios |
| Backend | Node.js ≥ 22.12, Express 5, JWT, cookie-parser, `pg`, `redis`, `mongodb` |
| Cơ sở dữ liệu | PostgreSQL 15 (dữ liệu chính), Redis (session, cache), MongoDB 7 (nhật ký API) |
| Hàng đợi sự kiện | Apache Kafka 3 broker (KRaft) + Kafka UI, `kafkajs`, mẫu outbox (`event_outbox`) |
| AI | Groq qua SDK `openai` (sinh đề, phản hồi bài làm) |
| Lặp lại ngắt quãng | `supermemo` |
| Mobile | Android (Java), Retrofit + OkHttp, `minSdk 26` |
| Công cụ | Docker Compose, ESLint, SonarCloud, GitHub Actions |

## Kiến trúc và cấu trúc dự án

Backend theo mô hình nhiều lớp: `routes → controllers → services → repositories/models`. Các tác vụ nặng hoặc bất đồng bộ (chấm đề, cộng XP, cập nhật streak, sinh sẵn bài học, phân tích từ vựng, thẻ thông minh) được đẩy qua Kafka và xử lý bởi các consumer trong `kafka:worker`. Web và Android gọi chung REST API `/api/v1`.

```
Anhlingo-English-Learning-Platform/
├── backend/
│   └── src/
│       ├── routes/ controllers/ services/ repositories/ models/
│       ├── middlewares/   # auth, phân quyền, metrics, xử lý lỗi
│       ├── kafka/         # producers, consumers, worker
│       ├── config/        # db, redis, kafka, cors, env
│       └── scripts/       # seed, import từ điển, sinh đề, script Python
├── frontend/
│   └── src/               # pages, components, layouts, routes, store, api
├── mobile/                # Android (Java), package com.els.app
├── dbchangelog/           # schema.sql, seeds/, migrations/
├── shared/                # chính sách dùng chung web, backend và mobile (JSON/MJS)
├── docs/                  # SETUP.md, báo cáo, tài liệu mobile
├── sodo/                  # sơ đồ PlantUML / draw.io
├── docker-compose.yml         # PostgreSQL, Redis, MongoDB
└── docker-compose.kafka.yml   # Kafka cluster + Kafka UI
```

## Mô hình dữ liệu

Cơ sở dữ liệu `els_db` (PostgreSQL), tạo bởi `dbchangelog/schema.sql`:

| Nhóm | Bảng |
|---|---|
| Phân quyền | `roles`, `permissions`, `role_permissions`, `users` |
| Nội dung học | `topics`, `words`, `dict_senses`, `idioms`, `word_questions`, `topic_goal_priority` |
| Học và ôn tập | `flashcards`, `lesson_sessions`, `lesson_attempts`, `flashcard_mastery_rewards`, `streak_logs` |
| Thi cử | `exams`, `questions`, `exam_sessions`, `exam_results`, `exam_answers` |
| Hệ thống | `system_settings`, `event_outbox` |

Các thay đổi sau bản đầu nằm trong `dbchangelog/migrations/`, đặt tên theo thời gian.

## Cài đặt và chạy

**Yêu cầu:** Git, Node.js ≥ 22.12 và npm, Docker + Docker Compose, một client PostgreSQL (DBeaver, pgAdmin hoặc DataGrip). Python 3.11/3.12 nếu xử lý từ điển. Android Studio nếu chạy app Android.

### 1. Tải mã nguồn và cài thư viện

```bash
git clone https://github.com/NMT205/Anhlingo-English-Learning-Platform.git
cd Anhlingo-English-Learning-Platform

npm --prefix backend ci
npm --prefix frontend ci
```

### 2. Cấu hình môi trường

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

(Windows PowerShell: dùng `Copy-Item` thay cho `cp`.)

| Biến (`backend/.env`) | Ý nghĩa |
|---|---|
| `DATABASE_URL`, `REDIS_URL`, `API_LOG_MONGO_URL`, `KAFKA_BROKERS` | Đã khớp với Docker Compose mặc định |
| `JWT_SECRET` | **Đặt giá trị riêng của bạn** |
| `GROQ_API_KEY`, `GROQ_MODEL` | Cần cho sinh đề và phản hồi AI |
| `MW_COLLEGIATE_API_KEY`, `MW_LEARNERS_API_KEY` | Khóa Merriam-Webster (tùy chọn) |

### 3. Khởi động hạ tầng

```bash
docker compose up -d
docker compose -f docker-compose.kafka.yml up -d
```

### 4. Nạp dữ liệu (lần chạy đầu)

Trên database `els_db` trống, mở SQL Editor và chạy lần lượt:

1. `dbchangelog/schema.sql`
2. `dbchangelog/seeds/seed_permissions.sql`

Sau đó chạy trong thư mục `backend/`:

```bash
npm run init:settings
npm run seed:topics
npm run seed:policy
npm run seed:admin
npm run seed:placement
```

Tài khoản quản trị local: `admin` / `admin123` (chạy lại `seed:admin` sẽ đặt lại mật khẩu). Nếu nâng cấp database đã có, chạy các file chưa áp dụng trong `dbchangelog/migrations/` theo thứ tự tên file.

### 5. Chạy ứng dụng

Mỗi lệnh chạy trong một terminal riêng, sau khi Kafka đã sẵn sàng:

```bash
npm --prefix backend run dev           # API
npm --prefix backend run kafka:worker  # Kafka worker
npm --prefix frontend run dev          # Web
```

| Dịch vụ | Địa chỉ |
|---|---|
| Web | http://localhost:5173 |
| Trang quản trị | http://localhost:5173/admin/login |
| Backend (health check: `/health`) | http://localhost:5000 |
| Kafka UI | http://localhost:8085 |
| PostgreSQL | `localhost:5432`, DB `els_db` |
| Redis | `localhost:6379` |
| MongoDB | `mongodb://127.0.0.1:27018/anhlingo_logs` |

Dừng và giữ nguyên dữ liệu:

```bash
docker compose -f docker-compose.kafka.yml stop
docker compose stop
```

> Tránh dùng `docker compose down -v` nếu muốn giữ dữ liệu.

### 6. (Tùy chọn) Nạp từ điển và sinh đề

Đặt file nguồn `backend/src/data/stardict_en_vi.txt`, rồi trong `backend/`:

```bash
npm run import:dict

python -m venv .venv
./.venv/bin/python -m pip install psycopg2-binary python-dotenv sentence-transformers wordfreq
./.venv/bin/python src/scripts/classify_topics.py
./.venv/bin/python src/scripts/split_senses.py --batch 15000

npm run gen:exams    # cần GROQ_API_KEY
```

Trên Windows thay `./.venv/bin/python` bằng `./.venv/Scripts/python.exe`. Lần đầu cần mạng để tải model phân chủ đề.

### 7. Chạy ứng dụng Android

1. Mở thư mục `mobile/` bằng Android Studio (SDK 36.1), dùng emulator hoặc thiết bị Android API 26 trở lên.
2. Chạy backend, Docker và Kafka worker như trên.
3. Đặt `BASE_URL` trong `mobile/app/build.gradle.kts`:
   - Emulator: `http://10.0.2.2:5000/api/v1/`
   - Điện thoại thật: `http://<IP-LAN-máy-backend>:5000/api/v1/` (cùng mạng với điện thoại)
4. Gradle Sync, chọn cấu hình `app` rồi bấm **Run**.

Build APK debug (trong `mobile/`):

```bash
./gradlew assembleDebug      # Windows: .\gradlew.bat assembleDebug
# Kết quả: mobile/app/build/outputs/apk/debug/app-debug.apk
```

## Tài liệu

- [Hướng dẫn cài đặt chi tiết](docs/SETUP.md)
- [Đồng bộ phiên bài học cho Android](docs/DONG_BO_BAI_HOC_MOBILE.md)
- Báo cáo thiết kế (use case, hoạt động, tuần tự, ERD): [`docs/reports/`](docs/reports/) và [`sodo/`](sodo/)

## Hạn chế hiện tại và hướng phát triển

- **Đồng bộ phiên bài học trên Android:** backend đã có API nhưng chưa có bằng chứng nghiệm thu trên hai thiết bị (xem tài liệu đồng bộ).
- **Thông tin đăng nhập mặc định:** `admin/admin123`, mật khẩu PostgreSQL và `JWT_SECRET` mẫu chỉ dùng cho môi trường local; cần đổi khi triển khai.
- **Hạ tầng nặng khi chạy local:** Kafka 3 broker, Redis, MongoDB và PostgreSQL cùng chạy; có thể thêm cấu hình Kafka 1 broker cho máy yếu.
- **Dữ liệu từ điển:** file nguồn không nằm trong repository, người dùng phải tự chuẩn bị.
- **Kiểm thử:** chưa có bộ kiểm thử tự động đầy đủ cho web và mobile.

## Tác giả

Ngô Minh Tuấn

Repository: [NMT205](https://github.com/NMT205)
