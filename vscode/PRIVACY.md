# Chính sách quyền riêng tư — TreeViet for Git (VS Code extension)

*Cập nhật: 23/12/2026*

**TreeViet không thu thập, không lưu trữ và không gửi dữ liệu của bạn cho Nhà phát hành.** Extension không có telemetry, không thống kê sử dụng (analytics), không gửi báo cáo lỗi tự động, không quảng cáo và không theo dõi. Extension **không dùng telemetry của VS Code**. TreeViet không có máy chủ riêng để nhận dữ liệu của bạn.

## Dữ liệu nằm trên máy của bạn
Mọi dữ liệu do extension tạo ra chỉ được lưu trên máy chạy extension (với Remote SSH / WSL / container: máy đó) trong thư mục lưu trữ riêng mà VS Code cấp cho extension (global storage), và bị xoá khi bạn gỡ extension:
- Hồ sơ (profiles), cài đặt, danh sách repository gần đây, tab đang mở và workspace.
- SSH config riêng của từng hồ sơ và token tài khoản HTTPS (lưu trong tệp chỉ tài khoản người dùng trên máy đọc được).
- Key bản quyền và email kích hoạt — được **kiểm tra ngay trên máy**, không gửi đi đâu.
- API key cho tính năng AI (nếu bạn nhập) — trong tệp riêng chỉ tài khoản người dùng trên máy đọc được; chỉ gửi tới nhà cung cấp AI tương ứng.
- Bộ nhớ đệm avatar.

Extension không đọc hay gửi nội dung mã nguồn của bạn đi đâu ngoài các thao tác Git do chính bạn thực hiện.

## Các kết nối mạng (đều do bạn chủ động, đi thẳng tới dịch vụ bạn dùng)
| Khi nào | Kết nối tới | Gửi gì |
|---|---|---|
| Fetch / pull / push / clone, tự động fetch (có thể tắt) | Máy chủ Git của repository (GitHub, GitLab…) | Như lệnh `git` thông thường, dùng thông tin đăng nhập của bạn (credential helper, SSH agent; nếu cần, cơ chế đăng nhập Git sẵn có của VS Code) |
| Hiển thị avatar tác giả (có thể tắt trong Cài đặt) | GitHub / GitLab của repository; Gravatar | Email tác giả commit (tới GitHub/GitLab, kèm đăng nhập bạn đã có sẵn cho chính máy chủ đó, nếu có — tài khoản trong hồ sơ, thông tin HTTPS mà git trên máy đã lưu, hoặc tài khoản GitHub đã đăng nhập trong VS Code (chỉ github.com, lấy im lặng, không bao giờ hỏi đăng nhập) — để đọc được repository riêng tư); mã băm SHA-256 của email (tới Gravatar) |
| Bạn mở tab PR (Pull request & issue, bản Pro) hoặc tạo / sửa pull request, tạo issue | API của máy chủ repository (GitHub, GitLab, Bitbucket, Gitea / Forgejo, Azure DevOps) | Yêu cầu đọc danh sách / chi tiết; tiêu đề và mô tả bạn nhập khi tạo hoặc sửa; kèm đăng nhập bạn đã có sẵn cho chính máy chủ đó (như dòng avatar ở trên), nếu có. Khi chưa có, bạn có thể bấm "Đăng nhập GitHub (VS Code)" để dùng cơ chế đăng nhập GitHub của chính VS Code |
| Bạn tải / cập nhật submodule | Máy chủ Git của submodule | Như lệnh `git` thông thường; nếu submodule HTTPS trên github.com cần đăng nhập mà máy chưa có, tài khoản GitHub của VS Code được dùng một lần cho lệnh đó (VS Code có thể hỏi bạn đăng nhập) |
| Bạn thêm tài khoản và bấm "Kiểm tra" token | API của nhà cung cấp bạn chọn | Token bạn nhập, chỉ để xác minh |
| Bạn bấm ✨ (viết commit message bằng AI) | AI bạn chọn: công cụ dòng lệnh đã cài trên máy (Claude Code, Codex, Gemini CLI — chạy trên máy bạn và gửi tới nhà cung cấp của công cụ đó theo chính sách của họ), model AI của VS Code (ví dụ GitHub Copilot), hoặc API Anthropic / API tương thích OpenAI bằng key của bạn | Các thay đổi đã stage (diff, danh sách tệp, bỏ qua tệp lock) và tiêu đề 10 commit gần đây; API key của bạn chỉ tới chính nhà cung cấp đó |
| Bạn nhờ AI giải quyết conflict | AI bạn đã chọn (như dòng trên) | Đường dẫn file, tên hai nhánh, các đoạn conflict (ours / base / theirs) và tối đa 20 dòng xung quanh mỗi đoạn |
| Bạn bấm mở một liên kết | Trình duyệt của bạn | — |
| Bạn tạo phiên Agent | Công cụ dòng lệnh bạn chọn, chạy trong terminal của VS Code | Theo chính sách của công cụ đó — TreeViet không gửi gì |

