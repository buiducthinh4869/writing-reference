# Ôn Writing: IELTS Task 1, Task 2, GRE

Web học Writing dạng bài giảng: mỗi trang là một bài học có giáo viên dẫn dắt từng đoạn, ví dụ chưa tốt và bản sửa, phần giải phẫu bài mẫu đi qua từng câu, và câu hỏi tự kiểm tra. Không đăng nhập, không backend, không lưu tiến độ.

Web: https://buiducthinh4869.github.io/writing-reference/

## Cấu trúc thư mục

```
index.html      khung trang
style.css       giao diện (sáng/tối theo hệ thống, mobile, in)
app.js          nạp dữ liệu, định tuyến, hiển thị, tìm kiếm
data/
  task1.json    IELTS Writing Task 1
  task2.json    IELTS Writing Task 2
  gre.json      GRE Writing (Issue)
img/            tranh minh hoạ kiểu đề thi (SVG tự vẽ, không chép từ đề có bản quyền)
```

Toàn bộ nội dung nằm trong `data/*.json`. Code chỉ hiển thị đúng như dữ liệu. Muốn sửa hay thêm nội dung thì sửa JSON, không cần động vào code.

## Cấu trúc dữ liệu

Mỗi file là một mục:

```
{ id, title, description, groups: [{id, title, intro?}], pages: [Page] }

Page = {
  id,                       // dùng trong đường dẫn: #/task1/<id>
  group,                    // id của một nhóm trong groups (thanh bên xếp trang theo thứ tự groups)
  title, summary,
  source: "course" | "supplement",
  uses?: [sectionId],       // trang dùng chung, vd ["task2", "gre"] -> hiện "Dùng cho: Task 2, GRE"
  goal?,                    // "Sau bài này, bạn sẽ…": hiện ngay dưới tiêu đề
  remember?: [md],          // "Cần nhớ trong bài này": 3–4 kiến thức chính, hiện dạng giấy ghi chú ở đầu trang (cả khi bật Trước khi viết)
  next?,                    // lời giáo viên nối sang bài sau, hiện cuối trang kèm link
  blocks: [Block]
}
```

Mỗi mục có thể có `teach: [md]` ở cấp file: lời giới thiệu của giáo viên trên trang mục lục (dạng lộ trình).

Mọi block có `kind`; có thể có `title`, `core: true` (thuộc phần lõi, hiện khi bật "Trước khi viết"), `source: "supplement"` (chỉ ghi chú nguồn trong dữ liệu, không hiển thị).

| kind | Trường | Hiển thị |
|---|---|---|
| `text` | `md` | Một đoạn văn |
| `list` | `items: [md]` | Danh sách gạch đầu dòng |
| `steps` | `items: [{title, md}]` | Danh sách đánh số, tiêu đề đậm |
| `table` | `columns`, `rows` | Bảng; trên điện thoại cuộn ngang |
| `phrases` | `items: [{en, vi, example?, note?, heavy?, tags?}]` | Thẻ cụm từ. `heavy: true` hiện badge "nặng"; `tags` hiện nhãn nhỏ |
| `frames` | `items: [{frame, example?, note?}]` | Khung câu (chữ đơn cách), ví dụ bên dưới |
| `pitfalls` | `items: [{wrong, right, why}]` | ✗ sai → ✓ đúng → lý do |
| `essay` | `prompt`, `figure?`, `data?`, `paragraphs: [{label, en}]`, `note?` | Đề bài, hình đề bài (SVG), số liệu, các đoạn có nhãn, số từ, ghi chú phân tích |

`figure.type`: `line` (`x`, `series: [{name, values}]`, `yMax?`, `projectFrom?`: chỉ số mốc đầu tiên là dự báo, vẽ nét đứt), `pie` (`categories`, `pies: [{name, values}]`, giá trị là %), `hbar` (`categories`, `series`, `unit?`, `xMax?`), `table` (`columns`, `rows`), `multi` (`charts: [figure]`), `process` (`steps: [{label, sub?}]`), `cycle` (`steps: [{label, sub?, next?}]`), `map` (`panels: [{title, items}]`, toạ độ 300x240), `image` (`src`: file trong `img/`, `title`, `alt`). Số liệu trong `figure` phải khớp bài mẫu.
| `checklist` | `items: [md]` | Ô tick (chỉ trong phiên, không lưu) |
| `scale` | `levels: [{label, words}]`, `note?` | Thang ngang từ nhỏ đến lớn |
| `links` | `items: [{label, section, page}]` hoặc `[{label, url, source?}]` | Liên kết sang trang khác, hoặc ra web ngoài (`url` bắt đầu bằng `https://`) |
| `teach` | `items: [md]` hoặc `md` | Giáo viên đứng cạnh bảng và viết lên bảng: mỗi đoạn hiện ra như phấn viết. Nên viết 2–3 đoạn ngắn: cái gì, vì sao (kèm ví dụ nhỏ), cách dùng |
| `compare` | `bad`, `good` (chuỗi; `\n` tách đoạn), `notes?: [md]`, `prompt?`, `badLabel?`, `goodLabel?` | Ví dụ chưa tốt → bản sửa → ghi chú chẩn đoán |
| `anatomy` | `parts: [{role, text, note, br?}]`, `intro?` | Giải phẫu bài: mỗi câu tô màu theo vai trò; nút "Giảng câu tiếp" đi qua từng câu và hiện lời giảng. `br: true` mở đoạn mới |
| `chain` | `items: [{label, md?}]`, `note?` | Các bước nối bằng mũi tên, hiện lần lượt |
| `part` | `title`, `md?` | Một **Bước** lớn của bài giảng (Bước 1, 2…). Trang có `part` thì mục lục chỉ liệt kê các bước, tiêu đề khối con không đánh số |
| `prompts` | `items: [{type?, q, note?}]` | Đề mẫu dạng tờ đề, có nhãn dạng; `*…*` trong đề hiện màu nhấn (dùng cho instruction) |
| `mcq` | `q`, `options: [md]`, `answer` (chỉ số từ 0), `explain` | Câu hỏi "Thử ngay": bấm chọn để xem đúng sai và giải thích |

