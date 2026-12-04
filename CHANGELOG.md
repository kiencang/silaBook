# Changelog

Tất cả những thay đổi đáng chú ý của dự án silaBook sẽ được ghi lại trong file này.

Định dạng dựa trên [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
và dự án này tuân thủ [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.147]- 2026-12-04
### Fixed
- Cập nhật SI dịch khoa học, đảm bảo chất lượng dịch chính xác & phù hợp hơn.

## [v1.0.146]- 2026-11-15
### Fixed
- Tất cả các SI/Prompt gọi từ cùng một nguồn duy nhất, không fallback bằng SI/Prompt code cứng trong mã nguồn đã lỗi thời;
- Nếu việc tải SI/Prompt bị lỗi sẽ dừng lại để báo thay vì nuốt lỗi;

## [v1.0.145]- 2026-11-15
### Fixed
- Cập nhật thư viện `google/genai` lên phiên bản mới nhất (để đảm bảo hoạt động được với các model mới nhất của Gemini);
- Bổ sung model mới `gemini-4-hydrogen`;

## [v1.0.144]- 2026-11-15
### Fixed
- Điều chỉnh để khả năng xử lý footnote được tốt hơn;

## [v1.0.143]- 2026-11-14
### Fixed
- Cập nhật SI/Prompt chuyển PDF sang markdown;
- Điều chỉnh nhỏ một số SI để chính xác mã raw JSON thay vì đóng trong ```JSON ```
- Sửa ` "recommendedOption": "keyword" | "regex" | "standalone",` thành ` "recommendedOption": "keyword" | "heading" | "standalone",` để AI đỡ hiểu nhầm;

## [v1.0.142]- 2026-11-14
### Fixed
- Nâng cấp bộ xuất bản EPUB, có chương mục, và chia sách ra thành các file XHTML để tránh dồn hết vào một file duy nhất. Ngoài ra là đồng bộ tên tác giả cho file EPUB;
- SI/Promtp lưu vào RAM cache, thay vì phải gọi liên tục; Vẫn giữ được lợi thế kiểm tra SI/Prompt khi cần, chỉ việc F5;
- Tái cấu trúc (Refactor) Component Chương dịch (chapter-item.ts) cho gọn gàng lại;
- Xây dựng bộ Unit Test tự động cho các thuật toán lõi (*.spec.ts);

## [v1.0.141]- 2026-11-14
### Fixed
- Nâng cấp bộ lọc sanitizeHtml sang cơ chế Allowlist;
- Thiết lập Content Security Policy;
- Cải tiến an toàn hơn khi Nhập dự án (Import Project / Giới hạn dung lượng / số lượng file trong .zip / cấu trúc json) & Tải sách lên (Upload);
- Sửa các lỗi chính tả còn sót lại;

## [v1.0.140]- 2026-11-13
### Fixed
- Tối ưu Bundle Size, Lazy Loading;
- Chặn HTML/Script Injection qua thẻ <title> khi xuất file HTML và PDF;
- Sửa lỗi mất định dạng xuống dòng khi nhập "Chỉ thị bổ sung" vượt 100 từ;

## [v1.0.139]- 2026-11-12
### Fixed
- Khóa chặt giao thức data: chỉ dành riêng cho `<img src="...">`

## [v1.0.138]- 2026-11-12
### Fixed
- Điều chỉnh nhỏ vị trí của tooltip trong modal `Quản lý dự án` cho gọn gàng;
- Đổi tiền tố tên file tải về từ `SilaProject` thành `silaBook_Project`;

## [v1.0.137]- 2026-11-11
### Fixed
- Khắc phục các vấn đề về hiệu suất trên các cuốn sách lớn;
    + Chia nhỏ bảng đại từ, thuật ngữ để hiển thị (100 dòng / bảng);
	+ Sau khi dịch xong một chương thì tự động đóng chương lại (không mặc định bung ra khiến các cuốn hàng trăm chương gây đơ trình duyệt);
	+ Lọc ảnh base64 thông minh hơn;

## [v1.0.136]- 2026-11-11
### Fixed
- Điều chỉnh tooltip mặc định của trình duyệt thành tooltip Tailwind trên nhiều button để hiển thị đẹp hơn;
- Bổ sung 2 button EPUB và DOCX cho từng khối dịch (trước đây 2 button này chỉ có khi dịch xong toàn bộ cuốn sách);
- Định dạng dự án tải về chuyển từ JSON sang ZIP (JSON được nén lại thành ZIP), vừa giảm dung lượng, nhưng chủ yếu là để thân thiện hơn với người dùng cuối;

## [v1.0.135]- 2026-11-09
### Fixed
- Cập nhật SI, bổ sung các từ khóa tiếng Anh trong phần tái cấu trúc câu thuộc SI dịch tài liệu khoa học;

## [v1.0.134]- 2026-11-08
### Fixed
- Cập nhật xử lý mơ hồ trong SI dịch tài liệu khoa học;

## [v1.0.133]- 2026-11-08
### Fixed
- Điều chỉnh lại thiết kế button `Xóa dự án` và toast tùy chỉnh cho nó;
- Cập nhật câu chữ cho phù hợp hơn (các app khác, tooltip);

## [v1.0.132]- 2026-11-08
### Fixed
- Đồng bộ các phase khi chuyển dự án, tránh trường hợp thông tin từ dự án này ảnh hưởng đến dự án kia (có thể xuất hiện khi 2 dự án đang cùng phase);

## [v1.0.131]- 2026-11-08
### Fixed
- Sửa lỗi chuyển dự án nhưng `Chỉ thị bổ sung khi dịch (tùy chọn)` không cập nhật tương ứng;

## [v1.0.130]- 2026-11-07
### Fixed
- Sửa "Hiệu ứng `$` đặc biệt trong `String.prototype.replace()`" có thể khiến xuất hiện lỗi trong văn bản toán, hóa, lý;
- Dự phòng rủi ro "Ký tự gạch đứng `|` hoặc xuống dòng trong dữ liệu JSON AI trả về" trong phần Đại từ & Từ khó (gây lỗi bảng markdown), dù rủi ro này không cao nhưng vẫn có thể xuất hiện;
- Chỉnh sửa về hiệu suất liên quan đến modal Quản lý dự án và xuất file PDF (Memory Leak);
- Loại bỏ khả năng Xung đột biến toàn cục `window.__SILA_IMAGES__` khi xuất Dự án khác;

## [v1.0.129]- 2026-11-07
### Fixed
- Sửa lỗi không xử lý được ảnh bìa trong EPUB;
- Thêm tính năng xử lý ảnh base64 nằm trong Markdown hoặc nằm trong chính EPUB, dù các trường hợp này hiếm, nhưng một số dạng sách chuyển đổi qua các công cụ có thể có;
- Sửa toast khi tải EPUB hoặc DOCX phù hợp hơn, tránh người dùng hiểu nhầm tiến trình vẫn chưa xong;
- Sửa lỗi "Chưa đồng bộ đuôi file vật lý và media-type khi xuất EPUB";

## [v1.0.128]- 2026-11-06
### Fixed
- Thông tin đầy đủ hơn về phần Ước tính token đầu vào đầu ra ở Phase5;
- Xử lý lỗi footnote trong DOCX khi footnote nằm trong tiêu đề;
- Kiểm tra khả năng hiển thị công thức toán với EPUB trên trình đọc phù hợp, gia cố thêm một chút để chuẩn XHTML cho EPUB hơn;

## [v1.0.127]- 2026-11-06
### Fixed
- Loại bỏ thư viện `marked-katex-extension`, do đã dùng hàm tùy chỉnh phù hợp hơn để bắt công thức toán và gọi KaTex hiển thị;
- Loại bỏ thẻ dư thừa `<annotation>` (trong công thức toán) trước khi chuyển cho DOCX (trước khi gọi hàm mml2omml);

## [v1.0.126]- 2026-11-06
### Fixed
- Sửa lỗi hiển thị công thức toán trên .DOCX;
- Điều chỉnh thông tin thông báo khi tải file PDF lên (có thể sử dụng MinerU hoặc PaddleOCR nhưng nên chú ý vấn đề thu thập dữ liệu);

## [v1.0.125]- 2026-11-06
### Fixed
- Cập nhật lại các gói thư viện cài trong dự án cho đúng chuẩn, không cài dư, cài trùng phiên bản (trong `package.json`);
- Sửa lỗi bắt công thức toán học quá dư, công thức toán học được siết chặt hơn để tránh bắt nhầm;

## [v1.0.124]- 2026-11-05
### Fixed
- Cập nhật SI dịch tài liệu văn chương (rút gọn và điều chỉnh các ví dụ dịch mẫu);

## [v1.0.123]- 2026-11-05
### Fixed
- Cập nhật SI dịch tài liệu khoa học (tăng cường mức độ chính xác, điều chỉnh loạt các ví dụ dịch mẫu);

## [v1.0.122]- 2026-11-04
### Fixed
- Loại bỏ modal Remix dư thừa (trước để thông báo tận dụng ngưỡng miễn phí ngày của Gemini, giờ Gemini đã siết chặt);

## [v1.0.121]- 2026-11-04
### Fixed
- Bảo vệ khóa API Key tốt hơn (chống XSS);

## [v1.0.120]- 2026-11-04
### Fixed
- Điều chỉnh nhỏ các thông báo trong các phase dịch, loại bỏ các yếu tố liên quan đến `miễn phí` trước đây do hiện tại Gemini đã siết chặt;
- Điều chỉnh nhỏ một số thiết kế, chẳng hạn chỉnh cân đối hơn tiêu đề 2 cột bản gốc và bản dịch ở phase 5;

## [v1.0.119]- 2026-11-03
### Fixed
- Cập nhật SI/Prompt dịch tài liệu khoa học;

## [v1.0.118]- 2026-11-03
### Fixed
- Điều chỉnh nhỏ SI dịch tiểu thuyết, truyện ngắn để tăng sự thống nhất trên toàn SI;

## [v1.0.117]- 2026-11-03
### Fixed
- Bổ sung responseSchema cho 3 hàm JSON (generatePronounsRaw, generateGlossaryRaw, analyzeBook) để tăng tính ổn định của ứng dụng;

## [v1.0.116]- 2026-11-03
### Fixed
- Điều chỉnh thông tin API Key miễn phí (hiện Gemini siết chặt, hầu như không dùng được);

## [v1.0.115]- 2026-11-03
### Fixed
- Điều chỉnh đường link các app khác sang GitHub để ổn định hơn so với các link AI Studio;
- Sửa lỗi hiệu năng trong chapter-item.ts: Gọi hàm parseMarkdown(...) trực tiếp trong HTML Template! Lỗi này gây ra việc ứng dụng bị chậm hơn và khó copy text;

## [v1.0.114]- 2026-10-26
### Fixed
- Điều chỉnh nhỏ thiết kế của modal `Cấu hình Gemini API Key` cùng một số văn bản khác;

## [v1.0.113]- 2026-09-14
### Fixed
- Điều chỉnh cách đặt tên file khi tải file xlsx từ Bảng đại từ hoặc Bảng thuật ngữ cho phù hợp hơn (theo phiên bản & theo loại bảng);

## [v1.0.112]- 2026-09-14
### Fixed
- Chỉnh sửa nhỏ các SI/Prompt phụ trợ;

## [v1.0.111]- 2026-09-08
### Fixed
- Giảm hiển thị lỗi công thức toán trong DOCX và EPUB, mặc dù chưa hoàn thiện hẳn;
- Công thức toán hiển thị hoàn hảo hiển vẫn hiện chỉ có ở định dạng HTML;

## [v1.0.110]- 2026-09-08
### Fixed
- Khắc phục vấn đề hiển thị công thức toán học, hiện đã xử lý tốt công thức toán hiển thị trên giao diện web (HTML);

## [v1.0.109]- 2026-09-07
### Fixed
- Chỉnh sửa nhỏ cho SI/Prompt cho mục đích tóm tắt chunk.

## [v1.0.108]- 2026-09-07
### Fixed
- Cập nhật SI/Prompt cho mục đích tóm tắt chunk. Điều chỉnh để nó tập trung và thống nhất hơn;

## [v1.0.107]- 2026-09-05
### Fixed
- Trường hợp file HTML tải lên chứa ảnh base64 thì cần đóng gói lại dưới dạng ID rồi lưu vào IndexedDB trước khi gửi lên AI. Bản dịch khôi phục lại ảnh dựa trên ID đã lưu;

## [v1.0.106]- 2026-09-05
### Fixed
- Tóm tắt khối dịch tùy theo Phong cách dịch. Không gom toàn bộ vào một bộ SI/Prompt chung nữa;

## [v1.0.105]- 2026-08-09
### Fixed
- Chỉnh sửa nhỏ về giao diện (một số màu button, một số thông báo, độ rộng modal, v.v...);

## [v1.0.104]- 2026-08-07
### Fixed
- Thêm thông báo toast phù hợp trong trường hợp nội dung bị chặn bởi Gemini;

## [v1.0.103]- 2026-08-06
### Fixed
- Thêm tooltip cho các version bản dịch hoặc bảng đại từ, thuật ngữ (nhiều người dùng không biết ứng dụng có khả năng tạo các phiên bản);

## [v1.0.102]- 2026-08-05
### Fixed
- Chỉnh sửa nhỏ một số câu chữ ở phase5;
- Quản lý dự án cải tiến khả năng sắp xếp theo dòng thời gian và theo vần ABC tên dự án; ngoài ra dự án đang mở luôn được xếp vị trí đầu tiên;
- Cải tiến cách lưu khóa API Key;

## [v1.0.101]- 2026-07-29
### Fixed
- Chỉnh sửa SI, loại bỏ chỉ thị giữ lại công thức toán học phức tạp, không hiệu quả và hay gây lỗi hiển thị;
- Loại bỏ việc lồng MathJax vào file HTML (loại bỏ tính năng Phân tích công thức toán);

## [v1.0.100]- 2026-07-27
### Fixed
- Thêm thông tin khi người dùng tải lên file PDF, khuyến khích họ sử dụng các công cụ chuyên sâu bên ngoài để chuyển PDF thành markdown;

## [v1.0.99]- 2026-07-24
### Fixed
- Chỉnh lại một số câu chữ cho dễ hiểu hơn (tooltip tải các định dạng, khuyến khích vào lại app gốc để remix phiên bản mới);

## [v1.0.98]- 2026-07-19
### Fixed
- Điều chỉnh lại câu chữ trong phase `Chia chương` và `Dịch` để người dùng hiểu rõ hơn (không điều chỉnh tính năng nào);

## [v1.0.97]- 2026-07-19
### Fixed
- Điều chỉnh câu chữ ở phase `Chia chương` và `Dịch`;

## [v1.0.96]- 2026-07-08
### Fixed
- Tiếp tục loại bỏ các file và thư viện dư thừa;

## [v1.0.95]- 2026-07-08
### Fixed
- Loại bỏ package express dư thừa vì ứng dụng hoạt động hoàn toàn ở phía clientside;

## [v1.0.94]- 2026-07-08
### Fixed
- Tinh chỉnh nhỏ cho giao diện (căn logo, mức bo góc button, hover một số card của ứng dụng dịch khác);

## [v1.0.93]- 2026-07-06
### Fixed
- Điều chỉnh cấu hình safetySettings và đưa các mức chặn threshold về BLOCK_NONE giúp AI nới lỏng bộ lọc;

## [v1.0.92]- 2026-07-05
### Fixed
- Đổi nhãn cho các mục trong `Chế độ dịch`;
- `Phân tích công thức toán` mặc định tắt để phòng rủi ro;

## [v1.0.91]- 2026-07-01
### Fixed
- Chỉnh sửa giao diện (modal video bật lên ở phần upload sách, chỉnh một số câu chữ, phần dịch thuật để đồng hồ ở header của mỗi chapter);

## [v1.0.90]- 2026-07-01
### Fixed
- Bật/Tắt phân tích công thức toán bằng cách chèn thêm thư viện MathJax là tùy chọn;
- Mặc định vô hiệu hóa MathJax với kiểu dịch truyện ngắn, tiểu thuyết;
- Mặc định bật với chế độ dịch Khoa học, nhưng cho quyền tắt (hữu ích khi dịch tài liệu xã hội);

## [v1.0.89]- 2026-07-01
### Fixed
- Nếu đầu vào là định dạng Markdown có cú pháp toán LaTex thì đầu ra sẽ hiển thị được công thức toàn phần HTML;

## [v1.0.88]- 2026-06-29
### Fixed
- Chỉnh lại dung lượng file .xlsx tối đa được phép up lên (2MB);
- Chỉnh lại thông báo giới hạn dung lượng khi up file lên để dịch;

## [v1.0.87]- 2026-06-29
### Fixed
- Thêm tính năng tải về bảng .xlsx do AI tạo để lưu trữ hoặc chỉnh sửa thêm nếu cần;
- Chỉnh sửa một số câu chữ chưa phù hợp ở phần up lên file từ khó tùy chỉnh; Chỉnh nhẹ thiết kế của button;

## [v1.0.86]- 2026-06-29
### Fixed
- Thêm tính năng up lên bảng thuật ngữ/từ khó tùy chỉnh từ phía người dùng;

## [v1.0.85]- 2026-06-29
### Fixed
- Thêm link video hướng dẫn sử dụng ngay ở phần trang chủ;

## [v1.0.84]- 2026-06-29
### Fixed
- Thêm link video hướng dẫn sử dụng PaddleOCR để chuyển PDF sang Markdown, và giữ được ảnh;

## [v1.0.83]- 2026-06-28
### Fixed
- Cập nhật đường link chuyển PDF sang Markdown bằng một ứng dụng chất lượng cao của Baidu;
- Nâng dung lượng đầu vào của EPUB, Markdown và TXT;

## [v1.0.82]- 2026-06-12
### Fixed
- Cải thiện chất lượng của phần footnote;

## [v1.0.81]- 2026-06-12
### Fixed
- Cập nhật SI/Prompt dịch tài liệu học thuật;

## [v1.0.80]- 2026-06-11
### Fixed
- Bổ sung chỉ thị chuyên cho tài liệu khoa học, học thuật;

## [v1.0.79]- 2026-06-11
### Fixed
- Sửa lỗi bắt nhầm dấu chấm trong Key (do API Gemini hiện có dấu . trong Key);
- Thêm favicon cho ứng dụng;

## [v1.0.78]- 2026-06-10
### Fixed
- Khắc phục lỗi để trống API Key cá nhân trên AI Studio vẫn hoạt động;

## [v1.0.77]- 2026-06-09
### Fixed
- Loại bỏ các liên kết nội bộ khỏi dữ liệu gốc. Nó đặc biệt gây nhiễu và khó xử lý;
- Vô hiệu hóa 3 button ở phía trái footer trong quá trình dịch;

## [v1.0.76]- 2026-06-08
### Fixed
- Chuyển đổi sang docx tốt hơn (chú thích chuẩn hơn);

## [v1.0.75]- 2026-06-07
### Fixed
- Thêm chỉ dẫn tốt hơn về việc nên dùng EPUB để dịch và công cụ chuyển đổi PDF sang EPUB;
- Thêm modal về các công cụ dịch thuật hữu ích khác;

## [v1.0.74]- 2026-06-06
### Fixed
- Thêm tính năng tải định dạng sách EPUB;
- Thêm tính năng tải định dạng DOCX, có thể chỉnh sửa;

## [v1.0.73]- 2026-06-06
### Fixed
- Thêm tính năng tải file PDF;

## [v1.0.72]- 2026-06-04
### Fixed
- Nới lỏng hơn việc phân giải, trích xuất EPUB;
- Bắt lỗi việc có từ tiếng Việt trong API Key;

## [v1.0.71]- 2026-05-31
### Fixed
- Hướng dẫn tốt hơn để Remix ứng dụng về nhằm áp dụng được ngưỡng miễn phí. 

## [v1.0.70]- 2026-05-31
### Fixed
- Bổ sung định dạng sách epub.
- Lưu lại ảnh trong bản dịch với định dạng epub. Tóm lại là dịch giữ lại được cả ảnh, nếu đầu vào là epub.

## [v1.0.69]- 2026-05-29
### Fixed
- Cập nhật link hướng dẫn sử dụng.
- Chỉnh lại lời hướng dẫn (giao diện) ở phase phân tích từ khó.

## [v1.0.68]- 2026-05-29
### Fixed
- Điều chỉnh cách bóc tách dữ liệu JSON trả về từ AI (phase Đại từ & Từ khó), giảm rủi ro bóc tách lỗi.
- Thông báo lỗi chuẩn hơn nếu không thể bóc tách được.

## [v1.0.67]- 2026-05-29
### Fixed
- Chỉnh sửa SI/Prompt của phần tóm tắt bối cảnh để nó chuẩn hơn.
- Yêu cầu khi chuyển từ html sang markdown sử dụng cấu trúc heading ATX thay vì kiểu mặc định Setext.

## [v1.0.66]- 2026-05-29
### Fixed
- Chỉnh các lỗi khai báo biến `any`.
- Chỉnh độ rộng của phase3, 4.
- Tách footer ra một component riêng.

## [v1.0.65]- 2026-05-26
### Fixed
- Thêm tùy chọn nhập API Key cá nhân.

## [v1.0.64]- 2026-05-21
### Fixed
- Loại bỏ temperature.

## [v1.0.63]- 2026-05-21
### Fixed
- Thay đổi các giá trị mặc định tối thiểu, tối đa cùng khoảng điều chỉnh cho phép để phù hợp hơn với model mới.
- Loại bỏ khoảng trắng dư thừa giữa trong input tên tác giả và tác phẩm (khoảng trắng dư thừa giữa các từ).
- Thay đổi ngưỡng chia chunk phân tích Đại từ từ 20 ngàn xuống 10 ngàn từ.

## [v1.0.62]- 2026-05-20
### Fixed
- Chuyển mặc định sang model Flash, vì model Pro đang có hạn chế nhất định với tài khoản miễn phí.

## [v1.0.61]- 2026-05-20
### Fixed
- Áp dụng trần cứng 100 từ / 1000 ký tự cho phần `Chỉ thị bổ sung`.
- Tăng dung lượng file HTML được phép tải lên là 10MB, các file txt và markdown lên 5MB.
- Bổ sung link dự án Gutenberg vào footer.

## [v1.0.60]- 2026-05-20
### Fixed
- Khắc phục vấn đề gom footnote lẫn lộn khi xuất toàn bộ cuốn sách.
- Khắc phục vấn đề footnote không click được khi đọc trong ứng dụng.

## [v1.0.59]- 2026-05-20
### Fixed
- Bổ sung hướng dẫn sử dụng.
- Thiết kế menu cho cuốn sách.
- Ghi nhớ vị trí đọc trong file HTML.

## [v1.0.58]- 2026-05-19
### Fixed
- Cập nhật SI phiên bản mới nhất.

## [v1.0.57]- 2026-05-19
### Fixed
- Thêm tính năng chỉ thị bổ sung khi dịch.
- Phần thông tin của khối dịch cũng cho biết `Chỉ thị bổ sung` có đang được dùng hay không.

## [v1.0.56]- 2026-05-19
### Fixed
- Chỉnh sửa giao diện cho phần quản lý dự án tốt hơn. Nhập dự án là tự động chuyển sang dự án đó. Thông tin ngày giờ tạo và nhập dự án.
- Chuyển model Flash làm model mặc định cho phần phân tích từ khó.

## [v1.0.55]- 2026-05-19
### Fixed
- Sử dụng `web worker` cho phần liên quan đến PDF (ví dụ khi chia cắt) để nó không ảnh hưởng đến luồng chính (đại khái là để trình duyệt không bị giật, lag).
- Cải tiến phần xuất nhập dự án, mục đích cũng là chống giật, lag khi làm việc với các cuốn sách lớn.
- Vô hiệu hóa một số button, tải lại trang thì có cảnh báo khi hệ thống đang dịch ở phase5.

## [v1.0.54]- 2026-05-18
### Fixed
- Cập nhật SI phiên bản mới nhất.
- Điều chỉnh cơ chế cập nhận chunk để nó chỉ cập nhật chunk có kết quả không ghi lại các chunk chưa thao tác.
- Điều chỉnh lại độ rộng của bảng Đại từ và Từ khó.

## [v1.0.53]- 2026-05-18
### Fixed
- Cập nhật SI phiên bản mới nhất.

## [v1.0.52]- 2026-05-18
### Fixed
- Dừng vòng lặp dịch tại phase5 nếu API phản hồi các lỗi không thể khắc phục (ví dụ quá ngưỡng miễn phí).
- Thêm thông tin phiên bản nào của Bảng thuật ngữ được sử dụng.

## [v1.0.51]- 2026-05-17
### Fixed
- UI/UX Polishing.
- Thêm thông tin có người chỉnh sửa thêm hoặc bản được tạo thủ công ngay từ đầu vào Bảng Đại từ & Từ khó cho rõ ràng minh bạch.
- Chia nhỏ Store cho các Task (tránh tình trạng các nhiệm vụ chia chunk bị nghẽn cổ chai do việc thay đổi trạng thái mỗi chunk).
- Chống phình to ID do kiểu đặt tên nối tiếp dẫn đến tên ngày càng dài.

## [v1.0.50]- 2026-05-17
### Fixed
- Cập nhật SI/Prompt bản mới nhất.
- Điều chỉnh một số từ ngữ khi chèn bối cảnh tóm tắt trước đó vào prompt.
- Sử dụng thư viện wrapper idb để giảm thiểu sai sót bộ nhớ khi thao tác trên Local DB.
- Lưu trữ file PDF cắt ra dưới dạng Blob/ArrayBuffer thay vì Base64 để giảm nguy cơ bị `đơ` trình duyệt với các file PDF lớn.

## [v1.0.49]- 2026-05-17
### Fixed
- UI/UX Polishing.
- Thêm nút copy mã của bảng Đại từ và Thuật ngữ.
- Đổi tên ứng dụng.

## [v1.0.48]- 2026-05-17
### Fixed
- UI/UX Polishing.

## [v1.0.47]- 2026-05-17
### Fixed
- Thống nhất biến giữ chỗ.
- Tạo thông tin tóm tắt cục bộ tại từng block nếu muốn.
- Tích hợp bản tóm tắt vào phần dịch của khối kế tiếp.
- Điều chỉnh lại SI/Prompt cho nhiệm vụ tóm tắt.
- Tạo prompt động.

## [v1.0.46]- 2026-05-16
### Fixed
- Tóm tắt nội dung của chương trước, dự định để đưa vào bản dịch của chương sau, nhằm gia tăng bối cảnh.
- Đưa thông tin sử dụng phiên bản nào của bảng đại từ vào khối dịch (tương tự như cách với từ chuyên ngành).

## [v1.0.45]- 2026-05-16
### Fixed
- Cập nhật SI/Prompt phiên bản mới nhất.

## [v1.0.44]- 2026-05-16
### Fixed
- Chỉnh giao diện, để các Modal xuất hiện từ từ, thay vì đột ngột.
- Thay đổi vị trí nút X đóng toàn màn hình từ trái sang phải.

## [v1.0.43]- 2026-05-16
### Fixed
- Cập nhật SI bản mới nhất.
- Tinh chỉnh lại giao diện.

## [v1.0.42]- 2026-05-16
### Fixed
- Hạ chunk tối đa của phần thuật ngữ từ khó xuống 10 ngàn từ để nó tìm được danh sách từ khó đầy đủ hơn.
- Loại bỏ một chỉ thị SI dịch tổng rất khó thực thi trong thực tế.

## [v1.0.41]- 2026-05-15
### Fixed
- Cập nhật SI bản mới nhất, không kiểm duyệt các từ tục trong tác phẩm Văn học.
- Loại bỏ phần tỷ lệ trích xuất văn bản trong phần Đại từ & Từ khó, vì hiện tại chúng ta luôn lấy đầy đủ 100% nội dung.
- Lưu trữ tạm bảng Đại từ/Từ khó trong quá trình phân tích để đề phòng gián đoạn.

## [v1.0.40]- 2026-05-15
### Fixed
- Điều chỉnh giao diện ở phần chia khối dịch cho rõ ràng, dễ hiểu hơn.
- Chỉnh khoảng cách mỗi khối dịch ở trong phase Dịch thuật.
- Vô hiệu hóa một số button trong phase Đại từ & Từ khó khi quá trình trao đổi với AI đang diễn ra.
- Hạ số request gửi đồng thời ở model Pro xuống còn 2 khi phân tích Đại từ & Từ khó. Chỉ model Flash là còn giữ nguyên 4.

## [v1.0.39]- 2026-05-15
### Fixed
- Thêm tính năng cắt file PDF ngay trong giao diện.
- Thêm ước tính dung lượng file PDF.
- Thêm tính năng up lại file PDF.
- Bổ sung thêm thông tin các giới hạn của file tải lên.
- Sửa placeholder của phần Đại từ và phần Từ khó để nó phù hợp hơn.

## [v1.0.38]- 2026-05-15
### Fixed
- Cập nhật SI/Prompt phiên bản mới nhất. Điều chỉnh khả năng chuyển PDF sang markdown.
- Giảm chunk từ PDF sang markdown từ 50 trang xuống còn 30 trang mỗi lượt.
- Tính năng ước lượng số lượng token PDF đầu vào.

## [v1.0.37]- 2026-05-15
### Fixed
- Cập nhật SI/Prompt phiên bản mới nhất.
- Điều chỉnh tiêu đề trong phần chia sách phù hợp hơn nếu nó chỉ có một khối.

## [v1.0.36]- 2026-05-14
### Fixed
- Cập nhật SI/Prompt phiên bản mới nhất.

## [v1.0.35]- 2026-05-14
### Fixed
- Chuẩn hóa bảng đại từ, bằng bước trung gian để AI viết lại dựa trên bảng đại từ tổng thể sơ bộ (tổng hợp từ các chunk) & toàn bộ nội dung gốc, điều đó giúp có một bảng đại từ chất lượng tốt hơn so với việc loại bỏ trùng lặp thuần túy bằng code dễ có nhiều sai lầm.
- Sửa lại text trong các thông báo trong các phase đại từ/từ khó/dịch thuật để chúng dễ hiểu hơn.
- Thông báo rõ ràng hơn danh sách từ khó/thuật ngữ nào đang dùng tại phiên bản dịch cụ thể của khối/block.
- Đổi font chữ Nunito thành font chữ Lexend để tối ưu việc đọc cho người khó đọc.

## [v1.0.34]- 2026-05-14
### Fixed
- Xây dựng một quy tắc kinh nghiệm để kiểm tra độ tin cậy của tương đương ID trong khi xem ở chế độ song ngữ.
- Nếu quy tắc này thỏa mãn việc thao tác click xem giữa 2 bên được CSS mạnh hơn để việc đối chiếu rõ ràng hơn.
- Nếu không thảo mãn quay lại cách đơn giản là cho ID tiếng Anh tương ứng với ID tiếng Việt ra giữa màn hình.
- Điều chỉnh số lượng từ mỗi chunking trong phần xác định từ khó từ 30 ngàn từ tối đa xuống 20 ngàn từ.

## [v1.0.33]- 2026-05-14
### Fixed
- Bổ sung thinkingLevel là HIGH cho phần lọc thuật ngữ.
- Chế độ xem song ngữ Anh - Việt.

## [v1.0.32]- 2026-05-14
### Fixed
- Giảm tải danh sách từ khó/thuật ngữ theo từng khối dịch, không đưa toàn bộ danh sách cả cả cuốn sách cho từng khối.

## [v1.0.31]- 2026-05-14
### Fixed
- Chia tách mã nguồn phase2 (chia chương sách) thành các phần nhỏ hơn cho dễ quản lý.
- Sắp xếp danh sách từ khó, đại từ theo thứ tự ABC.

## [v1.0.30]- 2026-05-14
### Fixed
- Chuyển mặc định chuyển đổi PDF thành markdown bằng model `gemini-flash-lite-latest` cho tốc độ cao và rẻ hơn.
- Loại bỏ tính năng xuất nhanh Đại từ/Từ khó ở trong phase2, vì hiện các phase chuyên đang làm nhiệm vụ này tốt hơn nhiều.
- Điều chỉnh phần xác định cách chia sách bằng AI bằng các model rẻ hơn và lấy mẫu ít hơn do lúc này nhiệm vụ không còn phải gồng gánh phần Đại từ & Từ khó nữa.
- Đổi tên file SI & Prompt cho phù hợp với mục đích của nó (phân tích các chương sách).

## [v1.0.29]- 2026-05-14
### Fixed
- Đổi text ở button Đại từ và Từ khó để chúng rõ ràng hơn.
- Chia sách thành nhiều phần để phân tích Từ khó, sau đó gộp lại, loại bỏ trùng lặp, điều đó giúp chất lượng tốt hơn và xử lý nhanh hơn.
- Chia sách thành nhiều phần để phân tích Đại từ, sau đó gộp lại, loại bỏ trùng lặp, điều đó giúp chất lượng tốt hơn và xử lý nhanh hơn.

## [v1.0.28]- 2026-05-13
### Fixed
- Thêm đồng hồ đếm giờ trong phần dịch để đỡ nhàm chán và phát tín hiệu ứng dụng đang hoạt động rõ ràng hơn cho người dùng.
- Bổ sung thêm thông tin trong phần SI Đại từ nhân xưng và phân tích Từ khó.

## [v1.0.27]- 2026-05-13
### Fixed
- Điều chỉnh SI `all_in_one_system_instructions.md` để nó nhận ra heading h2 dạng gạch dưới chân.
- Chỉnh lại SI tổng cho việc dịch từ Anh sang Việt.

## [v1.0.26]- 2026-05-12
### Fixed
- Vô hiệu hóa header khi `Bắt đầu phân tích bằng AI` được kích hoạt nhằm chặn các thao tác không mong muốn (ví dụ khi click nhầm).
- Tính năng lưu version cho bảng Đại từ và Từ khó.
- Thay đổi temperature phù hợp hơn cho phần Đại từ (0.1) và Từ khó (0.2).
- Thiết kế lại nút ở phần `Phân tích toàn diện bằng AI (Đề xuất)` để nó thay đổi theo việc có dữ liệu ở bảng ĐT & TK hay chưa, mục đích là để tránh tạo lại dữ liệu do hiểu nhầm.

## [v1.0.25]- 2026-05-12
### Fixed
- Thêm `thinkingLevel: 'HIGH'` vào tất cả các model AI đem ra phân tích.
- Đồng bộ hóa việc trả về định dạng JSON khi phân tích riêng lẻ ở phase Đại từ & phase Từ khó.
- Chỉnh lại SI của phase phân tích toàn diện để nó chi tiết hơn.

## [v1.0.24]- 2026-05-12
### Fixed
- Bổ sung một bước để AI phân tích toàn diện trước khi dịch, giảm các thao tác thủ công.
- Điều chỉnh một chút ở phase Đại từ & Từ khó. Luôn phân tích 100% dữ liệu để đảm bảo chất lượng cao nhất có thể.

## [v1.0.23]- 2026-05-12
### Fixed
- Cung cấp khả năng đổi tên cho dự án.
- Cải tiến khả năng chia cắt sách bằng hàm đệ quy chia đôi với ngưỡng tối đa có thể điều chỉnh được.

## [v1.0.22]- 2026-05-12
### Fixed
- Refactoring phần chia chương sách để nó gọn gàng và rõ ràng hơn.
- Điều chỉnh phần `Tùy chọn 1: Chia theo Từ khóa Tiêu đề` để các thay đổi từ khóa được áp dụng luôn, đỡ cho người dùng một thao tác bấm.
- Sửa một số text thông báo trong phase tách sách thành các block để nó phù hợp hơn.
- Tinh chỉnh phần trích xuất đại từ và từ khó để khi hover qua các phần bị block trong quá trình tương tác với AI được rõ ràng hơn.

## [v1.0.21]- 2026-05-12
### Fixed
- Thêm nút áp dụng điều chỉnh số từ tiện dùng vào phase chia tách sách.
- Thay đổi số từ mặc định của phần `Số từ tối thiểu mỗi phần` từ 1000 lên 5000.
- Cải thiện tốc độ của hàm đếm số lượng từ mỗi chương để nó nhanh hơn.
- Đẩy khối cuối cùng có số lượng từ vụn lên khối liền kế, tránh phải dịch một khối có số lượng từ quá ít, ảnh hưởng đến ngữ cảnh (ví dụ dưới 1000 từ).
- Loại trừ các khối Gutenberg khỏi phần dịch và trích xuất đại từ và từ khó.
- Phần trước, phần sau ở chế độ toàn màn hình phải là các block liền kề, không được phép nhảy cóc.

## [v1.0.20]- 2026-05-11
### Fixed
- Cấu hình cách phân chia cuốn sách theo cách tốt hơn (áp dụng được cho nhiều trường hợp khác nhau).
- Cụ thể là chia được theo thẻ H2, H3, không nhất thiết chỉ chia theo từ khóa chapter, section, part, ..

## [v1.0.19]- 2026-05-11
### Fixed
- Cho phép xóa ngay lập tức hàng hoặc cột rỗng ở phần Đại từ nhân xưng và Từ khó.
- Bảo vệ luồng đọc tự nhiên của người dùng bằng cách thêm button `Phần trước` & `Phần sau` vào cuối chương/block.
- Thêm chú thích có thể bấm vào trong bài viết (click sẽ di chuyển tới phần cuối để xem chú thích).

## [v1.0.18]- 2026-05-11
### Fixed
- Dọn dẹp một số file trung gian đã hoàn thành nhiệm vụ, và do vậy không còn cần thiết nữa.
- Bổ sung giao diện chỉnh sửa trực quan hơn cho phần Đại từ nhân xưng & Thuật ngữ / Từ khó.

## [v1.0.17]- 2026-05-11
### Fixed
- Thu gọn lại không gian các phase trên header.
- Thay đổi màu sắc của giao diện.
- Bổ sung nút `Dừng dịch` ở phase Dịch thuật.
- Bổ sung yêu cầu xác nhận ở tất cả các yêu cầu dịch nhiều chương hoặc toàn bộ sách (để tránh người dùng tốn token).

## [v1.0.16]- 2026-05-10
### Fixed
- Tách chức năng thu gọn màn hình khỏi bộ công cụ điều chỉnh font, nền.
- Có ID cho thứ tự các chương để nó luôn sắp xếp đúng tuần tự khi hiển thị.
- Vô hiệu hóa hoàn toàn header khi có các thao tác dịch, trích xuất (chống chuyển phase khi đang tương tác với AI ở phase nào đó).

## [v1.0.15]- 2026-05-10
### Fixed
- Tối ưu mã nguồn, khắc phục các thông báo lỗi lặt vặt.
- Tối ưu IndexedDB, chia để trị, chỉnh sửa phần nào thao tác phân vùng db phần đó, không can thiệp toàn bộ db.
- Điều chỉnh vị trí của phần điều chỉnh font, cỡ chữ, màu nền (chuyển từ phải sang trái).

## [v1.0.14]- 2026-05-10
### Fixed
- Chế độ toàn màn hình và download cho từng chương/block đã dịch.
- Tăng khả năng điều chỉnh giao diện (font, cỡ chữ, màu nền) cho chế độ toàn màn hình.
- Cung cấp khả năng điều chỉnh tương tự cho cả file .html tải về (dự phòng cả trường hợp không có kết nối mạng internet).

## [v1.0.13]- 2026-05-10
### Fixed
- Thiết lập lưu tự động cho tính năng đại từ & từ khó. Tránh để người dùng bị mất dữ liệu.

## [v1.0.12]- 2026-05-10
### Fixed
- Điều chỉnh phase2/Chia sách để nó chỉ block khu vực thích hợp trong trường hợp đã có bản dịch.
- Quá trình chuyển đổi PDF -> markdown cần có phase trung gian để tránh việc gián đoạn làm mất công sức chuyển đổi trước đó.

## [v1.0.11]- 2026-05-09
### Fixed
- Kiểm soát các toast tốt hơn.
- Cải tiến việc di chuyển qua lại giữa các phase.
- Điều chỉnh text thông báo ở các phase.

## [v1.0.10]- 2026-05-09
### Fixed
- Tách file PDF dài thành các phần, gửi lên nhận về kết quả rồi ghép lại.
- Triển khai tính năng xuất/nhập dự án.
- Lưu lại cấu hình thiết lập đại từ và từ khó để hiển thị chính xác khi người dùng quay lại để điều chỉnh.

## [v1.0.9]- 2026-05-09
### Fixed
- Tái cấu trúc lại mã nguồn để phục vụ nhu cầu mở rộng sau này.
- Bổ sung SI/Prompt chuyên dụng để chuyển PDF thành markdown.
- Loại bỏ các thẻ rác (style, script,...) trong HTML khi chuyển sang markdown.
- Tách bạch thông tin thuộc dự án, nằm ở đầu và cuối thuộc Project Gutenberg. Để việc dịch tập trung đúng mục tiêu vào phần nội dung chính của sách.
- Thêm phần ước đoán số lượng token đầu vào và đầu ra.

## [v1.0.8]- 2026-05-09
### Fixed
- Vô hiệu hóa các nút bấm trong quá trình tạo Đại từ / Thuật ngữ; Tránh thao tác nhầm.
- Thực hiện các tinh chỉnh nhỏ khác cho giao diện.

## [v1.0.7]- 2026-05-08
### Fixed
- Bổ sung bảng thuật ngữ / từ khó dịch.

## [v1.0.6]- 2026-05-08
### Fixed
- Sửa lỗi % ở phần trích xuất dữ liệu đem đi phân tích đại từ nhân xưng (lỗi 1 và 1.0).
- Tăng độ rộng ở phase2 / Đại từ nhân xưng.
- Điều chỉnh lại thông báo khi người dùng muốn 'Dịch lại toàn bộ cuốn sách'.

## [v1.0.5]- 2026-05-08
### Fixed
- Cập nhật SI/Prompt.
- Bổ sung bảng đại từ nhân xưng.
- Thêm Thinking level HIGH vào mọi model và mọi phase.
- Thiết lập mặc temperature của phân tích đại từ nhân xưng là 0.3

## [v1.0.4]- 2026-05-08
### Fixed
- Tùy chỉnh việc chia khối dịch / phase2 (điều chỉnh từ khóa chia và số lượng từ mỗi khối).
- Điều chỉnh giao diện phase2 để nó có khả năng xem trước, giúp phát hiện vấn đề chia khối được tốt hơn.

## [v1.0.3]- 2026-05-08
### Fixed
- Sử dụng SI/Prompt riêng cho dịch sách.
- Đổi giao diện nhập dự án thành nhập Tác phẩm + Tác giả.

## [v1.0.2]- 2026-05-07
### Fixed
- Thêm thông tin phiên bản dịch cho từng khối dịch (tối đa 3 phiên bản, có thông tin model, temp, ngày giờ).
- Enter để tạo dự án mới, chứ không bắt buộc click vào button.

## [v1.0.1]- 2026-05-07
### Fixed
- Tải lại phiên bản đầu tiên bị thiếu file!