Các dịch vụ trên (GitHub, GitLab, Gravatar…) có chính sách quyền riêng tư riêng của họ. Việc cài đặt và cập nhật extension do VS Code / chợ extension thực hiện theo chính sách của họ.

## Form đánh giá (tự nguyện, ngoài extension)
Nhà phát hành có một Google Form để bạn đánh giá TreeViet và nhận key Pro 6 tháng. Chỉ khi **bạn tự mở và điền** form: Google Forms lưu email (đã xác minh qua tài khoản Google của bạn) và câu trả lời vào một Google Sheet riêng tư của tài khoản TreeViet; email chỉ dùng để gửi key qua mail và câu trả lời chỉ dùng để cải thiện sản phẩm, không chia sẻ cho bên thứ ba. Việc lưu trữ do Google thực hiện theo chính sách của Google. Extension không gửi gì tới form; key nhận được vẫn được kiểm tra ngay trên máy.

## Liên hệ
TreeViet · gittreeviet@gmail.com

---

# Privacy Policy — TreeViet for Git (VS Code extension)

**TreeViet does not collect, store or send your data to the Publisher.** There is no telemetry, no usage analytics, no automatic crash reporting, no ads and no tracking. The extension **does not use VS Code's telemetry**. TreeViet operates no server that receives your data.

All data the extension creates (profiles, settings, recent repositories, open tabs, workspaces, per-profile SSH config and HTTPS tokens, the license key and activation email, AI API keys you enter (private file), avatar cache) stays on the machine the extension runs on, in the storage folder VS Code assigns to the extension, and is removed when you uninstall it. License keys are verified locally.

The extension only connects to services you use, when you use them: your Git remotes (fetch/pull/push/clone, optional auto-fetch — with your own credentials); GitHub/GitLab and Gravatar for author avatars (optional — sends commit author emails, with a sign-in you already have for that same host if any: the profile's account, the HTTPS credential git already stores, or the GitHub account signed in to VS Code (github.com only, read silently, never prompts) / a SHA-256 email hash); the API of the repository's host (GitHub, GitLab, Bitbucket, Gitea / Forgejo, Azure DevOps) when you use the PR tab (Pro) — reading pull requests and issues, and sending the title and description you type when you create or edit one, with the same existing sign-in as for avatars (or, when you click "Sign in to GitHub (VS Code)", VS Code's own GitHub sign-in); the submodule's Git server when you download / update submodules (an HTTPS github.com submodule that needs a sign-in git does not have uses the GitHub account of VS Code for that one command); a provider's API when you verify an account token; the AI you choose when you click ✨ to write a commit message — a command-line tool installed on your machine (Claude Code, Codex, Gemini CLI; it runs locally and talks to its own provider under that provider's terms), VS Code's language models (e.g. GitHub Copilot), or the Anthropic / an OpenAI-compatible API with your key — sending the staged changes (diff and file list, lock files left out) and the last 10 commit subjects; the AI you chose when you ask it to resolve a conflict — the file path, the two branch names, the conflicted parts (ours / base / theirs) and up to 20 lines around each; your browser when you open a link. Agent sessions run the command-line tool you choose in VS Code's terminal under that tool's own terms.

Contact: TreeViet · gittreeviet@gmail.com
