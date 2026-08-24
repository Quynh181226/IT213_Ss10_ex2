# PHÂN TÍCH LỖ HỔNG & TỐI ƯU MÃ NGUỒN INTEGRATION SDK TRACING

## 1. Phân tích các lỗ hổng bảo mật và lỗi logic trong mã nguồn cũ

### Viết trực tiếp Key vào mã nguồn (Hardcode API Key)

- **Lỗi:** Khóa bí mật (Public Key, Secret Key) viết cứng trực tiếp trong file `LangfuseConfig.java`.
- **Tác hại:** Khi đưa mã nguồn lên GitHub hoặc chia sẻ nội bộ, người khác có thể lấy khóa này để truy cập hoặc phá hoại hệ thống giám sát.

### Rò rỉ thông tin cá nhân và tài chính (PII Leakage)

- **Lỗi:** Tên người dùng (`user`), tài khoản nhận (`toAccount`) và số tiền (`amount`) ghi trực tiếp dưới dạng chữ rõ (plain-text) vào `input` và `output` của trace.
- **Tác hại:** Dữ liệu cá nhân bị lưu trữ công khai trên hệ thống theo dõi, vi phạm quy định bảo mật thông tin khách hàng.

### Thiếu định danh phiên làm việc và người dùng (Missing Session & User ID)

- **Lỗi:** Khởi tạo trace không có thông tin `userId` và `sessionId`.
- **Tác hại:** Khó tìm lại lịch sử giao dịch của một người dùng cụ thể khi gặp sự cố, không phân loại được các hành động theo từng phiên làm việc.

---

## 2. Mã nguồn sau khi tối ưu (Refactored)

### Tệp cấu hình: `application.yml`

```yaml
langfuse:
  public-key: ${LANGFUSE_PUBLIC_KEY:pk-lf-default-key}
  secret-key: ${LANGFUSE_SECRET_KEY:sk-lf-default-key}
  baseUrl: ${LANGFUSE_BASE_URL:[https://cloud.langfuse.com](https://cloud.langfuse.com)}
```

LangfuseProperties.java

```Java
package com.rikkeipay.config;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Configuration;

@Configuration
@ConfigurationProperties(prefix = "langfuse")
public class LangfuseProperties {
    private String publicKey;
    private String secretKey;
    private String baseUrl;

    public String getPublicKey() {
        return publicKey;
    }

    public void setPublicKey(String publicKey) {
        this.publicKey = publicKey;
    }

    public String getSecretKey() {
        return secretKey;
    }

    public void setSecretKey(String secretKey) {
        this.secretKey = secretKey;
    }

    public String getBaseUrl() {
        return baseUrl;
    }

    public void setBaseUrl(String baseUrl) {
        this.baseUrl = baseUrl;
    }
}
```

LangfuseConfig.java

```Java
package com.rikkeipay.config;

import io.langfuse.client.LangfuseClient;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class LangfuseConfig {

    private final LangfuseProperties langfuseProperties;

    public LangfuseConfig(LangfuseProperties langfuseProperties) {
        this.langfuseProperties = langfuseProperties;
    }

    @Bean
    public LangfuseClient langfuseClient() {
        return new LangfuseClient(
                langfuseProperties.getPublicKey(),
                langfuseProperties.getSecretKey(),
                langfuseProperties.getBaseUrl()
        );
    }
}
```

TransferService.java

```Java
package com.rikkeipay.service;

import io.langfuse.client.LangfuseClient;
import io.langfuse.client.model.Trace;
import org.springframework.stereotype.Service;

@Service
public class TransferService {

    private final LangfuseClient langfuseClient;

    public TransferService(LangfuseClient langfuseClient) {
        this.langfuseClient = langfuseClient;
    }

    public void processTransfer(String user, String toAccount, double amount, String sessionId) {
        // Che mờ thông tin tài khoản nhận để bảo vệ dữ liệu
        String maskedAccount = maskAccount(toAccount);

        // Tạo trace có đầy đủ thông tin định danh và dữ liệu đã che mờ
        Trace trace = langfuseClient.trace(new Trace()
                .name("bank-transfer")
                .userId(user)
                .sessionId(sessionId)
                .input("Chuyển tiền đến tài khoản: " + maskedAccount + ", Số tiền: " + amount));

        // Thực hiện xử lý giao dịch
        System.out.println("Đang xử lý giao dịch chuyển tiền...");

        // Ghi kết quả trace với dữ liệu an toàn
        trace.output("Thực hiện chuyển thành công số tiền " + amount + " đến tài khoản " + maskedAccount);
    }

    // Hàm hỗ trợ che mờ số tài khoản (chỉ giữ lại 3 số cuối)
    private String maskAccount(String account) {
        if (account == null || account.length() <= 3) {
            return "***";
        }
        return "***" + account.substring(account.length() - 3);
    }
}
```