Khối `essay` không có `paragraphs` (mảng rỗng) chỉ hiện đề bài và hình: dùng cho bước "Đề mẫu" ở đầu trang.

Bài mẫu IELTS luôn đi theo bộ ba khối liền nhau: `essay` band 7 → `essay` band 8 → `table` *Vì sao hai bản khác band*. Hai bài giữ cùng bố cục và ý; chỗ khác nhau viết `**in đậm**((n))`, với `n` khớp số trong bảng. Đề và hình chỉ đặt ở bài band 7. `anatomy` (nếu có) giảng bản band 8.

Phần **Mẫu câu** của mỗi trang dạng đề mở bằng khối `frames` *Khung cả bài* (`core: true`): mỗi thẻ là một đoạn, `note` ghi đoạn đó làm việc gì. Các câu lẻ đặt sau, trong *Khung câu* và *Mẫu câu bổ sung*.

Trang dạng đề đi theo một mạch cố định bằng các khối `part`: **Đề mẫu → Hướng tư duy → từng dạng con → Dàn ý và bài mẫu → Mẫu câu → Lỗi thường gặp và tự kiểm tra**.

Markdown bổ sung: `==chữ==` tô sáng (trong `compare`: gạch sóng đỏ ở bản chưa tốt, nền xanh ở bản tốt), `((1))` chèn số tròn để khớp với `notes`.

Các khối bài giảng (`teach`, `compare`, `anatomy`, `chain`, `mcq`) không đánh `core`, nên tự ẩn khi bật **Trước khi viết**: chế độ này vẫn là bản ôn nhanh phần lõi. Chuyển động (hiện dần, biểu đồ tự vẽ, thanh tiến độ đọc) tắt khi hệ điều hành bật giảm chuyển động, và luôn hiện đầy đủ khi in.

Các trường chữ hỗ trợ markdown tối giản: `**đậm**`, `*nghiêng*`. HTML trong dữ liệu được hiện nguyên dạng chữ (đã escape).

Gặp `kind` hoặc trường lạ, web hiện nội dung dạng chữ đơn giản và ghi cảnh báo `[Ôn Writing] ...` ra console (F12), không làm hỏng trang.

## Thêm trang mới

1. Mở file của mục, vd `data/task1.json`.
2. Thêm một object vào `pages` với `id` chưa dùng và `group` có trong `groups` (muốn nhóm mới thì thêm vào `groups`; thứ tự trong `groups` là thứ tự trên thanh bên).
3. Thêm các block. Đánh `"core": true` cho các block cần liếc trước khi viết.
4. Chạy thử cục bộ (bên dưới), mở trang mới, xem console không có cảnh báo.

Thêm một mục mới (file JSON thứ tư): tạo `data/<id>.json` và thêm một dòng `{ id: '<id>', short: '<tên ngắn>' }` vào mảng `SECTIONS` đầu `app.js`. Muốn màu nhấn riêng thì thêm biến màu trong `style.css` (tìm `--c-gre`).

## Tính năng

- Đánh số tự động theo thứ tự `groups` và `pages`: nhóm 1, 2…; trang 1.1, 1.2…; mục có tiêu đề trong trang 1.1.1… Trang có từ 3 mục trở lên hiện khung *Trong trang này*. `intro` của nhóm hiện dưới tiêu đề nhóm ở trang mục lục.
- Điều hướng: thanh trên chuyển mục, thanh bên theo nhóm (trên điện thoại là menu gập), nút trang trước / sau. Đường dẫn dạng `#/task1/change-over-time`.
- Tìm kiếm (biểu tượng kính lúp hoặc phím `/`): tìm trong `en`, `vi`, `frame`, `example`, `wrong`, `right` và tiêu đề trang của cả 3 mục; gõ có dấu hay không dấu đều được.
- Tự kiểm tra: ẩn `en` của cụm từ và `frame` của khung câu, ví dụ hiện ở dạng đã che chỗ trùng với đáp án (nếu không che được thì ẩn ví dụ). Bấm vào thẻ để xem đáp án.
- Trước khi viết: công tắc trên mỗi trang, chỉ hiện block `core: true`.
- In (Ctrl+P): bản in gọn, ẩn điều hướng và công tắc, luôn hiện đáp án. Bật "Trước khi viết" trước khi in để có cheat sheet chỉ gồm phần lõi.

## Chạy thử cục bộ

Trình duyệt chặn `fetch` khi mở file trực tiếp, nên cần một máy chủ tĩnh:

```
cd writing-reference
python -m http.server 8000
```

rồi mở http://localhost:8000.

## Cập nhật web

Sửa file, rồi:

```
git add -A
git commit -m "Cập nhật nội dung"
git push
```

GitHub Pages tự cập nhật sau khoảng 1 phút.
