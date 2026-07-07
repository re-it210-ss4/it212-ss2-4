# BÀI 4: Phân tích & Lựa chọn – Liêm chính học thuật và Kiểm chứng đầu ra

## 1. Đáp án lựa chọn: Phương án B

## 2. Phân tích lý do lựa chọn

Phương án B thể hiện đúng trách nhiệm học thuật của người học và vai trò **"kiểm duyệt viên" (AI Reviewer)** khi sử dụng AI trong lập trình. AI chỉ là công cụ hỗ trợ sinh ý tưởng và mã nguồn, người lập trình vẫn phải chịu trách nhiệm kiểm tra, đánh giá tính đúng đắn và mức độ phù hợp của kết quả trước khi đưa vào sử dụng hoặc nộp bài.

Trong bài toán tính toán tiền lãi tiết kiệm, việc sử dụng kiểu dữ liệu `double` có thể gây ra sai số do cơ chế biểu diễn số thực bằng hệ nhị phân. Một số giá trị thập phân như `0.1` hoặc `0.2` không thể biểu diễn chính xác bằng kiểu dấu phẩy động, dẫn đến các sai số làm tròn nhỏ. Khi thực hiện phép tính lãi kép qua nhiều tháng hoặc nhiều năm, các sai số này có thể tích lũy và làm sai lệch kết quả cuối cùng.

Vì vậy, một người học có trách nhiệm cần:

* Không tin tưởng hoàn toàn vào mã nguồn do AI sinh ra.
* Tự tra cứu tài liệu chính thức của Java để xác nhận giải pháp phù hợp, chẳng hạn sử dụng lớp `BigDecimal` cho các phép tính tài chính cần độ chính xác cao.
* Thiết kế lại prompt để yêu cầu AI sinh mã nguồn sử dụng `BigDecimal`, kết hợp với `RoundingMode` nhằm kiểm soát quy tắc làm tròn số.
* Tự viết các trường hợp kiểm thử, đặc biệt là các giá trị biên như số tiền rất lớn, lãi suất rất nhỏ hoặc thời gian gửi rất dài để xác minh độ chính xác của chương trình.
* Đánh giá kết quả của AI dựa trên tiêu chuẩn kỹ thuật thực tế thay vì chỉ dựa vào việc chương trình có vượt qua các bộ kiểm thử đơn giản hay không.

Cách tiếp cận này vừa đảm bảo tính chính xác về mặt kỹ thuật, vừa thể hiện tinh thần liêm chính học thuật: sử dụng AI như một công cụ hỗ trợ nhưng vẫn giữ vai trò chủ động trong việc kiểm chứng kiến thức và sản phẩm của mình.

---

## 3. Phân tích nhược điểm của phương án A

Phương án A là cách tiếp cận thiếu trách nhiệm khi sử dụng AI.

Mặc dù đoạn mã sử dụng `double` có thể vượt qua một số bộ kiểm thử đơn giản của hệ thống chấm điểm tự động, điều đó không chứng minh rằng giải pháp là đúng trong mọi trường hợp thực tế. Việc sao chép hoàn toàn kết quả do AI tạo ra mà không kiểm tra nguồn gốc, giới hạn của công nghệ hoặc độ chính xác của thuật toán là hành vi không phù hợp với tinh thần học tập và kiểm chứng khoa học.

Trong các hệ thống tài chính thực tế, sai số tích lũy từ kiểu `double` có thể gây ra chênh lệch về giá trị tiền tệ, dẫn đến những hậu quả nghiêm trọng. Vì vậy, việc chỉ dựa vào xác nhận của AI hoặc kết quả của một vài test đơn giản là không đủ.

---

## 4. Phân tích nhược điểm của phương án C

Phương án C cũng không phải là giải pháp đúng.

Việc thay đổi kiểu dữ liệu từ `double` sang `float` không giải quyết được vấn đề sai số dấu phẩy động. Thực tế, `float` có độ chính xác thấp hơn `double` do sử dụng ít bit hơn để lưu trữ giá trị, nên nguy cơ sai số còn cao hơn.

Lựa chọn này thể hiện việc tối ưu sai mục tiêu: tiết kiệm một lượng bộ nhớ rất nhỏ nhưng đánh đổi độ chính xác của phép tính tài chính. Ngoài ra, việc không kiểm tra tài liệu kỹ thuật hoặc không đánh giá lại mã nguồn do AI tạo ra cũng đi ngược với trách nhiệm của người học khi sử dụng AI.

---

## 5. Kết luận

Phương án B là lựa chọn đúng nhất vì thể hiện tư duy sử dụng AI có trách nhiệm. Người học không chỉ nhận kết quả từ AI mà còn đóng vai trò kiểm tra, xác thực và cải tiến giải pháp dựa trên kiến thức chuyên môn và các tài liệu chính thống.

Trong phát triển phần mềm thực tế, đặc biệt với các hệ thống liên quan đến tài chính, độ chính xác và khả năng kiểm chứng của mã nguồn luôn quan trọng hơn việc chỉ đạt được kết quả đúng trên một số trường hợp kiểm thử đơn giản.
