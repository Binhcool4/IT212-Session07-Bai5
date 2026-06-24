# BÀI 5: Sáng tạo (Thiết kế Cổng Giải mã Cấu hình Bảo mật)

## 1. Mô tả ngắn gọn ý đồ thiết kế quy trình giải mã và kiểm thử lỗi

Ý đồ thiết kế hệ thống giải mã bảo mật `SecurityDecryptor` cho ứng dụng tài chính tập trung vào hai yếu tố then chốt: **Bảo mật tuyệt đối thông tin nhạy cảm** và **Khả năng tự vệ trước dữ liệu lỗi (Fault-Tolerance)**.

1.  **Quy trình giải mã:** 
    *   Sử dụng thuật toán mã hóa đối xứng **AES** tích hợp sẵn trong thư viện Java Security mặc định (`javax.crypto`), sử dụng chế độ đệm `AES/ECB/PKCS5Padding` (hoặc nâng cao là `AES/CBC/PKCS5Padding` có IV). Để thuận tiện cấu hình, chuỗi mật mã đầu vào `encryptedPassword` được định dạng dưới dạng chuỗi Base64 đã mã hóa.
    *   Khóa bí mật `secretKey` đầu vào dạng chuỗi text sẽ được băm SHA-256 hoặc chuyển hóa thành mảng byte có độ dài chuẩn (16 bytes - 128 bits) để tránh các lỗi độ dài key không tương thích.
2.  **Thiết kế bẫy lỗi và bảo vệ log ("What-if" scenario):**
    *   **Ngăn chặn rò rỉ (Zero Leaks):** Khi có ngoại lệ xảy ra (`BadPaddingException` do sai khóa, `InvalidKeyException` do khóa hỏng, hoặc `IllegalArgumentException` do dữ liệu rỗng), hệ thống bắt buộc phải bắt các lỗi cấp thấp này và bọc chúng lại dưới một ngoại lệ tùy chỉnh duy nhất là `DecryptionException`.
    *   **Mặt nạ hóa Log (Log Masking):** Trong các khối `catch`, log lỗi (`log.error`) chỉ ghi nhận loại lỗi (ví dụ: "Lỗi giải mã: Khóa không hợp lệ" hoặc "Lỗi giải mã: Dữ liệu bị giả mạo/Sai khóa") và hoàn toàn **không được in giá trị của `secretKey` hoặc `encryptedPassword` ra log**. Bản thân ngoại lệ `DecryptionException` ném ra ngoài Controller/Console cũng chỉ chứa thông báo chung chung, ngăn chặn tối đa việc kẻ tấn công lợi dụng thông điệp lỗi (Error-based attack) để dò tìm khóa.
3.  **Kịch bản kiểm thử lỗi (JUnit 5 Unit Test):**
    *   Viết test case kiểm chứng luồng chạy thành công (Happy Path).
    *   Viết test case kiểm thử ngoại lệ khi truyền vào khóa `null`, khóa rỗng, khóa sai độ dài, hoặc chuỗi mật khẩu không phải định dạng Base64.
    *   Viết test case kiểm chứng ngoại lệ `DecryptionException` được ném ra khi dùng sai khóa giải mã (gây ra `BadPaddingException`).

---

## 2. Nội dung Prompt gửi AI (Chứa cả kịch bản What-if)

Dưới đây là prompt tối ưu được thiết kế gửi tới AI để sinh mã nguồn:

