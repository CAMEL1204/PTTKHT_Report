# Mẫu báo cáo học phần Phân tích và thiết kế hệ thống

Mẫu LaTeX tiếng Việt, khổ A4, chữ 12 pt, thiết kế in hai mặt (lề trong 3 cm, lề ngoài 2 cm, lề trên/dưới 2 cm). Không phải mẫu chính thức đã được giảng viên xác nhận. Nội dung trong ngoặc vuông là gợi ý, cần thay thế bằng nội dung thực tế trước khi nộp.

## Dùng trên Overleaf

1. New Project → Upload Project → chọn file ZIP.
2. Settings (hoặc Menu) → Compiler → pdfLaTeX; chọn `main.tex` làm Main document.
3. Mở `config.tex` và thay thông tin trang bìa; chỉnh nội dung tại `chapters/`.
4. Nhấn Recompile; nếu mục lục chưa cập nhật, biên dịch thêm lần nữa.

## Biên dịch cục bộ trên Windows/VS Code

1. Cài MiKTeX và extension **LaTeX Workshop** cho VS Code. Khi MiKTeX hỏi, cho phép tự động cài các package còn thiếu. Nếu vừa cài MiKTeX, mở lại VS Code để nhận PATH mới.
2. Trong VS Code, chọn **File → Open Folder...** và mở thư mục dự án; mở `main.tex`.
3. Nhấn `Ctrl+Alt+B` (hoặc chọn **LaTeX Workshop: Build LaTeX project**). Recipe **pdfLaTeX - 3 lần** đã được đặt mặc định để cập nhật mục lục, danh mục hình/bảng và liên kết.
4. Mở `main.pdf` trong Explorer hoặc dùng **LaTeX Workshop: View LaTeX PDF**.

### Chỉnh và biên dịch riêng một chương

Mở file chương muốn sửa, ví dụ `chapters/chuong08.tex`. Các chương dùng `subfiles`, vì vậy nhấn `Ctrl+S` sẽ tự biên dịch riêng chương đang mở; cũng có thể nhấn `Ctrl+Alt+B` để build ngay. PDF riêng nằm cạnh file chương. Muốn biên dịch toàn bộ báo cáo, mở `main.tex` rồi build như bình thường. Bản chương riêng có thể không có mục lục và tham chiếu liên chương đầy đủ; hãy build `main.tex` trước khi xuất bản cuối.

Có thể biên dịch trong PowerShell từ thư mục dự án:

```powershell
Set-Location -LiteralPath 'C:\Users\maidu\Documents\New folder\PhanTichThietKeHeThong'
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

LaTeX Workshop tự xóa các tệp phụ sau khi biên dịch thành công; `main.pdf` được giữ lại. Nếu biên dịch lỗi, xem **LaTeX Workshop → View LaTeX compiler logs** trước khi xóa tệp log. Không cần chạy BibTeX với mẫu tài liệu tham khảo thủ công. Có thể mở riêng từng chương bằng `subfiles`, nhưng hãy biên dịch `main.tex` để có mục lục và liên kết liên chương đầy đủ.

## Chỉnh sửa nội dung

- `config.tex`: sửa tên trường/khoa, đề tài, lớp, giảng viên, thành viên và ngày ở bìa.
- `frontmatter/cover.tex`, `frontmatter/loi_gioi_thieu.tex`: chỉnh bìa và lời giới thiệu.
- `chapters/chuong01.tex` đến `chapters/chuong10.tex`: sửa nội dung từng chương; `chapters/phuluc.tex` là phụ lục.
- `figures/`: thay ảnh/sơ đồ bằng tệp cùng tên để giữ nguyên liên kết trong báo cáo; định dạng PDF hoặc PNG phù hợp với pdfLaTeX.
- `main.tex`: chỉ sửa khi cần đổi cấu trúc, thứ tự chương hoặc định dạng chung. Sau khi chỉnh, build lại `main.tex`.

## Tổ chức tệp

- `main.tex`: cấu hình định dạng, thứ tự các phần, đánh số trang.
- `config.tex`: tên học phần, mã học phần/lớp, đề tài, nhóm, giảng viên, sinh viên và thời gian.
- `frontmatter/`: bìa, lời giới thiệu, tài liệu tham khảo tùy chọn.
- `chapters/chuong01.tex` đến `chuong10.tex`: 10 chương theo đề cương.
- `chapters/phuluc.tex`: bảng phân công công việc cho hai thành viên (thêm/xóa dòng nếu cần).
- `figures/`: hai logo và thư mục đặt ảnh, sơ đồ.

## Chèn hình

Xuất sơ đồ từ công cụ vẽ sang PDF (ưu tiên vector) hoặc PNG. Đặt vào `figures/` với tên tương ứng đã ghi trong khung chờ, ví dụ `bfd.pdf`. Khung sẽ tự thay bằng hình khi file tồn tại.

```latex
\reportfigure{bfd.pdf}{Sơ đồ phân cấp chức năng}{fig:bfd}
```

Tham chiếu: `Hình~\ref{fig:bfd}`, `Bảng~\ref{tab:uc-spec}`. Dùng tên nhãn duy nhất. Không cần tạo các ảnh rỗng. Logo HUST được chuyển từ WebP sang PNG để pdfLaTeX hỗ trợ; logo FaMI được cắt lề trắng.

## Tùy chỉnh trước khi nộp

- Thay toàn bộ lệnh `\todoText{...}` bằng nội dung thực tế; điền các giá trị trong `config.tex`.
- Nếu in một mặt, đổi tùy chọn lớp thành `oneside,openany` và geometry thành `left=3cm,right=2cm,...`; chỉnh header/footer bỏ định vị E/O (trang chẵn/lẻ) nếu muốn.
- Danh mục hình và bảng đang bật; có thể bỏ các khối tương ứng ở `main.tex` nếu không cần.
- Mở dòng `\subfile{frontmatter/tai_lieu_tham_khao}` để thêm tài liệu tham khảo.
- Kiểm thử/Checklist nghiệm thu có thể bổ sung vào Chương 10 hoặc phụ lục nếu đề cương chính thức yêu cầu. Mẫu giữ đúng 10 chương và không tự thêm chương kiểm thử.
- Kiểm tra lại tên chính thức của học phần, khoa, thời gian và quy định trình bày với giảng viên.
