# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS + Terraform |
| Tên lab và Region | `day16-xyz-tf`, `us-east-1` |
| Release, provider và model | Release `v1`, provider `gemini`, model `gemini-3.5-flash-lite` |
| Image digest | `sha256:ae95557208c9fb55df9df0bc976f68901d7833ec96addc70730a805b8165adaa` |

## Chuẩn bị (CP0)

- Docker Desktop chạy Linux engine. Buildx, Python, curl, AWS CLI, Terraform và jq đều chạy được trong UCRT64.
- `aws sts get-caller-identity` xác nhận terminal sử dụng IAM user dự kiến qua AWS CLI profile `day16-personal`.
- Script đọc cấu hình LLM trả về `gemini gemini-3.5-flash-lite`. Kiểm tra sự hiện diện của API key trả về `LLM key configured`.

## Deploy và kiểm chứng API

CP1 hoàn thành. Lệnh `./aws/lab.sh deploy-tf v1` trả về:

```text
Deployed v1 (sha256:ae95557208c9fb55df9df0bc976f68901d7833ec96addc70730a805b8165adaa). Run aws/lab.sh endpoint to get the task URL.
```

Lệnh `./aws/lab.sh endpoint` trả về URL HTTP trên cổng 8080, xác nhận task ECS thuộc task definition hiện tại đã healthy. IPv4 công cộng đã được che trong trích đoạn.

```text
$ ./aws/lab.sh endpoint
http://<IPv4 đã che>:8080
```

CP2 hoàn thành. Lệnh `./aws/lab.sh verify` xác nhận health đạt, release và model khớp cấu hình, đồng thời nhận được phản hồi chatbot:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "f32e7a16811d4a3bbe905c5c1d6a315f", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud gồm các bước chính sau:\n\n1. **Chuẩn bị ứng dụng chatbot** và đóng gói thành container (Docker image).\n2. **Cấu hình bảo mật và quản lý thông tin nhạy cảm (secrets)**: Cung cấp các thông tin xác thực (credentials/API keys) khi container khởi động, đồng thời đảm bảo không lưu giữ giá trị của chúng bên trong image hay trong application logs.\n3. **Triển khai container** lên môi trường cloud (ví dụ: AWS hoặc Google Cloud) bằng dịch vụ quản lý container tương ứng."}
```

## Đối chiếu log

CP3 hoàn thành. Dòng log từ CloudWatch Logs, log group `/ecs/day16-xyz-tf`:

```text
2026-11-30T09:58:34.695000+00:00 ecs/chatbot/ee3d0569d2244324b8666fec012bfe21 INFO:     chat_ok request_id=f32e7a16811d4a3bbe905c5c1d6a315f version=v1 latency_ms=1880 tool_calls=1
```

`request_id` và release `v1` khớp với dòng `DAY16_SMOKE` ở CP2. Ứng dụng ghi nhận thời gian xử lý 1.880 ms và một lần gọi tool.

## Danh tính, đường request và secret

IAM user qua profile `day16-personal` thực hiện deploy bằng AWS CLI và Terraform. Khi khởi động task, ECS dùng task execution role để kéo image từ ECR, gửi log đến CloudWatch và đọc tham số `SecureString` trong Systems Manager Parameter Store. ECS truyền giá trị tham số vào container qua biến `LLM_API_KEY`. Ứng dụng dùng key này để xác thực với Gemini API.

Máy gọi gửi request đến IPv4 công cộng của task ECS qua TCP 8080. Security group giới hạn nguồn theo IPv4 đã cấu hình. Container gọi Gemini API qua HTTPS.

## Dọn tài nguyên

CP4 hoàn thành. Sau khi lưu kết quả kiểm chứng và log, đã chạy `./aws/lab.sh destroy-tf` cho lab `day16-xyz-tf` tại `us-east-1` bằng profile `day16-personal`.

```text
$ ./aws/lab.sh destroy-tf
cleanup_ok lab=day16-xyz-tf
```

## Phần tự chọn hoặc lỗi còn gặp

Các lần deploy đầu trên UCRT64 gặp lỗi đọc đường dẫn file tạm và lỗi `PutParameter` do định dạng tên tham số SSM. Sau khi cập nhật script để xử lý đường dẫn Windows và giữ đúng tên SSM, lần chạy lại đã triển khai thành công release `v1` và xác nhận task healthy.
