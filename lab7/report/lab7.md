# Báo Cáo Phân Tích Cú Pháp Phụ Thuộc (Dependency Parsing) với spaCy

### Phần 1: Mô Tả Code

Mã nguồn được phát triển nhằm thực hiện các bài toán trích xuất thông tin ngữ pháp chuyên sâu từ cây phụ thuộc (Dependency Tree) của câu, sử dụng thư viện xử lý ngôn ngữ tự nhiên (NLP) cấp độ công nghiệp **spaCy**.

#### 1.1. Cấu hình và Tải mô hình (Bước 1)

* [cite_start]**Tải và Import spaCy:** Mã nguồn bắt đầu bằng việc cài đặt thư viện `spaCy` và tải mô hình ngôn ngữ tiếng Anh `en_core_web_md`.
* [cite_start]**Mục đích:** Khởi tạo đối tượng `nlp` để xử lý văn bản, cho phép pipeline NLP của spaCy (bao gồm tokenization, POS tagging, và dependency parsing) hoạt động trên các câu đầu vào[cite: 14].

#### 1.2. Bài 1: Tìm Động Từ Chính của Câu (ROOT)

* [cite_start]**Chức năng:** Hàm `find_main_verb(doc)` được thiết kế để tìm và trả về Token đóng vai trò là động từ chính của câu.
* [cite_start]**Nguyên lý:** Động từ chính của một câu trong cây phụ thuộc luôn được gán nhãn quan hệ phụ thuộc là **`ROOT`** . Hàm này duyệt qua tất cả các token trong đối tượng `Doc` và kiểm tra thuộc tính `token.dep_` để tìm token có nhãn `"ROOT"`.

#### 1.3. Bài 2: Trích xuất các Cụm Danh từ (Noun Chunks)

* [cite_start]**Chức năng:** Hàm `extract_simple_noun_chunks(doc)` tự động trích xuất các cụm danh từ đơn giản.
* **Nguyên lý:** Hàm duyệt tìm các token có Part-of-Speech là **`NOUN`**. Sau đó, nó duyệt qua các token con (`token.children`) của danh từ này và thu thập các từ có nhãn quan hệ phụ thuộc như **`det`** , **`amod`** , **`compound`** , và **`nummod`** để xây dựng cụm danh từ hoàn chỉnh theo đúng thứ tự xuất hiện trong câu.

#### 1.4. Bài 3: Tìm Đường Đi Lên Gốc (Path to ROOT)

* [cite_start]**Chức năng:** Hàm `get_path_to_root(token)` tìm và trả về danh sách các Token tạo thành đường đi từ một token bất kỳ lên đến gốc (`ROOT`) của cây phụ thuộc.
* [cite_start]**Nguyên lý:** Sử dụng thuộc tính **`token.head`**  để truy ngược lên token cha (head) của token hiện tại. Quá trình này được lặp lại cho đến khi token hiện tại là `ROOT` (tức là `token.head == token`). Kết quả là một danh sách các token theo thứ tự từ token xuất phát đến `ROOT`.

### Phần 2: Hướng Dẫn Chạy Code

Toàn bộ mã nguồn được thực hiện trong môi trường **Google Colab**.

1.  **Môi trường:** Đảm bảo bạn đang mở file Notebook có định dạng `.ipynb` (Jupyter/Colab Notebook).
2.  [cite_start]**Cài đặt:** Chạy cell code đầu tiên chứa các lệnh cài đặt và tải mô hình: `!pip install -U spacy` và `!python -m spacy download en_core_web_md`.
3.  **Khởi động lại Phiên:** Sau khi cài đặt hoàn tất, cần **Khởi động lại Phiên (Restart Session)** theo hướng dẫn của Colab để nạp các dependencies mới.
4.  **Thực thi:** Chạy cell code tiếp theo chứa các lệnh `import spacy`, `spacy.load("en_core_web_md")`, và sau đó là code định nghĩa và gọi các hàm của Bài 1, 2, 3.

### Phần 3: Đánh giá Kết quả

