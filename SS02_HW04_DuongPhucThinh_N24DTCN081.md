# BÀI 4: Phân tích & Lựa chọn – Liêm chính học thuật và Kiểm chứng đầu ra

## Đáp án lựa chọn: B

Phương án B thể hiện đúng nhất trách nhiệm học thuật và năng lực **“kiểm duyệt viên” đối với đầu ra của AI**. Người học không sao chép và tin tưởng tuyệt đối vào mã nguồn do AI tạo ra mà chủ động nhận diện rủi ro kỹ thuật, tra cứu tài liệu chính thức, yêu cầu AI cải tiến giải pháp và tự kiểm thử lại kết quả trước khi nộp bài.

## 1. Lý do lựa chọn phương án B

Trước hết, người học đã nhận ra rằng việc sử dụng `double` trong bài toán tài chính có thể gây sai số biểu diễn và làm tròn. Trong Java, `float` và `double` là các kiểu số thực dấu phẩy động theo mô hình IEEE 754, vì vậy không phải mọi giá trị thập phân đều có thể được biểu diễn chính xác theo dạng nhị phân. Với bài toán tính lãi qua nhiều chu kỳ, sai số nhỏ có thể tiếp tục ảnh hưởng đến các phép tính sau.

Tiếp theo, phương án B thể hiện trách nhiệm của người học khi **tự tra cứu tài liệu Java chính thức** thay vì chỉ dựa vào khẳng định của AI. Lớp `BigDecimal` cung cấp các phép toán số thập phân với độ chính xác tùy ý và khả năng kiểm soát hành vi làm tròn; tài liệu Java chính thức cũng mô tả `BigDecimal` là phù hợp cho các phép tính tiền tệ và các trường hợp tương tự.

Việc yêu cầu AI sử dụng `BigDecimal` kết hợp với `RoundingMode` cũng thể hiện một prompt có mục tiêu kỹ thuật rõ ràng. `RoundingMode` là API chính thức của Java dùng để xác định chính sách làm tròn khi phép toán phải loại bỏ một phần độ chính xác.

Quan trọng hơn, phương án B không dừng lại ở việc yêu cầu AI sửa code. Người học còn tự viết hàm `main` để kiểm thử với các trường hợp như số tiền lớn, lãi suất nhỏ và thời gian gửi dài. Đây là bước **Verify** cần thiết để đối chiếu đầu ra của AI với yêu cầu thực tế, phát hiện sai số hoặc trường hợp biên trước khi nộp bài.

Về mặt liêm chính học thuật, người học vẫn chịu trách nhiệm đối với sản phẩm cuối cùng. AI chỉ đóng vai trò công cụ hỗ trợ; người học phải hiểu giải pháp, kiểm tra tài liệu, kiểm thử kết quả và có khả năng giải thích tại sao mã nguồn được lựa chọn.

## 2. Nhược điểm và hành vi chưa phù hợp của phương án A

Phương án A chưa phù hợp vì sinh viên **sao chép nguyên văn mã nguồn AI mà không kiểm chứng độc lập**. Việc hệ thống kiểm thử với một số dữ liệu đơn giản cho kết quả đúng không chứng minh rằng thuật toán an toàn cho mọi trường hợp, đặc biệt với dữ liệu tài chính, số tiền lớn hoặc số chu kỳ dài.

Ngoài ra, việc tin vào câu trả lời chỉ vì “AI đã khẳng định mã nguồn hoạt động chính xác” thể hiện sự phụ thuộc thụ động vào AI. AI có thể đưa ra giải pháp chưa phù hợp với nghiệp vụ, bỏ sót trường hợp biên hoặc tạo câu trả lời nghe hợp lý nhưng chưa được kiểm chứng. Người học vẫn phải chịu trách nhiệm về tính đúng đắn của bài nộp.

Về khía cạnh liêm chính học thuật, hành vi sao chép mà không đọc hiểu, không kiểm tra và không thể giải thích giải pháp làm suy giảm vai trò chủ động của người học. Tùy theo quy định của môn học hoặc cơ sở đào tạo, việc nộp nguyên văn nội dung AI mà không tuân thủ quy định khai báo và sử dụng AI còn có thể vi phạm quy tắc học thuật.

## 3. Nhược điểm và hành vi chưa phù hợp của phương án C

Phương án C là lựa chọn kém nhất về mặt kỹ thuật vì thay `double` bằng `float` không giải quyết bản chất của vấn đề. Cả `float` và `double` đều là kiểu số thực dấu phẩy động; `float` có độ chính xác thấp hơn `double`, nên việc chuyển sang `float` chỉ để tiết kiệm bộ nhớ có thể làm nguy cơ sai số trở nên nghiêm trọng hơn trong tính toán tài chính.

Phương án này cũng thể hiện thái độ thiếu trách nhiệm khi cho rằng “chỉ là bài tập trên lớp nên không cần tra cứu”. Mục tiêu của bài học không chỉ là tạo ra code có thể chạy mà còn là hình thành khả năng đánh giá đầu ra AI, kiểm chứng thông tin và lựa chọn giải pháp đúng với tiêu chuẩn kỹ thuật thực tế.

## Kết luận

**Phương án B là lựa chọn đúng nhất** vì thể hiện đầy đủ quy trình làm việc có trách nhiệm với AI:

**Nhận diện rủi ro → Tra cứu nguồn chính thức → Thiết kế prompt cải tiến → Yêu cầu giải pháp phù hợp → Tự kiểm thử trường hợp biên → Xác minh trước khi nộp.**

Đây chính là sự dịch chuyển vai trò của người học từ người **sao chép đầu ra AI** thành người **đánh giá, kiểm chứng và chịu trách nhiệm đối với sản phẩm cuối cùng**. Cách làm này vừa bảo đảm liêm chính học thuật, vừa đáp ứng tiêu chuẩn kỹ thuật thực tế của phần mềm liên quan đến tính toán tiền tệ.
