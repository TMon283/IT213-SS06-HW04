# Banking AI Agent - Slot Filling

Ứng dụng Spring Boot/Spring AI minh họa agent chuyển tiền chỉ gọi tool sau khi đã có đủ `senderAccountId`, `receiverAccountNumber`, `bankCode` và `amount`.

## Chạy ứng dụng

Ứng dụng mặc định dùng Ollama OpenAI-compatible API và model `qwen2.5:3b` tại `http://localhost:11434`.

```powershell
.\gradlew.bat bootRun
```

Mỗi chuỗi hội thoại phải tái sử dụng cùng một `conversationId`. Trong demo, `senderAccountId` đại diện cho dữ liệu lấy từ phiên đăng nhập; ở hệ thống thật trường này nên được lấy từ `SecurityContext`, không nhận trực tiếp từ client.

```powershell
$body1 = @{
  conversationId = "transfer-demo-01"
  senderAccountId = "ACC-001"
  message = "Chuyển giúp tôi 100k"
} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://localhost:8080/api/banking/chat -ContentType application/json -Body $body1

$body2 = @{
  conversationId = "transfer-demo-01"
  senderAccountId = "ACC-001"
  message = "Tài khoản nhận là 123456 ngân hàng Techcombank"
} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://localhost:8080/api/banking/chat -ContentType application/json -Body $body2
```

`MessageWindowChatMemory` trong Spring AI 2.x sử dụng repository in-memory mặc định. `MessageChatMemoryAdvisor` tự nạp/lưu lịch sử, còn `ChatMemory.CONVERSATION_ID` tách biệt bộ nhớ giữa các cuộc hội thoại.
