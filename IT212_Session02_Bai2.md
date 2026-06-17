# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

### 1. Nội dung Prompt sau khi tối ưu
"Hãy viết giúp tôi class Java có tên 'VNPayPaymentService' để thực hiện chức năng thanh toán trực tuyến. Lưu ý: Tuyệt đối không hardcode API Key hay các thông tin nhạy cảm. Bạn hãy sử dụng phương thức 'System.getenv()' để nạp giá trị 'HASH_SECRET' từ biến môi trường. Đồng thời, hãy thêm logic kiểm tra: nếu biến môi trường này là null hoặc rỗng, chương trình phải ném ra một ngoại lệ (Exception) phù hợp để ngăn chặn việc thực thi giao dịch không an toàn."

### 2. Minh chứng thực nghiệm với AI

```text
Prompt: Hãy viết giúp tôi class Java có tên 'VNPayPaymentService' để thực hiện chức năng thanh toán trực tuyến. Lưu ý: Tuyệt đối không hardcode API Key hay các thông tin nhạy cảm. Bạn hãy sử dụng phương thức 'System.getenv()' để nạp giá trị 'HASH_SECRET' từ biến môi trường. Đồng thời, hãy thêm logic kiểm tra: nếu biến môi trường này là null hoặc rỗng, chương trình phải ném ra một ngoại lệ (Exception) phù hợp để ngăn chặn việc thực thi giao dịch không an toàn.

AI: Đã nhận yêu cầu. Kính chào bạn, em hiểu rõ yêu cầu của bạn: Viết class VNPayPaymentService để hỗ trợ chức năng thanh toán trực tuyến với VNPay, không hardcode thông tin nhạy cảm, sử dụng System.getenv() để lấy HASH_SECRET, và bắt buộc kiểm tra nếu biến môi trường này null hoặc rỗng thì ném exception.

Dưới đây là class theo đúng yêu cầu bạn đưa ra:

public class VNPayPaymentService {

    private final String hashSecret;
    private final String vnpUrl;

    /**
     * Constructor khởi tạo service với cấu hình từ Environment Variables
     */
    public VNPayPaymentService() {
        this.hashSecret = System.getenv("HASH_SECRET");
        
        // Kiểm tra biến môi trường bắt buộc
        if (this.hashSecret == null || this.hashSecret.trim().isEmpty()) {
            throw new IllegalStateException("HASH_SECRET environment variable is not set or empty. " +
                    "Payment transactions cannot be processed safely.");
        }

        // URL sandbox/production nên cũng được cấu hình qua env (khuyến khích)
        this.vnpUrl = System.getenv("VNP_URL");
        if (this.vnpUrl == null || this.vnpUrl.trim().isEmpty()) {
            throw new IllegalStateException("VNP_URL environment variable is not set or empty.");
        }
    }

    /**
     * Hàm mẫu để khởi tạo giao dịch thanh toán
     */
    public String createPaymentUrl() {
        // Logic tạo URL thanh toán VNPay sẽ được triển khai ở đây
        return null;
    }

    public String getHashSecret() {
        return hashSecret;
    }

    public String getVnpUrl() {
        return vnpUrl;
    }
}

Hướng dẫn sử dụng:
Bạn nên set biến môi trường trước khi chạy ứng dụng:
HASH_SECRET=...giá_trị_bí_mật...
VNP_URL=[https://sandbox.vnpayment.vn/paymentv2/vpcpay.html](https://sandbox.vnpayment.vn/paymentv2/vpcpay.html)
Em đã tuân thủ nghiêm ngặt yêu cầu: không hardcode bất kỳ key nào và kiểm tra exception khi thiếu biến môi trường.