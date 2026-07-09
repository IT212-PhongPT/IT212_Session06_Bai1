# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Phân tích bối cảnh và lý do cần thiết kế prompt đa chiều

### Phân tích bối cảnh:
Giỏ hàng (Shopping Cart) trong các hệ thống thương mại điện tử là một tính năng có tần suất thao tác I/O vô cùng lớn. Mỗi hành động của người dùng như thêm sản phẩm, cập nhật số lượng, hay xóa mặt hàng đều yêu cầu cập nhật lưu trữ ngay lập tức. Nếu ghi trực tiếp và đồng bộ xuống cơ sở dữ liệu quan hệ (SQL) truyền thống, lượng kết nối (Connection Pool) và I/O đĩa cứng sẽ nhanh chóng bị quá tải, kéo theo toàn bộ hệ thống bị chậm hoặc sập do nghẽn cổ chai. 

### Lý do cần thiết kế prompt đa chiều:
Để giải quyết triệt để bài toán kiến trúc này, lập trình viên không thể chỉ hỏi AI một cách đơn giản như "Cách dùng Redis làm giỏ hàng". Thay vào đó, cần thiết kế prompt đa chiều vì:
* **Hiểu rõ sự đánh đổi (Trade-offs):** Không có công nghệ nào là hoàn hảo. Việc so sánh nhiều phương án giúp chúng ta thấy rõ ưu điểm về tốc độ của Redis đối lập với tính tin cậy tuyệt đối của SQL DB hoặc tính phân tán của Client Cookie.
* **Chuẩn bị cho rủi ro (What-if Scenario):** Hệ thống in-memory như Redis rất dễ mất dữ liệu khi mất điện hoặc crash. Thiết kế cơ chế phòng vệ (fallback) và bền vững hóa dữ liệu (persistence) là điều kiện bắt buộc để bảo vệ trải nghiệm của khách hàng trên môi trường Production.
* **Cung cấp mã nguồn thực tế:** Giúp nhanh chóng hiện thực hóa kiến trúc lý thuyết thành code cấu hình chuẩn xác, tránh lỗi kết nối.

---

## 2. Nội dung Prompt tối ưu thiết kế (5 thành phần)

```text
Hãy đóng vai trò là một Kiến trúc sư Hệ thống (System Architect) dày dặn kinh nghiệm. Nhiệm vụ của bạn là tư vấn thiết kế và triển khai giải pháp lưu trữ tối ưu cho tính năng Giỏ hàng tạm thời (Shopping Cart) của ứng dụng thương mại điện tử SpeedyCart nhằm tránh nghẽn I/O và đảm bảo trải nghiệm khách hàng mượt mà.

Yêu cầu thực hiện:
1. **Multiple Options (Nhiều phương án):** Đề xuất ít nhất 3 phương án công nghệ lưu trữ dữ liệu giỏ hàng tạm thời (bao gồm: SQL Database truyền thống, In-memory Redis Cache, và Client-side Session/Cookie).
2. **Trade-offs (So sánh đánh giá):** Lập bảng so sánh chi tiết giữa các phương án trên dựa theo các tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/mất mát dữ liệu, và Độ phức tạp triển khai.
3. **Phân tích giả định (What-if Scenario):** Giải quyết kịch bản rủi ro: "Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị sập (crash) hoặc mất điện? Làm thế nào để đảm bảo giỏ hàng của khách hàng không bị biến mất hoàn toàn?" Hãy giải thích cách cấu hình cơ chế bền vững hóa dữ liệu của Redis (RDB và AOF) kết hợp với chiến lược Fallback ghi tạm xuống SQL DB.
4. **Mã nguồn (Implementation):** Cung cấp mã nguồn cấu hình Java Spring Boot hoàn chỉnh sử dụng `RedisTemplate` để kết nối và thao tác với Redis an toàn. Chú thích rõ ràng bằng tiếng Việt ở các dòng code quan trọng.
```

---

## 3. Minh chứng chạy thực tế - Phản hồi từ AI

### Phản hồi từ AI:

> ### 1. Đề xuất 3 Phương án Công nghệ (Multiple Options)
> * **Phương án 1: Lưu trữ tại SQL Database truyền thống (MySQL/PostgreSQL):** Mọi thay đổi giỏ hàng đều được lưu trực tiếp vào các bảng `cart` và `cart_item` trong DB thông qua ORM (như Hibernate/JPA).
> * **Phương án 2: Sử dụng In-memory Redis Cache (Key-Value Store):** Giỏ hàng được lưu trữ dưới dạng Hash hoặc JSON trong bộ nhớ RAM của Redis, liên kết với người dùng qua `userId` hoặc `cartId`.
> * **Phương án 3: Lưu trữ tại Client-side Session/Cookie (Local Storage):** Toàn bộ dữ liệu giỏ hàng được mã hóa và lưu trực tiếp trên trình duyệt của người dùng thông qua Cookie hoặc LocalStorage/SessionStorage.

---

### 2. Bảng so sánh và Đánh giá (Trade-offs)

