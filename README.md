# Humanizer tiếng Việt

Skill cho agent (Claude Code, Codex, Cursor...) viết lại văn bản tiếng Việt nghe như AI để nó đọc như người viết, không đổi nội dung. Chuyển thể từ [blader/humanizer](https://github.com/blader/humanizer) 5.0.0 (bản gốc chỉ hỗ trợ tiếng Anh).

**Trước:**
> Chúng tôi vô cùng hào hứng thông báo: tính năng soạn thảo chung chính thức ra mắt! 🚀 Trong nhiều tháng, chính đội ngũ của chúng tôi cũng chìm trong những tệp tên bao_cao_final_v7.docx — và chúng tôi biết phải có cách tốt hơn. Giờ đây, hai người có thể chỉnh sửa cùng một tài liệu một cách đồng thời, mọi thay đổi được hiển thị theo thời gian thực. Đây không chỉ là một tính năng, mà là cả một cách cộng tác hoàn toàn mới. Bên cạnh đó, bình luận luôn được gắn với đúng câu mà nó nhắc tới. Và điều tuyệt vời nhất? Tính năng có sẵn từ hôm nay trên mọi gói, hoàn toàn miễn phí. Hãy ngẫm mà xem.

**Sau:**
> Từ hôm nay đã có soạn thảo chung. Mấy tháng liền, đội chúng tôi gửi qua gửi lại những tệp tên bao_cao_final_v7.docx và phát ngán. Giờ hai người sửa được cùng một tài liệu và thấy thay đổi của nhau ngay khi gõ. Bình luận bám đúng câu nó nhắc tới. Tính năng miễn phí trên mọi gói.

Skill chỉ biên tập cho người đọc. Nó không nhằm qua mặt công cụ phát hiện AI.

## Cài đặt

Tải repo này vào thư mục skill của agent với tên `humanizer-vi`, ví dụ với Claude Code:

```sh
git clone https://github.com/frzzyone/humanizer-vi.git ~/.claude/skills/humanizer-vi
```

## Cách dùng

```
/humanizer-vi
[dán văn bản]
```

Hoặc: "Dùng humanizer-vi sửa tệp bai-viet.md". Đưa kèm một đoạn văn của chính bạn để skill bắt chước giọng.

Mặc định skill chỉ trả về bản đã sửa. Muốn xem giải thích thì nói "cho xem các chỗ sửa"; muốn nhận xét mà không sửa thì nói "chỉ nhận xét".

## 25 mẫu

| Nhóm | Mẫu |
|---|---|
| A. Dàn dựng thay vì nói thẳng | 1 Không phải X mà là Y · 2 Câu chốt một dòng · 3 Câu nghe có vẻ sâu sắc · 4 Màn dạo đầu · 5 Cãi với người không tồn tại |
| B. Nhịp theo khuôn | 6 Bộ ba gượng ép và khoảng giả · 7 Từ nối lặp lại và đổi tên gọi liên tục · 8 Gạch ngang · 9 Rào đón chồng chất · 10 "Một cách", "một sự", "việc" và "rằng" · 11 Bị động, "cho phép" và chuỗi "của" kiểu dịch |
| C. Thổi phồng và mượn uy tín | 12 Từ AI dùng quá nhiều · 13 Phóng đại ý nghĩa · 14 Liên hệ mơ hồ · 15 Mệnh đề đuôi khoe chiều sâu · 16 Giọng quảng cáo · 17 Mượn uy tín · 18 Né "là" và "có" |
| D. Định dạng theo khuôn | 19 In đậm trang trí · 20 Tiêu đề trang trí |
| E. Đồ thừa | 21 Đồ thừa của chatbot · 22 Giới hạn hiểu biết, đoán mò và rào nguồn lặp lại · 23 Tiêu đề lặp ở câu đầu · 24 Viết về văn bản |
| F. Sai người đọc | 25 Giải thích lại điều người đọc đã biết |

## Khác với bản gốc

- Bỏ mẫu gạch nối tính từ ghép và mẫu dấu ngoặc kép cong (không áp dụng cho tiếng Việt).
- Mẫu 10 và 11 viết lại cho dấu vết dịch từ tiếng Anh: "một cách", danh từ hóa bằng "việc"/"sự", "rằng" thừa, bị động với "bởi", "tính năng X cho phép người dùng...". Lược chủ ngữ không bị coi là lỗi.
- Mẫu 6 thêm khoảng giả "từ X đến Y". Mẫu 7 thêm chuỗi từ nối "Bên cạnh đó... Ngoài ra... Hơn nữa" và lỗi đổi tên gọi liên tục.
- Gạch ngang là dấu hiệu yếu như bản 5.0; luôn giữ cho lời thoại, khoảng số và cặp tên riêng.
- Mục "Những gì phải giữ" thêm quy tắc riêng cho tiếng Việt: không đổi "không" thành "chưa", "tùy thuộc" thành "sau khi", hay "lũy kế" thành "từ đầu năm".
- Mẫu 22 xử lý lời rào "thông cáo không nêu..." lặp lại ở mọi đoạn trong tin bài.
- Giữ nguyên xưng hô, từ địa phương, trợ từ cuối câu và các từ nhỏ mang nghĩa như "vẫn", "chỉ", "mới".
- Danh sách từ và ví dụ là chuyển thể, chưa có nghiên cứu đối chứng trên tiếng Việt. Góp ý từ người đọc bản ngữ rất được hoan nghênh.

## Ghi công

Cấu trúc và phần lớn các mẫu đến từ [blader/humanizer](https://github.com/blader/humanizer). Từ bản 2.1.0, một số ý về văn dịch, khoảng giả, đổi tên gọi và giọng mạng xã hội học từ [longhang2004/vietnamese-humanizer](https://github.com/longhang2004/vietnamese-humanizer) (MIT), viết lại bằng lời và ví dụ riêng.

## Giấy phép

MIT. Xem [LICENSE](LICENSE).
