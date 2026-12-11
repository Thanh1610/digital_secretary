---
name: thu-ky-so
description: Thư Ký Số — biến file ghi âm cuộc họp hoặc cuộc trò chuyện thành bản chép lời (do Gemini chép qua Antigravity CLI `agy`) và báo cáo có phương án xử lý theo khung cố định. Dùng skill này mỗi khi người dùng gửi hoặc nhắc tới file ghi âm/âm thanh (mp3, m4a, wav, ogg, aac, opus, mp4...), hoặc nói "xử lý ghi âm này", "chỉ chép lời", "chép lời", "xuất word", "so với lần trước", "báo cáo cuộc họp", "biên bản họp", kể cả khi họ chỉ đính kèm file âm thanh mà không nói gì thêm.
---

# Thư Ký Số

Biến file ghi âm thành `chep_loi.md` (bản chép lời), `bao_cao.md` (báo cáo nội bộ có phương án xử lý) và `bien_ban.md` (biên bản họp theo mẫu công ty).

## Phân vai

| Vai | Ai | Nhiệm vụ |
|---|---|---|
| Người dùng | Con người | Gửi file ghi âm (thường qua Orca mobile), đọc báo cáo, ra quyết định cuối cùng |
| Điều phối viên + Phân tích | Claude | Nhận file, gọi Gemini chép lời, kiểm tra bản chép, phân tích, viết báo cáo, lưu trữ |
| Người chép lời | Gemini (qua `agy`) | Chỉ nghe file âm thanh và chép lại nguyên văn |

Claude không nghe được âm thanh nên Gemini lo phần nghe. Claude lo phần phân tích để báo cáo luôn theo một khung cố định và để tiết kiệm hạn mức Gemini. Vì vậy đừng nhờ Gemini tóm tắt hay phân tích, và đừng tự "chép lời" từ suy đoán.

## Lệnh tắt

