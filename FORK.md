# Fork VNPT của orca-telegram-bridge

Fork của [drecchia/orca-telegram-bridge](https://github.com/drecchia/orca-telegram-bridge), tự maintain.

- Nhánh `vnpt`: bản upstream đã release (tag `vX.Y.Z`) cộng các patch dưới đây. `main` giữ nguyên theo upstream.
- Tag: `vX.Y.Z-vnpt.N`, version cùng giá trị trong `orca-plugin.json`. Orca đặt plugin key theo chủ repo: cài từ fork ra `devtdq1701.telegram-bridge`, là plugin khác `drecchia.telegram-bridge`. Cấu hình (token, allowlist, roles) không tự sang; phải tắt bản cũ (hai bản cùng token sẽ tranh getUpdates) và chuyển `~/.config/orca/plugins-data/drecchia.telegram-bridge/` sang thư mục của key mới hoặc nhập lại.

## Patch

1. Bot được gửi file `.zip` lên Telegram (`src/outbound-media.ts`, `DOCUMENT_CONTENT_TYPES`). Không mở `.pfx/.p12/.key`: muốn gửi thì zip lại.
2. Dòng đầu tin gửi Orca bot có tên role người gửi: `(@x, role Member, chat …)` (`src/orca-bridge.ts`, `roleLabel`). SOUL.md viết luật quyền theo role thay vì theo tên.
3. Trong group, `/start` trơn (không `@bot`) bị bỏ qua để bot khác cùng group (bot EOF tĩnh) xử lý; `/start@<bot này>` vẫn trả lời (`src/worker.ts`, `groupMessageText`).

## Lên bản upstream mới

```sh
git fetch upstream --tags
git switch vnpt && git rebase --onto vX.Y.Z vOLD vnpt   # vOLD: tag upstream đang làm gốc
orca-ide plugin test . && ORCA=orca-ide .github/scripts/typecheck.sh
# sửa "version" trong orca-plugin.json thành X.Y.Z-vnpt.1, commit, tag, push
```

## Cài lên máy chạy Orca

```sh
orca plugin install devtdq1701/orca-telegram-bridge@vX.Y.Z-vnpt.N   # lần 2 kèm --approve <fingerprint>
```
