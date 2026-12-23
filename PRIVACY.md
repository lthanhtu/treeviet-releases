# Chính sách quyền riêng tư — TreeViet

*Cập nhật: 23/12/2026*

**TreeViet không thu thập, không lưu trữ và không gửi dữ liệu của bạn cho Nhà phát hành.** Ứng dụng không có telemetry, không thống kê sử dụng (analytics), không gửi báo cáo lỗi tự động, không quảng cáo và không theo dõi. TreeViet không có máy chủ riêng để nhận dữ liệu của bạn.

## Dữ liệu nằm trên máy của bạn
Mọi dữ liệu do ứng dụng tạo ra chỉ được lưu trên máy của bạn và bạn có thể xoá bất kỳ lúc nào:
- Hồ sơ (profiles), cài đặt, danh sách repository gần đây và workspace.
- SSH config riêng của từng hồ sơ và token tài khoản HTTPS (lưu trong tệp chỉ tài khoản người dùng trên máy đọc được).
- Key bản quyền và email kích hoạt — được **kiểm tra ngay trên máy**, không gửi đi đâu.
- API key cho tính năng AI (nếu bạn nhập) — trong tệp riêng chỉ tài khoản người dùng trên máy đọc được; chỉ gửi tới nhà cung cấp AI tương ứng.
- Bộ nhớ đệm avatar.

Ứng dụng không đọc hay gửi nội dung mã nguồn của bạn đi đâu ngoài các thao tác Git do chính bạn thực hiện.

## Các kết nối mạng (đều do bạn chủ động, đi thẳng tới dịch vụ bạn dùng)
| Khi nào | Kết nối tới | Gửi gì |
|---|---|---|
| Fetch / pull / push / clone, tự động fetch (có thể tắt) | Máy chủ Git của repository (GitHub, GitLab…) | Như lệnh `git` thông thường, dùng thông tin đăng nhập của bạn |
| Hiển thị avatar tác giả (có thể tắt trong Cài đặt) | GitHub / GitLab của repository; Gravatar | Email tác giả commit (tới GitHub/GitLab, kèm thông tin đăng nhập HTTPS mà git trên máy đã lưu cho chính máy chủ đó, nếu có — để đọc được repository riêng tư); mã băm SHA-256 của email (tới Gravatar) |
| Bạn mở tab PR (Pull request & issue, bản Pro) hoặc tạo / sửa pull request, tạo issue | API của máy chủ repository (GitHub, GitLab, Bitbucket, Gitea / Forgejo, Azure DevOps) | Yêu cầu đọc danh sách / chi tiết; tiêu đề và mô tả bạn nhập khi tạo hoặc sửa; kèm đăng nhập bạn đã có sẵn cho chính máy chủ đó (tài khoản trong hồ sơ hoặc thông tin HTTPS mà git đã lưu), nếu có |
| Bạn thêm tài khoản và bấm "Kiểm tra" token | API của nhà cung cấp bạn chọn | Token bạn nhập, chỉ để xác minh |
| Bạn bấm ✨ (viết commit message bằng AI) | AI bạn chọn: công cụ dòng lệnh đã cài trên máy (Claude Code, Codex, Gemini CLI — chạy trên máy bạn và gửi tới nhà cung cấp của công cụ đó theo chính sách của họ), hoặc API Anthropic / API tương thích OpenAI bằng key của bạn | Các thay đổi đã stage (diff, danh sách tệp, bỏ qua tệp lock) và tiêu đề 10 commit gần đây; API key của bạn chỉ tới chính nhà cung cấp đó |
| Bạn nhờ AI giải quyết conflict | AI bạn đã chọn (như dòng trên) | Đường dẫn file, tên hai nhánh, các đoạn conflict (ours / base / theirs) và tối đa 20 dòng xung quanh mỗi đoạn |
| Bạn bấm mở một liên kết | Trình duyệt của bạn | — |

Các dịch vụ trên (GitHub, GitLab, Gravatar…) có chính sách quyền riêng tư riêng của họ.

## Form đánh giá (tự nguyện, ngoài ứng dụng)
Nhà phát hành có một Google Form để bạn đánh giá TreeViet và nhận key Pro 6 tháng. Chỉ khi **bạn tự mở và điền** form: Google Forms lưu email (đã xác minh qua tài khoản Google của bạn) và câu trả lời vào một Google Sheet riêng tư của tài khoản TreeViet; email chỉ dùng để gửi key qua mail và câu trả lời chỉ dùng để cải thiện sản phẩm, không chia sẻ cho bên thứ ba. Việc lưu trữ do Google thực hiện theo chính sách của Google. Ứng dụng không gửi gì tới form; key nhận được vẫn được kiểm tra ngay trên máy.

## Liên hệ
gittreeviet@gmail.com

---

# Privacy Policy — TreeViet

**TreeViet does not collect, store or send your data to the Publisher.** There is no telemetry, no usage analytics, no automatic crash reporting, no ads and no tracking. TreeViet operates no server that receives your data.

All data the app creates (profiles, settings, recent repositories, workspaces, per-profile SSH config and HTTPS tokens, the license key and activation email, AI API keys you enter (private file), avatar cache) stays on your device. License keys are verified locally.

The app only connects to services you use, when you use them: your Git remotes (fetch/pull/push/clone, optional auto-fetch); GitHub/GitLab and Gravatar for author avatars (optional — sends commit author emails, with the HTTPS credential git already stores for that same host if any, / a SHA-256 email hash); the API of the repository's host (GitHub, GitLab, Bitbucket, Gitea / Forgejo, Azure DevOps) when you use the PR tab (Pro) — reading pull requests and issues, and sending the title and description you type when you create or edit one, with a sign-in you already have for that host if any; a provider's API when you verify an account token; the AI you choose when you click ✨ to write a commit message — a command-line tool installed on your machine (Claude Code, Codex, Gemini CLI; it runs locally and talks to its own provider under that provider's terms) or the Anthropic / an OpenAI-compatible API with your key — sending the staged changes (diff and file list, lock files left out) and the last 10 commit subjects; and the AI you chose when you ask it to resolve a conflict — the file path, the two branch names, the conflicted parts (ours / base / theirs) and up to 20 lines around each; your browser when you open a link.

Contact: gittreeviet@gmail.com