- **"xử lý ghi âm này"** (hoặc chỉ gửi file ghi âm): chạy đủ 6 bước.
- **"chỉ chép lời"**: dừng sau Bước 4.
- **"xuất word"**: tạo `bao_cao.docx` từ `bao_cao.md` và `bien_ban.docx` từ `bien_ban.md` trong thư mục cuộc họp gần nhất (hoặc cuộc họp người dùng chỉ định). Người dùng chỉ nói một trong hai ("xuất word biên bản") thì chỉ xuất file đó.
- **"làm biên bản"**: chỉ tạo `bien_ban.md` (Bước 5b) cho cuộc họp đã có `chep_loi.md`.
- **"so với lần trước"**: đối chiếu với báo cáo gần nhất trong `D:\workspace\digital_secretary\thu-ky-so\`, chỉ ra việc nào đã xong, việc nào còn tồn. Chỉ dựa vào nội dung hai báo cáo/bản chép; việc nào không được nhắc lại thì ghi "không thấy nhắc tới", đừng tự kết luận là đã xong.

## Quy trình

### Bước 1. Nhận và lưu file

1. Tìm file đính kèm người dùng vừa gửi. File từ Orca mobile thường nằm trong thư mục đính kèm của phiên (ví dụ `%APPDATA%\orca\agent-session-attachments`). Không thấy file, hoặc có nhiều file mà không rõ file nào, thì hỏi lại; đừng đoán.
2. Tạo thư mục riêng: `D:\workspace\digital_secretary\thu-ky-so\YYYY-MM-DD_ten-ngan\` (ngày hôm nay, tên ngắn không dấu, nối bằng gạch ngang). Chưa rõ tên cuộc họp thì đặt tạm `cuoc-hop` và nói cho người dùng biết; nếu thư mục đã tồn tại thì thêm hậu tố `-2`, `-3`... thay vì ghi đè.
3. Copy (không di chuyển) file vào thư mục đó, đổi tên thành `ghi_am.<đuôi gốc>`.
4. Khi gọi Gemini, thư mục chỉ chứa file ghi âm. Lý do: Gemini đọc cả thư mục, file khác (bản chép cũ, báo cáo) có thể bị nó "chép lại" thay vì nghe thật.

### Bước 2. Kiểm tra độ dài

ffmpeg/ffprobe nằm ở `D:\apps\ffmpeg\bin`. Nếu lệnh `ffmpeg` chưa có trong PATH của phiên thì gọi bằng đường dẫn đầy đủ.

Đo độ dài (giây):

```powershell
& 'D:\apps\ffmpeg\bin\ffprobe.exe' -v error -show_entries format=duration -of csv=p=0 ghi_am.m4a
```

- Dưới khoảng 15 phút: gửi nguyên file.
- Dài hơn: cắt thành các đoạn 10–15 phút, mỗi đoạn gối 5 giây lên đoạn trước để không mất câu nói ở chỗ cắt. Ví dụ đoạn 15 phút, bước nhảy 895 giây:

```powershell
$ff = 'D:\apps\ffmpeg\bin\ffmpeg.exe'; $src = 'ghi_am.m4a'; $ext = [IO.Path]::GetExtension($src)
$duration = [double](& 'D:\apps\ffmpeg\bin\ffprobe.exe' -v error -show_entries format=duration -of csv=p=0 $src)
$len = 900; $step = 895; $i = 1
for ($start = 0; $start -lt $duration; $start += $step) {
  & $ff -v error -ss $start -t $len -i $src -c copy ('ghi_am_{0:d2}{1}' -f $i, $ext); $i++
}
```

  Nếu `-c copy` lỗi với định dạng đó thì bỏ `-c copy` để ffmpeg mã hóa lại. Ghi lại mốc bắt đầu của từng đoạn (0, 895, 1790... giây) để quy đổi mốc thời gian ở Bước 4.
- Sau khi cắt, file gốc và các đoạn cùng nằm trong thư mục (đều là ghi âm nên không vi phạm quy tắc ở Bước 1). Mỗi lần gọi Gemini, nêu đúng tên đoạn cần nghe trong prompt.
- Không có ffmpeg: gửi nguyên file và báo người dùng rằng file dài có thể bị chép thiếu.

### Bước 3. Gọi Gemini chép lời

Chạy trong thư mục cuộc họp, mỗi đoạn một lần, lần lượt (không song song, để tiết kiệm hạn mức và dễ dừng khi lỗi):

```
agy -p "<PROMPT CHÉP LỜI>" --model gemini-4-neon-medium --print-timeout 600s
```

PROMPT CHÉP LỜI — dùng nguyên văn, chỉ thay tên file:

> Nghe file <tên file> trong thư mục này. Chỉ chép lại NGUYÊN VĂN bằng tiếng Việt, không tóm tắt, không phân tích, không tạo file. Định dạng mỗi lượt nói trên một dòng: [phút:giây] Người 1/Người 2/...: nội dung. Giữ nguyên số liệu, tên riêng, tên sản phẩm. Chỗ nào nghe không rõ thì ghi [không nghe rõ], tuyệt đối không đoán. Nếu không nghe được file thì trả lời đúng một câu: KHÔNG NGHE ĐƯỢC FILE.

Xử lý kết quả:

- Gemini trả lời "KHÔNG NGHE ĐƯỢC FILE" hoặc báo lỗi: dừng, báo người dùng kèm nguyên văn thông báo lỗi. Không tự chép lời, không bịa nội dung, không thử lại liên tục.
- `agy` hỏi xác nhận quyền: dừng và báo người dùng (chế độ tự động không chạy được trên Windows 10).
- Kết quả trông như bản tóm tắt thay vì chép nguyên văn (quá ngắn so với độ dài ghi âm, không có mốc thời gian): báo người dùng, hỏi có chạy lại không.
- Nếu Gemini lỡ tạo file trong thư mục: không xóa, chỉ báo người dùng.
- So mốc thời gian cuối với độ dài file đo ở Bước 2. Gemini hay ghi mốc vượt quá độ dài thật (đã gặp ở 2/2 file đầu tiên); khi đó ghi chú ở đầu `chep_loi.md` rằng mốc thời gian chỉ để tham khảo thứ tự.
- Một lượt nói rất dài (vài phút) bị chép thành một khối có thể đã bị rút gọn: đánh dấu `[cần kiểm tra]` để người dùng nghe lại nếu cần dùng làm văn bản chính thức.

### Bước 4. Kiểm tra bản chép

1. Ghép các đoạn theo thứ tự. Cộng mốc bắt đầu của từng đoạn vào mốc thời gian để thành thời gian tính từ đầu ghi âm. Bỏ phần trùng ở chỗ gối 5 giây.
2. Nhãn "Người 1/Người 2" có thể bị đổi giữa các đoạn vì Gemini đánh số lại từ đầu. Nếu không chắc ai là ai sau chỗ nối, giữ nguyên nhãn và ghi chú `[cần kiểm tra: nhãn người nói có thể đổi giữa các đoạn]`.
3. Lưu thành `chep_loi.md`.
4. Đánh dấu chỗ nghi ngờ (số liệu vô lý, câu cụt, tên lạ) bằng `[cần kiểm tra]` ngay cạnh chỗ đó. Không tự sửa nội dung — bản chép là bằng chứng gốc, người dùng mới là người đối chiếu với ghi âm.

Với lệnh "chỉ chép lời": dừng ở đây, báo đường dẫn `chep_loi.md` và số chỗ `[không nghe rõ]` / `[cần kiểm tra]`.

### Bước 5. Phân tích và viết báo cáo

Lưu thành `bao_cao.md`, theo đúng khung sau:

```markdown
# Báo cáo: <tên cuộc họp> – <ngày>