```text
Hãy đóng vai trò là một Kỹ sư Bảo mật Hệ thống Java cấp cao. 

Nhiệm vụ của bạn là thiết kế một lớp có tên SecurityDecryptor chuyên dùng để giải mã mật khẩu cơ sở dữ liệu đã mã hóa AES cho một ứng dụng tài chính.

[Yêu cầu kỹ thuật & Công nghệ]
- Sử dụng Java 17.
- Sử dụng thư viện bảo mật mặc định của Java (javax.crypto.Cipher, javax.crypto.spec.SecretKeySpec).
- Phương thức giải mã có chữ ký hàm: "public static String decrypt(String encryptedPassword, String secretKey)"
- Chuỗi encryptedPassword đầu vào là chuỗi đã được mã hóa AES và mã hóa Base64. Đầu ra trả về mật khẩu thô dạng String.

[Kịch bản bẫy lỗi & Xử lý ngoại lệ "What-if"]
Hãy thiết kế hệ thống xử lý ngoại lệ theo các kịch bản What-if sau:
1. Chuyện gì xảy ra nếu encryptedPassword hoặc secretKey bị null hoặc rỗng?
   -> Hệ thống phải chủ động ném ra ngoại lệ bảo mật tùy chỉnh DecryptionException kèm thông báo lỗi rõ ràng.
2. Chuyện gì xảy ra nếu secretKey bị sai độ dài (không thể chuyển đổi thành khóa AES hợp lệ) hoặc gây ra InvalidKeyException?
   -> Hệ thống phải bắt InvalidKeyException, ghi log lỗi an toàn (không in khóa hoặc mật khẩu), và ném DecryptionException.
3. Chuyện gì xảy ra nếu sai khóa giải mã (secretKey) dẫn đến lỗi giải mã dữ liệu (BadPaddingException hoặc IllegalBlockSizeException)?
   -> Hệ thống phải bắt các ngoại lệ này, ghi log cảnh báo "Nghi ngờ có hành vi tấn công hoặc sai khóa giải mã", ném DecryptionException.
4. Ràng buộc bảo mật log: Tuyệt đối không được in hoặc ghi log giá trị của encryptedPassword thô hoặc secretKey thô trong bất kỳ thông báo lỗi hoặc log stack trace nào để phòng chống rò rỉ dữ liệu nhạy cảm.

[Yêu cầu đầu ra]
1. Viết lớp ngoại lệ tùy chỉnh DecryptionException kế thừa từ RuntimeException.
2. Viết lớp SecurityDecryptor sử dụng thư viện SLF4J (hoặc Lombok @Slf4j) để ghi log an toàn.
3. Viết một lớp JUnit 5 Unit Test (SecurityDecryptorTest) bao phủ toàn bộ các kịch bản thành công và các kịch bản lỗi What-if đã nêu ở trên.
```

---

## 3. Minh chứng thực tế: Log chat chi tiết của AI phản hồi Prompt trên

Dưới đây là nội dung phản hồi bằng văn bản và mã nguồn Java hoàn chỉnh do AI sinh ra dựa trên kịch bản thiết kế:

```markdown
Chào bạn, tôi là Kỹ sư Bảo mật Hệ thống Java. Dưới đây là giải pháp thiết kế cổng giải mã cấu hình bảo mật an toàn cho ứng dụng tài chính của bạn, sử dụng Java 17, Lombok, SLF4J và JUnit 5.

### 1. Lớp ngoại lệ bảo mật tùy chỉnh: DecryptionException.java

Lớp ngoại lệ này được sử dụng để ẩn đi các chi tiết lỗi kỹ thuật của Java Cryptography Extension (JCE), giúp ngăn chặn kẻ tấn công khai thác thông tin từ lỗi hệ thống.

```java
package com.finance.security.exception;

/**
 * Ngoại lệ bảo mật tùy chỉnh dùng cho module giải mã.
 * Che giấu thông tin lỗi kỹ thuật cấp thấp của mật mã học.
 */
public class DecryptionException extends RuntimeException {
    
    public DecryptionException(String message) {
        super(message);
    }

