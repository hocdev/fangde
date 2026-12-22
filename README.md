# Fangde Desktop OS — GitHub Actions Build (Bản mới nhất)

Repository này chứa GitHub Actions workflow để build, kiểm thử và (tuỳ chọn) xuất bản container image bản mới nhất của **Fangde Desktop OS** dựa theo hướng dẫn từ [distrotwin/fangde](https://github.com/distrotwin/fangde).

## Thông tin bản mới nhất (`tiger`)

Theo tài liệu upstream:

- **Dòng hiện hành mới nhất:** `tiger` — nền `Debian NFSDesktop 11 (bullseye)`, `glibc 2.31`, `gcc 10.2.1` (cập nhật 2025-10; hai dòng cũ `v3.1` và `panda` đã ngừng cập nhật).
- **Kiến trúc hỗ trợ:** `amd64` và `arm64` (`loongarch64` của Fangde dùng ABI old-world nên không thể build trên GitHub-hosted runner).
- **3 gói ảnh (tier):**
  - `tiger-micro`: rootfs tối thiểu (không có `apt`)
  - `tiger-base`: có thêm `apt`, `python3`, `systemd`, `curl`, ...
  - `tiger-devel`: có thêm `gcc`, `g++`, `make`, `dpkg-dev` (tag `latest` trỏ tới `tiger-devel`)
- **Cơ chế build:** sử dụng dữ liệu nguồn đã chốt SHA256 (`ghcr.io/distrotwin/scratch:nfsdesktop-11-*`) qua `buildkit/tools/srcdata-fetch.sh` và tự bootstrap 2 giai đoạn (`METHOD=selfhost`) qua `buildkit/build/build-selfhost.sh` cùng container builder `dosb`.

## Cách sử dụng

1. Đẩy thư mục này lên repository GitHub của bạn:
   ```bash
   git init
   git add .
   git commit -m "Add GitHub Actions workflow to build latest Fangde (tiger)"
   git branch -M main
   git remote add origin <URL_REPO_CUA_BAN>
   git push -u origin main
   ```
2. Vào tab **Actions** → chọn **Build Fangde Latest (tiger)** → nhấn **Run workflow**.
3. Tuỳ chọn các tham số đầu vào:
   - `distro`: mặc định `tiger` (bản mới nhất).
   - `arches`: `both` (`amd64` + `arm64`), `amd64`, hoặc `arm64`.
   - `tiers`: `all` (`micro`, `base`, `devel`) hoặc chọn lẻ 1 tier.
   - `use_arm_runner`: mặc định `true` (dùng runner ARM64 native `ubuntu-22.04-arm`, miễn phí cho public repo). Nếu repo là **private** và không có ARM runner, đặt thành `false` để build `arm64` qua QEMU trên `ubuntu-22.04`.
   - `run_tests`: mặc định `true` — chạy smoke test, build ABI gate và chạy bộ `buildkit/test/verify.sh` + xuất báo cáo trên trang Summary.
   - `publish`: mặc định `false` — bật `true` để đẩy ảnh & multi-arch manifest list lên `ghcr.io/<owner>/fangde`.
   - `upstream_ref`: mặc định `main` — luôn tự động lấy cấu hình và submodule `buildkit` mới nhất từ `distrotwin/fangde`.

## Sản phẩm đầu ra

- **Artifacts:** mỗi ảnh build xong được nén thành `image.tar.zst` (`img-tiger-<arch>-<tier>`) lưu 7 ngày; báo cáo kiểm thử (`report-tiger`) lưu 30 ngày.
- **GHCR (khi bật `publish=true`):**
  - `ghcr.io/<owner>/fangde:tiger-micro`, `:tiger-base`, `:tiger-devel`
  - `ghcr.io/<owner>/fangde:tiger` và `:latest` (trỏ tới `tiger-devel`)
  - Tag cố định theo ngày commit: `ghcr.io/<owner>/fangde:tiger-<tier>-<YYYYMMDD>`
