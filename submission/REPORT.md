# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · Terraform |
| Tên lab và Region | `day16-2a202603541-tf` · `us-east-1` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:43e9962a89962bdf117f23576066ff21aac7f598708a590ae81dc2d428fac485` |

## Deploy và kiểm chứng API

Môi trường chạy gồm Git Bash, Docker Linux với Buildx, Terraform 1.17.2, jq 1.8.2 và AWS CLI. Phiên AWS CLI trỏ tới đúng tài khoản sandbox trong Terraform state. Terraform kiểm tra cấu hình hợp lệ và dùng lại image `v1` đã có trong ECR.

```text
$ LLM_MODEL=gemini-3.5-flash-lite ./aws/lab.sh deploy-tf v1
Apply complete! Resources: 1 added, 1 changed, 1 destroyed.
Deployed v1 (sha256:43e9962a89962bdf117f23576066ff21aac7f598708a590ae81dc2d428fac485). Run aws/lab.sh endpoint to get the task URL.
```

ECS xác nhận service `chatbot` hoạt động với 1/1 task Fargate.

```json
{"status":"ACTIVE","launch_type":"FARGATE","desired":1,"running":1,"rollout":"IN_PROGRESS"}
```

```text
$ ./aws/lab.sh verify
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "9ea371a0108c487a95ab6b2fa4b83d61", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud (bao gồm cả AWS và Google Cloud) thường gồm các bước cơ bản sau:\n\n1. **Chuẩn bị ứng dụng và Docker hóa:** Đóng gói chatbot thành một container Docker.\n2. **Quản lý bảo mật (Secrets Management):** Cung cấp thông tin xác thực (credentials/API keys) khi container khởi động, đảm bảo **không** lưu giá trị này trực tiếp trong image Docker hay trong application logs.\n3. **Triển khai lên Cloud Service:** Đẩy image lên cloud registry và chạy trên dịch vụ container tương ứng (như AWS ECS/EKS hoặc Google Cloud Run/GKE)."}
```

## Đối chiếu CloudWatch

Lệnh `./aws/lab.sh logs` lấy dòng dưới đây từ log group `/ecs/day16-2a202603541-tf`, có cùng `request_id` với phản hồi API.

```text
2026-12-01T19:05:40.793000+00:00 chat_ok request_id=9ea371a0108c487a95ab6b2fa4b83d61 version=v1 latency_ms=2289 tool_calls=1
```

Release `v1`, `tool_calls=1`, độ trễ `2289 ms`.

## Danh tính, đường request và secret

- **Danh tính triển khai** (deploy identity) là phiên AWS CLI của học viên trên sandbox. Terraform dùng thông tin xác thực này để tạo hạ tầng và truyền execution role cho ECS. Script dùng cùng phiên để truy cập ECR, lưu tham số SSM và đọc log.
- **Danh tính thực thi** (task execution role) được Fargate dùng để kéo image từ ECR, ghi log vào `/ecs/day16-2a202603541-tf` và đọc đúng tham số SSM. Mã chatbot gọi Gemini qua HTTPS và không cần task role để gọi API AWS.
- **Đường request** đi từ máy học viên qua Internet Gateway vào subnet công khai của VPC, đến Public IPv4 trên ENI của task Fargate. Security group chỉ mở TCP `8080` từ IPv4 `/32` của máy học viên và cho phép kết nối ra ngoài qua HTTPS `443`.
- **Secret** nằm trong SSM Parameter Store dưới dạng `SecureString` tại `/day16/terraform/<LAB_NAME>/<lineage>/llm-api-key/gemini`. Khi khởi động container, ECS dùng execution role đọc tham số và đưa giá trị vào biến môi trường `LLM_API_KEY`. Task definition và Terraform state lưu ARN tham chiếu.

## Dọn tài nguyên

```text
$ ./aws/lab.sh destroy-tf
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603541-tf
```

State sau khi dọn có 0 tài nguyên do Terraform quản lý. Script cũng xác nhận tham số SSM theo đúng tên lab và lineage đã được thu hồi.

## Xử lý sự cố

Trên Windows, Git Bash tự chuyển đổi một số đối số dạng đường dẫn khi gọi AWS CLI. Lượt chạy dùng cấu hình Git Bash để giữ nguyên tên tham số SSM và log group CloudWatch, đồng thời chuyển đường dẫn tệp JSON tạm sang dạng Windows khi cần. Các lệnh lab trong báo cáo được gọi qua Git Bash.

Lượt đầu dùng `gemini-3.1-flash-lite`. `/healthz` và `/version` trả HTTP 200, nhưng `/chat` trả 502. Một task chẩn đoán Fargate dùng cùng image, mạng và secret nhận `503 UNAVAILABLE` từ Gemini khi chạy agent do model quá tải. Sau các lần thử lại, lượt chạy được kiểm chứng dùng `gemini-3.5-flash-lite` qua biến môi trường của lệnh deploy. Release và image digest giữ nguyên.

Phần phát hành và quay lui L4 là tự chọn và chưa thực hiện.