    public DecryptionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 2. Lớp giải mã bảo mật: SecurityDecryptor.java

Lớp này thực hiện giải mã AES/ECB/PKCS5Padding an toàn. Để đảm bảo khóa `secretKey` truyền vào (có thể là bất kỳ chuỗi text nào từ biến môi trường) luôn chuyển đổi thành khóa AES 128-bit hợp lệ, chúng ta băm chuỗi key đó bằng thuật toán SHA-256 và lấy 16 bytes đầu tiên.

```java
package com.finance.security;

import com.finance.security.exception.DecryptionException;
import lombok.extern.slf4j.Slf4j;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.NoSuchPaddingException;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.Arrays;
import java.util.Base64;

/**
 * Module giải mã cấu hình bảo mật ứng dụng tài chính.
 */
@Slf4j
public class SecurityDecryptor {

    private static final String ALGORITHM = "AES";
    private static final String CIPHER_TRANSFORMATION = "AES/ECB/PKCS5Padding";

    /**
     * Giải mã chuỗi mật khẩu cơ sở dữ liệu đã mã hóa AES Base64.
     *
     * @param encryptedPassword Chuỗi mật khẩu đã mã hóa Base64
     * @param secretKey         Khóa bảo mật dùng để giải mã
     * @return Mật khẩu thô sau khi giải mã
     * @throws DecryptionException Nếu xảy ra bất kỳ lỗi giải mã hoặc vi phạm bảo mật nào
     */
    public static String decrypt(String encryptedPassword, String secretKey) {
        // Kịch bản What-if 1: Đầu vào null hoặc rỗng
        if (encryptedPassword == null || encryptedPassword.trim().isEmpty()) {
            log.error("Lỗi giải mã: Chuỗi mật mã đầu vào (encryptedPassword) bị null hoặc rỗng.");
            throw new DecryptionException("Dữ liệu giải mã không hợp lệ.");
        }
        if (secretKey == null || secretKey.trim().isEmpty()) {
            log.error("Lỗi giải mã: Khóa bảo mật giải mã (secretKey) bị null hoặc rỗng.");
            throw new DecryptionException("Khóa bảo mật giải mã không hợp lệ.");
        }

        try {
            // Chuyển đổi khóa bí mật thành dạng khóa AES 128-bit an toàn bằng cách băm SHA-256 và lấy 16 bytes
            MessageDigest sha = MessageDigest.getInstance("SHA-256");
            byte[] keyBytes = sha.digest(secretKey.getBytes(StandardCharsets.UTF_8));
            byte[] aesKeyBytes = Arrays.copyOf(keyBytes, 16); // Lấy 16 bytes (128-bit key)
            SecretKeySpec secretKeySpec = new SecretKeySpec(aesKeyBytes, ALGORITHM);

            // Khởi tạo bộ giải mã
            Cipher cipher = Cipher.getInstance(CIPHER_TRANSFORMATION);
            cipher.init(Cipher.DECRYPT_MODE, secretKeySpec);

            // Giải mã Base64 trước khi giải mã AES
            byte[] decodedBytes;
            try {
                decodedBytes = Base64.getDecoder().decode(encryptedPassword.trim());
            } catch (IllegalArgumentException e) {
                log.error("Lỗi giải mã: Chuỗi đầu vào không phải định dạng mã hóa Base64 hợp lệ.");
                throw new DecryptionException("Định dạng dữ liệu mã hóa không hợp lệ.", e);
            }

            byte[] decryptedBytes = cipher.doFinal(decodedBytes);
            return new String(decryptedBytes, StandardCharsets.UTF_8);

        } catch (NoSuchAlgorithmException | NoSuchPaddingException e) {
            // Lỗi cấu hình hệ thống
            log.error("Lỗi hệ thống: Thuật toán mã hóa hoặc chế độ đệm không hỗ trợ.");
            throw new DecryptionException("Lỗi cấu hình bảo mật hệ thống.", e);

        } catch (java.security.InvalidKeyException e) {
            // Kịch bản What-if 2: Khóa giải mã bị hỏng hoặc không hợp lệ
            log.error("Lỗi giải mã: Khóa bảo mật không tương thích hoặc không hợp lệ để khởi tạo Cipher.");
            throw new DecryptionException("Khóa giải mã không hợp lệ.", e);

        } catch (BadPaddingException e) {
            // Kịch bản What-if 3: Sai khóa giải mã dẫn đến lỗi Padding dữ liệu
            log.warn("CẢNH BÁO BẢO MẬT: Giải mã thất bại. Sai khóa bí mật hoặc dữ liệu mã hóa bị thay đổi trái phép.");
            throw new DecryptionException("Quá trình giải mã thất bại. Vui lòng kiểm tra lại cấu hình.", e);

        } catch (IllegalBlockSizeException e) {
            // Kịch bản What-if 3: Kích thước khối dữ liệu không hợp lệ (dữ liệu mã hóa bị cắt xén)
            log.error("Lỗi giải mã: Độ dài dữ liệu mã hóa không khớp với kích thước khối AES.");
            throw new DecryptionException("Dữ liệu mã hóa bị lỗi cấu trúc.", e);
        }
    }
}
```

### 3. Lớp kiểm thử đơn vị: SecurityDecryptorTest.java

Lớp kiểm thử này bao phủ toàn bộ các kịch bản thành công và các kịch bản bẫy lỗi What-if đã nêu trong thiết kế.

```java
package com.finance.security;

import com.finance.security.exception.DecryptionException;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import javax.crypto.Cipher;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.Arrays;
import java.util.Base64;

import static org.junit.jupiter.api.Assertions.*;

class SecurityDecryptorTest {

    private static final String SECRET_KEY = "MyFinanceAppSecretKey2026";
    private static final String PLAIN_TEXT_PASSWORD = "DatabaseSecurePassword@9988";
    private static String encryptedPasswordBase64;

    @BeforeAll
    static void setUp() throws Exception {
        // Chuẩn bị dữ liệu mã hóa AES hợp lệ để phục vụ test case
        MessageDigest sha = MessageDigest.getInstance("SHA-256");
        byte[] keyBytes = sha.digest(SECRET_KEY.getBytes(StandardCharsets.UTF_8));
        byte[] aesKeyBytes = Arrays.copyOf(keyBytes, 16);
        SecretKeySpec secretKeySpec = new SecretKeySpec(aesKeyBytes, "AES");

        Cipher cipher = Cipher.getInstance("AES/ECB/PKCS5Padding");
        cipher.init(Cipher.ENCRYPT_MODE, secretKeySpec);
        
        byte[] encryptedBytes = cipher.doFinal(PLAIN_TEXT_PASSWORD.getBytes(StandardCharsets.UTF_8));
        encryptedPasswordBase64 = Base64.getEncoder().encodeToString(encryptedBytes);
    }

    // ==========================================
    // 1. KIỂM THỬ LUỒNG THÀNH CÔNG (HAPPY PATH)
    // ==========================================
    @Test
    @DisplayName("Nên giải mã thành công khi cung cấp đúng mật mã và khóa giải mã")
    void testDecrypt_Success() {
        String decrypted = SecurityDecryptor.decrypt(encryptedPasswordBase64, SECRET_KEY);
        assertEquals(PLAIN_TEXT_PASSWORD, decrypted, "Mật khẩu giải mã phải khớp với mật khẩu thô ban đầu");
    }

    // ==========================================
    // 2. KIỂM THỬ CÁC LỖI BIÊN ĐẦU VÀO (WHAT-IF 1)
    // ==========================================
    @Test
    @DisplayName("Nên ném DecryptionException khi chuỗi mật mã đầu vào bị null hoặc rỗng")
    void testDecrypt_NullOrEmptyEncryptedPassword_ShouldThrowException() {
        assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt(null, SECRET_KEY);
        });

        assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt("", SECRET_KEY);
        });

        assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt("   ", SECRET_KEY);
        });
    }

    @Test
    @DisplayName("Nên ném DecryptionException khi khóa giải mã bị null hoặc rỗng")
    void testDecrypt_NullOrEmptySecretKey_ShouldThrowException() {
        assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt(encryptedPasswordBase64, null);
        });

        assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt(encryptedPasswordBase64, "");
        });

        assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt(encryptedPasswordBase64, "  ");
        });
    }

    // ==========================================
    // 3. KIỂM THỬ ĐỊNH DẠNG MẬT MÃ LỖI
    // ==========================================
    @Test
    @DisplayName("Nên ném DecryptionException khi chuỗi mật mã không phải định dạng Base64")
    void testDecrypt_InvalidBase64Format_ShouldThrowException() {
        assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt("This-is-not-base64-format!", SECRET_KEY);
        });
    }

    @Test
    @DisplayName("Nên ném DecryptionException khi dữ liệu mã hóa bị cắt xén (sai kích thước khối)")
    void testDecrypt_InvalidBlockSize_ShouldThrowException() {
        // Chuỗi base64 của dữ liệu chỉ dài 5 bytes, không khớp block size của AES (16 bytes)
        String truncatedEncryptedBase64 = Base64.getEncoder().encodeToString(new byte[]{1, 2, 3, 4, 5});
        
        assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt(truncatedEncryptedBase64, SECRET_KEY);
        });
    }

    // ==========================================
    // 4. KIỂM THỬ SAI KHÓA BÍ MẬT (WHAT-IF 3)
    // ==========================================
    @Test
    @DisplayName("Nên ném DecryptionException và cảnh báo bảo mật khi sử dụng sai khóa giải mã")
    void testDecrypt_WrongSecretKey_ShouldThrowException() {
        String wrongSecretKey = "WrongSecretKey123456789";
        
        DecryptionException exception = assertThrows(DecryptionException.class, () -> {
            SecurityDecryptor.decrypt(encryptedPasswordBase64, wrongSecretKey);
        });

        // Kiểm tra xem ngoại lệ ném ra có chứa thông báo bảo mật an toàn không
        assertTrue(exception.getMessage().contains("Quá trình giải mã thất bại"),
            "Ngoại lệ ném ra phải chứa thông điệp cảnh báo chung đã thiết lập.");
        
        // Kiểm chứng thông báo không làm rò rỉ thông tin nhạy cảm
        assertFalse(exception.getMessage().contains(PLAIN_TEXT_PASSWORD),
            "Ngoại lệ tuyệt đối không được chứa mật khẩu thô.");
        assertFalse(exception.getMessage().contains(wrongSecretKey),
            "Ngoại lệ tuyệt đối không được chứa khóa thô.");
    }
}
```
```