| Bài Tập | Câu Phân Tích | Kết Quả Thực Tế | Đánh Giá |
| :--- | :--- | :--- | :--- |
| **Bài 1** (ROOT) | 'The manager presented...' | `presented` (DEP: ROOT, POS: VERB) | **Chính xác.** `presented` là hành động chính của câu, được spaCy xác định chính xác là gốc (ROOT). |
| **Bài 1** (ROOT) | 'I am writing a letter.' | `writing` (DEP: ROOT) | **Chính xác.** Trong cấu trúc thì tiếp diễn, động từ chính là phân từ hiện tại (`writing`), với `am` là trợ động từ (`aux`). |
| **Bài 2** (Noun Chunks) | 'The quick brown fox jumps over the lazy dog and...' | `['The quick brown fox', 'the lazy dog', 'the large yellow truck']` | **Chính xác và Tương đương.** Hàm tự viết đã tái tạo thành công kết quả từ thuộc tính `spaCy.noun_chunks`, bao gồm danh từ và các từ bổ nghĩa (`det`, `amod`). |
| **Bài 3** (Path to ROOT) | Token 'lazy' | Đường đi: `lazy` -> `dog` -> `over` -> `jumps` (ROOT) | **Chính xác.** Đường đi truy ngược lên head là chính xác: `lazy` (`amod`) bổ nghĩa cho `dog` (`pobj`), `dog` phụ thuộc vào giới từ `over` (`prep`), và `over` phụ thuộc vào động từ chính `jumps` (`ROOT`). |

**Kết luận đánh giá:** Các hàm tự viết đã hoạt động chính xác theo nguyên lý của Dependency Parsing và cho thấy khả năng truy cập, duyệt cây phụ thuộc [cite: 6] [cite_start]theo chương trình để trích xuất thông tin ngữ pháp có ý nghĩa.

### Phần 4: Các Khó Khăn Gặp Phải và Giải Pháp

Trong quá trình triển khai code trên môi trường Google Colab và xử lý logic Dependency Parsing, chúng tôi đã gặp phải một số thách thức chính:

#### 1. Khó khăn về Cấu hình Colab sau khi cài đặt

* **Mô tả:** Sau khi chạy các lệnh cài đặt và tải mô hình (`!pip install` và `!python -m spacy download`), môi trường Colab không tự động nạp các dependencies mới vào bộ nhớ. Nếu cố gắng gọi `spacy.load()` ngay lập tức, thường sẽ dẫn đến lỗi do mô hình chưa được nạp.
* **Giải pháp:** Yêu cầu người dùng thực hiện thao tác **Khởi động lại Phiên (Restart Session)** thông qua menu Runtime. Sau khi phiên được khởi động lại, chỉ chạy lại các lệnh `import` và `spacy.load()` để đảm bảo mô hình đã tải được nạp thành công vào biến `nlp`.


### Phần 5: Tài liệu Tham Khảo

Các tài liệu tham khảo dưới đây cung cấp thông tin chi tiết về thư viện sử dụng và nền tảng lý thuyết của kỹ thuật Dependency Parsing, giúp hiểu rõ hơn về logic code đã triển khai.

1.  **Tài liệu chính thức về Dependency Parsing (spaCy):**
    * **Mô tả:** Nguồn tài liệu cơ bản về cách spaCy thực hiện phân tích cú pháp phụ thuộc, bao gồm cách truy cập các thuộc tính của `Token` như `.head`, `.dep_`, và `.children`, là nền tảng cho Bài 1 và Bài 3.
    * **Nguồn:** [spaCy Documentation: Dependency Parsing](https://spacy.io/usage/linguistic-features#dependency-parse)

2.  **Hướng dẫn về Noun Chunks trong spaCy:**
    * **Mô tả:** Giải thích cơ chế trích xuất cụm danh từ (Noun Chunks) của spaCy, giúp xác minh tính chính xác của hàm tự viết trong Bài 2. Tài liệu cũng liệt kê các thuộc tính cụm danh từ có thể được sử dụng.
    * **Nguồn:** [spaCy Documentation: Noun Chunks](https://spacy.io/usage/linguistic-features#noun-chunks)

3.  **Tài liệu về Universal Dependencies (UD):**
    * **Mô tả:** Nền tảng lý thuyết cho các nhãn phụ thuộc (dependency labels) như `ROOT`, `nsubj`, `dobj`, `amod`, `prep` được sử dụng trong các bài tập. Việc hiểu các nhãn này là then chốt để viết hàm trích xuất ngữ pháp chính xác.
    * **Nguồn:** [Universal Dependencies (UD) Guidelines](http://universaldependencies.org/guidelines/index.html)

4.  **Hướng dẫn cài đặt mô hình spaCy:**
    * **Mô tả:** Cung cấp thông tin chi tiết về các mô hình có sẵn (ví dụ: `en_core_web_md`), lệnh tải mô hình (`python -m spacy download`), và các vấn đề thường gặp khi cài đặt, đặc biệt là trong môi trường Notebook (như Colab).
    * **Nguồn:** [spaCy Documentation: Models and Languages](https://spacy.io/usage/models)

5. **Gemini**