| Tiêu chí | Phương án 1: SQL Database | Phương án 2: Redis Cache | Phương án 3: Client Cookie/Session |
| :--- | :--- | :--- | :--- |
| **Tốc độ đọc/ghi** | **Chậm**: Do phải ghi xuống đĩa cứng vật lý và thực hiện các câu lệnh kiểm tra ràng buộc toàn vẹn. | **Cực nhanh**: Đọc ghi trên bộ nhớ RAM với độ trễ chỉ vài mili-giây (< 2ms). | **Nhanh**: Không tốn tài nguyên máy chủ để lưu trữ, đọc ghi trực tiếp trên trình duyệt. |
| **Tính đồng nhất** | **Tuyệt đối**: Tuân thủ chuẩn ACID, dữ liệu giỏ hàng luôn khớp với kho hàng thực tế. | **Nhất quán sau (Eventual)**: Đồng bộ không đồng bộ từ RAM xuống đĩa hoặc DB sau. | **Kém**: Khách hàng đổi thiết bị (từ điện thoại sang máy tính) sẽ bị mất thông tin giỏ hàng. |
| **Khả năng chịu lỗi** | **Rất cao**: Dữ liệu được ghi bền vững, có cơ chế Transaction và Replication backup. | **Trung bình**: Dễ mất dữ liệu nếu RAM bị xóa sạch khi mất điện (nếu không bật Persistence). | **Thấp**: Người dùng xóa cache trình duyệt là giỏ hàng biến mất hoàn toàn. Bị giới hạn dung lượng 4KB. |
| **Độ phức tạp** | **Thấp**: Sử dụng lại hệ thống DB sẵn có của dự án. | **Trung bình**: Cần cài đặt cụm Redis và viết code xử lý đồng bộ bất đồng bộ. | **Trung bình**: Cần viết code JS quản lý Cookie ở Client và đồng bộ lên Server khi Checkout. |

---

### 3. Phân tích kịch bản giả định (What-if Scenario) và Giải pháp Khắc phục

#### Khi cụm máy chủ Redis đột ngột bị sập (Crash) hoặc mất điện:
* **Hậu quả:** Toàn bộ dữ liệu giỏ hàng lưu trên RAM của Redis sẽ biến mất hoàn toàn nếu không cấu hình cơ chế phòng vệ.

#### Giải pháp khắc phục 2 lớp (Two-Layer Defense Strategy):

##### Lớp 1: Cấu hình cơ chế Persistence của Redis (RDB + AOF)
Chúng ta kết hợp cả hai cơ chế sao lưu dữ liệu của Redis trong file cấu hình `redis.conf`:
1. **RDB (Redis Database Backup):** Tạo ảnh chụp nhanh (snapshot) của dữ liệu tại các thời điểm cụ thể (ví dụ: mỗi 60 giây nếu có ít nhất 10.000 thay đổi). Giúp khôi phục nhanh chóng khi khởi động lại.
2. **AOF (Append Only File):** Ghi lại mọi câu lệnh ghi vào một file log theo thời gian thực (cấu hình `appendfsync everysec` - ghi xuống đĩa mỗi giây). Đảm bảo nếu sập nguồn, dữ liệu tối đa chỉ bị mất trong vòng 1 giây cuối cùng.

##### Lớp 2: Chiến lược Fallback & Write-Behind xuống SQL Database
* **Cơ chế hoạt động:** 
  - Khi người dùng thao tác, Spring Boot ghi dữ liệu vào Redis trước. Đồng thời, đẩy một thông điệp (event) "Cập nhật giỏ hàng" vào hàng đợi Message Queue (như RabbitMQ).
  - Một Service chạy ngầm (Worker) sẽ tiêu thụ các event này để ghi dữ liệu giỏ hàng xuống SQL Database một cách bất đồng bộ (Write-Behind Pattern).
  - **Khi Redis bị sập (Fallback):** Ứng dụng Spring Boot bắt ngoại lệ kết nối Redis và tự động chuyển hướng (fallback) đọc/ghi trực tiếp xuống SQL Database để duy trì hoạt động của trang web (tuy tốc độ có chậm hơn nhưng không làm sập chức năng mua hàng). Khi Redis hoạt động lại, hệ thống sẽ tự động đồng bộ ngược lại từ SQL lên Redis.

---

### 4. Mã nguồn cấu hình Java Spring Boot với RedisTemplate

Dưới đây là mã nguồn cấu hình lớp `RedisConfig` để kết nối và quản lý Serialization an toàn cho Redis:

```java
package com.example.speedycart.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    /**
     * Cấu hình RedisTemplate để thực hiện các thao tác đọc ghi dữ liệu trên Redis.
     * Sử dụng GenericJackson2JsonRedisSerializer để tự động chuyển đổi đối tượng Java
     * sang chuỗi JSON khi lưu vào Redis và ngược lại.
     */
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        
        // Thiết lập Connection Factory (kết nối vật lý đến Redis Server)
        template.setConnectionFactory(connectionFactory);

        // 1. Cấu hình Key Serializer: Sử dụng String để Key dễ đọc trên Redis Desktop Manager
        StringRedisSerializer stringSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);

        // 2. Cấu hình Value Serializer: Sử dụng Jackson JSON serializer để lưu đối tượng phức tạp
        GenericJackson2JsonRedisSerializer jsonSerializer = new GenericJackson2JsonRedisSerializer();
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        // Kích hoạt các thiết lập cấu hình
        template.afterPropertiesSet();
        
        return template;
    }
}
```
