### 1. Pattern Lặp Lại / Đang Nổi
*   **Edge AI & Small-Model Crossover (x133):** Các mô hình open-weight nhỏ gọn (dưới 40B, thậm chí dưới 100M tham số như Superintelligence-1 hay Qwen3) đang bắt kịp năng lực frontier với tốc độ chóng mặt (khoảng 11 tháng). Đồng thời, cộng đồng đang tối ưu hóa phần cứng cục bộ (Apple Neural Engine, FP8 trên Apple Silicon, GPU JSON parsing). Xu hướng này dịch chuyển trọng tâm tính toán từ cloud đắt đỏ xuống edge computing và thiết bị cá nhân.
*   **Agentic Infrastructure & Control Hardening (x131, x49):** Khi AI agents bước vào thực tế, các bài toán không còn là "làm sao để model thông minh hơn" mà là "làm thế nào để kìm cương nó". Từ các hệ thống sandboxing cấp OS (`sandbox-exec`, `bubblewrap`), cơ chế kiểm tra bảo mật (`garak`, `OpenHack`), đến việc xử lý hiện tượng "evil attractor states" hay "lo âu guardrails" của mô hình, hạ tầng đang được thiết kế xoay quanh *kiểm soát rủi ro* thay vì chỉ tối ưu throughput.
*   **Capital Structural Dependency & Winner-Take-All (x106):** Dòng vốn VC toàn cầu và khu vực (SEA) đang siết lại (-35% số thương vụ nhưng dồn vào số ít). Tư duy "mua trọn gói cả stack" bị từ chối; thay vào đó, áp lực unit economics cực đoan từ các mô hình giá rẻ (như DeepSeek) đang buộc các công ty phải chứng minh mô hình kinh doanh bền vững thay vì đốt tiền mở rộng bề nổi.

---

### 2. Cái Gì Dịch Chuyển So Với Mạch Trước?
*   **Từ "Scale-at-all-costs" sang "Inference Engineering & Zero-Click Reality":** Nếu các mạch trước ám ảnh với việcScaling Law và mua API LLM đắt đỏ để làm wrapper, thì mạch tuần này ghi nhận bước ngoặt kỹ thuật: tối ưu hóa prefill-only models, dùng bộ giải thuật toán chính xác (mixed-integer solver) thay vì để LLM tự mò mẫm, và đối mặt với thực tế khách hàng không qua website truyền thống mà qua zero-click AI search. 
*   Cuộc chơi không còn nằm ở prompt engineering nữa, mà nằm ở việc cấu trúc lại hạ tầng dữ liệu và chi phí inference đến từng cent.

---

### 3. Bet / Quỹ / Founder Đáng Đào Sâu
*   **DeepSeek & Nhóm phát triển hệ thống lưu trữ phân tán (3FS / Inference Engineering):** 
    *   *Lý do:* DeepSeek không chỉ thắng bằng thuật toán mà đang định nghĩa lại toàn bộ cấu trúc chi phí hạ tầng (unit economics) của ngành AI, ép các đại gia như Anthropic phải bộc lộ áp lực cấu trúc. Việc họ mở mã nguồn các thành phần như 3FS (hệ thống tệp phân tán tối ưu cho KVCache) cho thấy họ đang xây dựng một "moat" về hạ tầng hạ nguồn mà các startup có thể tận dụng để thoát khỏi sự kìm kẹp của các nhà cung cấp đám mây độc quyền.

---

### 4. Góc Nhìn Của Bạn Nên Cập Nhật Ở Đâu
*   **Giả định sai lầm cần bỏ:** Bạn vẫn nghĩ rằng moat của startup AI nằm ở "prompt thông minh" hoặc "quyền truy cập API độc quyền"? Thực tế là các mô hình nhỏ open-weight đang đuổi kịp frontier sau chưa đầy một năm, biến mọi API wrapper thành một thứ hàng hóa không có giá trị phòng thủ. 
*   **Cập nhật mới:** Moats thực sự trong giai đoạn tới không nằm ở việc bạn dùng mô hình nào, mà nằm ở năng lực **kiểm soát tuân thủ (compliance/guardrails)**, **tối ưu hạ tầng cục bộ (edge/local execution)**, và **giải quyết điểm đau phân phối ngách** mà các AI search hay zero-click ecosystem không chạm tới được.