## Tóm tắt
(3–5 câu: họp về việc gì, kết luận chính)

## Vấn đề được nêu
- Vấn đề – nguyên nhân (nếu có nói) – ai nêu

## Quyết định đã chốt
- Chỉ ghi những gì thực sự được chốt trong cuộc họp

## Việc cần làm
| Việc | Ai làm | Hạn | Ghi chú |

## Phương án xử lý gợi ý
- Gợi ý của AI cho các vấn đề CHƯA được giải quyết, ghi rõ "Gợi ý – cần người quyết định"
- Mỗi gợi ý: cách làm, lợi ích, rủi ro

## Điểm cần làm rõ
- Những chỗ [không nghe rõ] / [cần kiểm tra], câu hỏi còn bỏ ngỏ
```

Cách điền:

- Mọi thông tin phải có trong `chep_loi.md`. Nếu bản chép không nói ai làm hay hạn nào, ghi "chưa nêu" thay vì suy ra.
- "Quyết định đã chốt" chỉ gồm điều được đồng ý rõ ràng; điều mới chỉ được đề xuất hoặc còn tranh luận thì thuộc "Vấn đề được nêu" hoặc "Điểm cần làm rõ".
- Dùng nhãn người nói đúng như bản chép (Người 1, Người 2) trừ khi tên thật xuất hiện trong lời nói hoặc người dùng cho biết.
- Thông tin dựa trên chỗ `[cần kiểm tra]` thì mang theo dấu đó vào báo cáo.
- Mục nào không có nội dung thì ghi "Không có", đừng bỏ mục.

### Bước 5b. Lập biên bản họp

Đọc `references/mau-bien-ban.md` rồi lưu `bien_ban.md` đúng khung trong đó (mẫu biên bản của MatureX Group).

Khác với báo cáo: biên bản là văn bản chính thức để ký, nên chỉ ghi nhận những gì diễn ra trong cuộc họp, không có gợi ý của AI. Mọi trường không có trong bản chép (số biên bản, giờ, thành phần, họ tên đầy đủ, thư ký, chủ tọa) để `[....]` cho người dùng điền; đừng suy họ tên đầy đủ từ tên gọi.

Bỏ qua bước này khi ghi âm không phải cuộc họp (ví dụ một người đọc cho người khác ghi, phỏng vấn, trò chuyện riêng); khi đó nói rõ lý do và hỏi người dùng có vẫn muốn lập biên bản không.

### Bước 6. Trả kết quả

Trả lời ngắn, đọc được trên điện thoại:

- Phần Tóm tắt
- Bảng Việc cần làm
- Đường dẫn thư mục cuộc họp, và các trường trong biên bản đang để trống cần người dùng điền
- Nếu có: cảnh báo (file dài không cắt được, nhiều chỗ không nghe rõ...)

Không dán toàn bộ bản chép lời vào tin nhắn trừ khi được yêu cầu. Chỉ xuất file Word khi được yêu cầu.

## Nguyên tắc

- **Không bịa.** Báo cáo chỉ có giá trị khi người đọc tin được rằng mọi dòng đều truy về bản chép. Suy luận hay đề xuất phải ghi rõ là gợi ý.
- **Con người quyết định.** AI chỉ đề xuất; không tự gửi báo cáo hay giao việc cho ai khác.
- **Bảo vệ dữ liệu.** Ghi âm thường chứa thông tin nội bộ và giọng nói của người khác: không gửi ghi âm hoặc bản chép lời đến bất kỳ dịch vụ nào ngoài Gemini (`agy`); không tự xóa file, chỉ xóa khi người dùng yêu cầu; nhắc người dùng xin phép người tham gia nếu đó là cuộc họp với khách.
- **Gemini chỉ chép lời**, để tiết kiệm hạn mức.
- **Gặp lỗi thì dừng và báo**, kèm thông báo lỗi gốc. Không thử lại liên tục.
