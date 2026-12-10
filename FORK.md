# Fork VNPT của orca-telegram-bridge

Fork của [drecchia/orca-telegram-bridge](https://github.com/drecchia/orca-telegram-bridge), tự maintain.

- Nhánh `vnpt`: bản upstream đã release (tag `vX.Y.Z`) cộng các patch dưới đây. `main` giữ nguyên theo upstream.
- Tag: `vX.Y.Z-vnpt.N`, version cùng giá trị trong `orca-plugin.json`. Plugin key vẫn là `drecchia.telegram-bridge`, nên cài từ fork thay thế bản cũ và giữ cấu hình bridge.

## Patch

1. Bot được gửi file `.zip` lên Telegram (`src/outbound-media.ts`, `DOCUMENT_CONTENT_TYPES`). Không mở `.pfx/.p12/.key`: muốn gửi thì zip lại.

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
