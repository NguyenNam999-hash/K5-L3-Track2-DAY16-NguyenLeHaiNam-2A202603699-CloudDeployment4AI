# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Lê Hải Nam · 2A202603699 |
| Cloud và cách triển khai | Google Cloud · Terraform (`./gcp/lab.sh deploy-tf v1`) |
| Tên lab và Region | `day16-2a202603699-tf` · `us-central1` |
| Release, provider và model | `v1` · `openrouter` · `nvidia/nemotron-3.5-super-vl:free` |
| Image digest | `sha256:f674ce591f082c732e7b0edec3970cf488b462f8c9358d0cea425ac01ea1042d` |

## Deploy và kiểm chứng API

Dòng xác nhận deploy (Terraform apply thành công, image được tham chiếu bằng digest):

```text
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
Deployed v1 (sha256:f674ce591f082c732e7b0edec3970cf488b462f8c9358d0cea425ac01ea1042d).
```

Dịch vụ Cloud Run đang chạy (`gcloud run services describe`):

```text
Ready	True	day16-2a202603699-tf-00002-l6d	day16-2a202603699-tf@<PROJECT_ID>.iam.gserviceaccount.com
```

Kết quả `./gcp/lab.sh verify`:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "nvidia/nemotron-3.5-super-vl:free", "provider": "openrouter", "request_id": "e50938226d2e45f489587c8ac7436599", "reply": "Theo ghi chú Day 16 (AWS), triển khai chatbot trên cloud gồm các bước chính sau:\n\n1. **ECR** lưu trữ image của chatbot.\n2. **ECS** lên lịch và quản lý dịch vụ.\n3. **Fargate** cung cấp tài nguyên compute.\n4. **CloudWatch** thu nhận và quản lý logs."}
```

## Đối chiếu log

Dòng `chat_ok` trong Cloud Logging khớp `request_id` của response:

```text
2026-11-30T15:32:12.453841Z  INFO:     chat_ok request_id=e50938226d2e45f489587c8ac7436599 version=v1 latency_ms=9287 tool_calls=1
```

Release trong log là `v1`, trùng với `/version` và `/chat`. `tool_calls=1`: agent đã gọi `lookup_lab_topic` một lần trước khi trả lời.

## Danh tính, đường request và secret

- **Danh tính deploy:** tài khoản Google của học viên (vai trò Owner trên project) đăng nhập bằng `gcloud auth login`. `lab.sh` lấy access token tạm thời của phiên này (`gcloud auth print-access-token`) và truyền cho Terraform qua `GOOGLE_OAUTH_ACCESS_TOKEN`; cùng token đó dùng để `docker login` và push image lên Artifact Registry.
- **Danh tính runtime:** container chạy bằng service account riêng của lab `day16-2a202603699-tf@<PROJECT_ID>.iam.gserviceaccount.com`. Service account này chỉ được cấp `roles/secretmanager.secretAccessor` trên đúng secret của lab, không có quyền deploy.
- **Đường request:** client → URL HTTPS của Cloud Run (`*.run.app`, ingress all nhưng bật IAM invoker) → Cloud Run kiểm tra ID token (`gcloud auth print-identity-token`) của người gọi có quyền `run.invoker` → chuyển tới container ở cổng 8080 → FastAPI `/chat` → LangChain agent gọi OpenRouter.
- **Secret:** key LLM từ `.env` được `lab.sh` ghi vào Secret Manager của project (`day16-2a202603699-tf-llm-api-key`) bằng `gcloud secrets versions add`, không nằm trong image hay Terraform state (state chỉ giữ số version). Cloud Run gắn secret version đó vào container thành biến môi trường `LLM_API_KEY` khi khởi động.

## Dọn tài nguyên

Lệnh: `./gcp/lab.sh destroy-tf` (cùng checkout, `.states/`, project, Region `us-central1` và `LAB_NAME=day16-2a202603699-tf`).

```text
Destroy complete! Resources: 5 destroyed.
cleanup_ok lab=day16-2a202603699-tf
```

Kiểm tra lại sau khi dọn: `gcloud run services list`, `gcloud artifacts repositories list --location us-central1`, `gcloud secrets list` và `gcloud iam service-accounts list --filter='email~day16'` đều không còn tài nguyên nào. Secret Manager của lab do Terraform quản lý nên đã bị xóa cùng lượt destroy (trên Google Cloud không cần xóa secret thủ công như AWS).

## Phần tự chọn hoặc lỗi còn gặp

Lần deploy đầu dùng `openai/gpt-4.1-mini` qua OpenRouter: `/ready` và `/version` đạt nhưng `/chat` trả 502. Log Cloud Run ghi `chat_failed request_id=a1e6f5e78bed4bb780954613e1205c7e error_type=PaymentRequiredResponseError`; gọi trực tiếp OpenRouter cho HTTP 402 "Insufficient credits". Đã deploy lại `v1` (cùng image digest) với model miễn phí có hỗ trợ tool calling `nvidia/nemotron-3.5-super-vl:free` (đặt qua biến `LLM_MODEL`), sau đó verify đạt như trên.
