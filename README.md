# Zalux Releases

Kênh phát hành công khai của **Zalux** — chỉ chứa bộ cài đặt, bản portable và manifest tự động cập nhật (không chứa mã nguồn).

## Tải bản mới nhất

- Trang phát hành mới nhất: https://github.com/xxquachtheanhxx/zalux-r-releases/releases/latest
- Tệp phát hành gồm:
  - Bộ cài đặt Windows (x64): `Zalux-Setup-x64.exe`
  - Bản portable Windows (x64): `zalux-r-windows-x64.zip`
  - Manifest tự cập nhật: `latest.json`
  - Tổng kiểm SHA-256: `SHA256SUMS.txt`

## Manifest tự động cập nhật

```text
https://github.com/xxquachtheanhxx/zalux-r-releases/releases/latest/download/latest.json
```

## Xác thực bảo mật

Trình tự cập nhật trong **Zalux** chỉ chấp nhận gói cài đặt qua HTTPS từ kho phát hành này và xác thực đủ 2 lớp trước khi cài đặt:

1. **SHA-256** khớp với giá trị khai báo trong `latest.json` và `SHA256SUMS.txt`.
2. **Chữ ký số Ed25519** được ký trên chuỗi hex SHA-256 (chữ thường) và đối chiếu bằng khoá công khai nhúng sẵn khi biên dịch (`ZALUX_UPDATER_PUBKEY`):

```text
F+r0loIZyMVmGqLR1pHPO7MHRyP2xdvRnIxBphjdxFg=
```

## Giấy phép

Phân phối theo giấy phép **GPL-3.0-only**. Các bản phát hành có kèm FFmpeg tĩnh tuân thủ GPLv3 (xem tệp `FFMPEG-LICENSE.txt` đi kèm trong gói phát hành).
