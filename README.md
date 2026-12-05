# Claude + Copilot workflow

Claude soạn task và review; GitHub Copilot coding agent viết code.

1. Thêm secret `ANTHROPIC_API_KEY` (Settings → Secrets → Actions) và cài Claude GitHub App.
2. Nhờ Claude soạn issue theo form "Task (giao cho Copilot)".
3. Gán issue cho Copilot; Copilot mở PR.
4. Bấm "Approve and run workflows" trên PR; Claude review tự chạy.
5. Sửa theo review rồi merge.
