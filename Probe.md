## 1. Mẫu cấu hình YAML chuẩn
Bạn thêm đoạn này vào phần spec.containers của Deployment:
```yaml
spec:
  containers:
  - name: api-test
    image: abc.com/...
    ports:
    - containerPort: 8080
    
    # 1. STARTUP PROBE: Bảo vệ ứng dụng lúc mới bật (chỉ chạy 1 lần lúc đầu)
    startupProbe:
      httpGet:
        path: /actuator/health # Đường dẫn check health của app
        port: 8080
      failureThreshold: 30     # Thử tối đa 30 lần
      periodSeconds: 10        # Mỗi lần cách nhau 10 giây
      # Tổng cộng: Cho phép app khởi động tối đa 300 giây (5 phút)

    # 2. LIVENESS PROBE: Kiểm tra app có bị treo (deadlock) không
    livenessProbe:
      httpGet:
        path: /actuator/health
        port: 8080
      initialDelaySeconds: 10  # Đợi 10s SAU KHI startupProbe thành công
      periodSeconds: 20        # Kiểm tra định kỳ mỗi 20s
      failureThreshold: 3      # Nếu lỗi 3 lần liên tiếp -> RESTART container

    # 3. READINESS PROBE: Kiểm tra app đã sẵn sàng nhận traffic chưa
    readinessProbe:
      httpGet:
        path: /actuator/health
        port: 8080
      initialDelaySeconds: 5   # Đợi 5s SAU KHI startupProbe thành công
      periodSeconds: 10        # Kiểm tra mỗi 10s
      successThreshold: 1      # Chỉ cần 1 lần thành công là cho nhận traffic
```
## 2. Giải thích chi tiết các thông số

| Thông số            | Ý nghĩa                                                                                         | Lời khuyên                                                                                       |
|---------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| initialDelaySeconds | Thời gian chờ trước khi bắt đầu thực hiện lần check đầu tiên.                                   | Với Startup Probe nên để thấp (0-5s). Với Liveness/Readiness nên để vừa phải để app kịp ổn định. |
| periodSeconds       | Khoảng thời gian giữa các lần kiểm tra.                                                         | Đừng để quá ngắn (gây tải cho app) hoặc quá dài (phát hiện lỗi chậm). Thường là 10-20s.          |
| timeoutSeconds      | Thời gian chờ phản hồi từ app. Nếu quá mốc này coi như fail.                                    | Mặc định là 1s. Nếu app phản hồi chậm, nên tăng lên 2-3s.                                        |
| failureThreshold    | Số lần thất bại liên tiếp trước khi quyết định thực hiện hành động (Restart hoặc Ngắt traffic). | Thường để là 3 lần để tránh việc mạng bị lag nhất thời gây restart nhầm.                         |

## 3. Cách chọn path (đường dẫn) check health sao cho hiệu quả nhất
### Mức độ Cơ bản: Check "Liveness" (Sự sống)
Ở mức này, bạn chỉ cần kiểm tra xem Web Server (Tomcat/Netty) có đang phản hồi hay không.

Path: /actuator/health/liveness

Đặc điểm: Chỉ trả về UP nếu ứng dụng đã khởi động xong. Nó không kiểm tra các kết nối bên ngoài như Database hay Redis.

Dùng cho: livenessProbe.

Lý do: Nếu Database bị chậm 1 chút mà bạn dùng probe check DB cho Liveness, K8s sẽ restart App liên tục, làm tình hình tệ hơn (vòng lặp restart).

### Mức độ Nâng cao: Check "Readiness" (Sự sẵn sàng)
Ở mức này, bạn cần đảm bảo ứng dụng có thể xử lý nghiệp vụ (ví dụ: xuất hóa đơn, gọi API thuế).

Path: /actuator/health/readiness

Đặc điểm: Kiểm tra các thành phần thiết yếu:

Kết nối Database (còn sống không?)

Kết nối Redis/Message Queue.

Dung lượng đĩa còn trống không?

Dùng cho: readinessProbe.

Lý do: Nếu Database sập, Pod này sẽ tự báo là "Không sẵn sàng". K8s sẽ ngừng gửi traffic từ khách hàng vào đây, tránh việc khách hàng nhận lỗi 500.
### Tổng kết chiến lược
| Loại Probe | Đường dẫn nên dùng         | Tại sao?                                                                                             |
|------------|----------------------------|------------------------------------------------------------------------------------------------------|
| Startup    | /actuator/health/liveness  | Để K8s biết app đã thoát khỏi trạng thái ""khởi động"" và sẵn sàng cho các probe khác.               |
| Liveness   | /actuator/health/liveness  | Chỉ check app có bị treo (deadlock) không. Né check Database ở đây để tránh restart nhầm khi DB lag. |
| Readiness  | /actuator/health/readiness | Check kỹ Database/Redis. Nếu DB lỗi; chỉ ngắt traffic khách hàng; giữ Pod sống để đợi DB hồi phục.   |

