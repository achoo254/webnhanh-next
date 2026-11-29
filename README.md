# webnhanh-next

> **Đã dừng vận hành từ 29/11/2026.** `webnhanh.hoandat.com` và mọi site `*.hoandat.io.vn` trả `410 Gone`; máy chủ đã gỡ, các workflow CI/deploy đã bỏ. Repo giữ công khai để tham khảo; ai muốn có thể fork và phát triển tiếp theo giấy phép của repo.

**Web Nhanh** (`webnhanh.hoandat.com`): tạo website và đăng ra `https://<tên>.hoandat.io.vn`. Người không rành kỹ
thuật chọn mẫu và điền form; lập trình viên gán link git công khai hoặc upload zip mã nguồn, hệ thống build và phát
site tĩnh. Plan: `hoandat-app/plans/dattqh/261028-0944-trang-cua-toi/`.

Trước 28/10/2026 tên là Trang Của Tôi (`trang.hoandat.com`, repo `trang-next`, mọi tên nội bộ `trang`); tên miền cũ
chuyển hướng về `webnhanh.hoandat.com` (`docs/deployment-guide.md`, mục "Đổi tên sang Web Nhanh"). GitHub:
`achoo254/webnhanh-next`.

Đang có: hạ tầng phát site, app ở `webnhanh.hoandat.com` (đăng nhập bằng tài khoản hoandat.com), **tạo website từ tám
mẫu**: "Bán hàng nhận đơn", "Thiệp mời tiệc" (Giáng sinh, tất niên, tiệc công ty: ngày giờ, đếm ngược tự cập nhật mỗi ngày, địa
điểm kèm chỉ đường, dress code, lịch trình, **xác nhận tham dự** như thiệp cưới), "Thiệp sinh nhật" (lời chúc, ảnh, nút gửi lời chúc qua
Zalo, điện thoại, Facebook), "Trang link-in-bio" (ảnh bìa, ảnh đại diện, danh sách link, nút liên hệ), "Thiệp chúc Tết" (chọn lời chúc có sẵn hoặc tự viết, gửi lời chúc lại), "Thiệp cưới" (các lễ
kèm chỉ đường và "Thêm vào lịch" Google Calendar, ảnh, đếm ngược tới ngày cưới tự cập nhật mỗi ngày, bên tổ chức, bố mẹ
hai bên, chuyện tình, lễ của nhà trai/nhà gái, **xác nhận tham dự** gửi về app như đơn hàng kèm bên của khách, link mời
từng khách `?to=Tên&side=trai|gai` tạo trong trình sửa; năm kiểu, trong đó kiểu **Rạp phim** có bố cục riêng: thiệp như
một bộ phim, nền tối, khách chọn hồ sơ nhà trai/nhà gái, lịch công chiếu, các tập, đặt vé in ra vé), "Quán ăn,
cửa hàng" (thực đơn theo nhóm, giờ mở cửa, đặt bàn) và "Hồ sơ cá nhân" (link, mạng xã hội) (chọn mẫu, đặt địa chỉ, sửa chữ, thêm/bớt/xếp sản phẩm, tải ảnh, chọn màu, xem trước ngay trong
app, bấm Đăng, theo dõi từng bước và nhận link) và **nhận đơn**: website đăng ra có form đặt hàng (chạy cả khi trình
duyệt tắt JavaScript), chủ website xem đơn trong app (số đơn mới trên danh sách website, đánh dấu đã xử lý) và được báo
qua thông báo trên máy (Web Push) và tin nhắn bot trong app Chat; link dán vào Zalo, Facebook có ảnh xem trước; và **deploy cho lập trình viên**: dán link repo GitHub/GitLab công khai
(kiểm trước vài giây, không chạy code: framework, lệnh build, thư mục output, sửa được trước lần build đầu; monorepo mà
thư mục đã chọn không có framework thì liệt kê các package khai trong workspace có framework để chọn một chạm làm thư mục
app, `apps/worker/src/build/workspace-apps.ts`) hoặc tải
zip mã nguồn; build trong Docker giới hạn trên máy chủ (`webnhanh-builder`), màn hình chờ có các bước kèm đồng hồ thật,
ước lượng từ các lần build trước, "Báo tôi khi xong", log trực tiếp; push lên nhánh đã chọn (webhook có chữ ký) là tự
build lại; lịch sử build; mỗi tài khoản 3 site lập trình viên, build lần lượt từng cái, **60 phút build mỗi ngày**
(giờ Việt Nam, tính thời gian chạy thật của từng build, không tính lúc chờ hàng đợi; còn phút thì build mới được bắt
đầu). Chủ website **xoá được website** (trang mẫu ở trang sửa, site lập trình viên ở trang deploy; gõ lại đúng tên):
website ngừng chạy, đơn, phản hồi, ảnh, build bị xoá, tên được trả lại ngay cho mọi người. Trang `/credits` ghi nguồn phông chữ (OFL) và ảnh. **Chống lạm dụng**: ai cũng báo cáo được
một website ở `/bao-cao?site=<tên>` (không cần đăng nhập; mọi trang mẫu có link "Báo cáo vi phạm" ở chân trang, mọi
site kể cả site lập trình viên có `https://<tên>.hoandat.io.vn/.well-known/report` chuyển tới đó; hoặc email
`noreply@hoandat.io.vn`), admin (tài khoản trong `ADMIN_SUBS`) được báo qua bot Chat và Web Push, và ở `/admin` gỡ site
trong một thao tác (trang "Website này đã bị gỡ", giữ bản cũ 30 ngày, khôi phục được), khoá tài khoản (không đăng, không
build), xử lý hoặc bỏ qua báo cáo, xem nhật ký thao tác; trang có ô mật khẩu, hoặc mang tên ngân hàng, ví điện tử, cơ
quan nhà nước (tiêu đề, hay kèm lời hỏi đăng nhập, mã OTP) **chờ admin duyệt** trước khi lên mạng, chủ trang thấy
"Đang chờ duyệt". Tạo website mẫu thì chọn thêm một **kiểu** của mẫu (34 kiểu trong `packages/templates/variants/`, thẻ
có ảnh thu nhỏ 480 px tải lười): site mới bắt đầu từ kiểu trang, bảng màu, chữ mẫu và ảnh AI của kiểu đó, chép từ
`packages/templates/library/` thành ảnh của site (`POST /api/sites` nhận `variant`, không có thì như cũ; bảng ghép slot
với trường nháp là `variantDraft` trong `variant-drafts.ts`). Hoạ tiết vẽ của kiểu Tết, thiệp cưới, thiệp mời tiệc và thiệp sinh nhật nằm ở trường
`ornaments` của nháp (ảnh trang trí `alt=""`, `aria-hidden`); nháp không có trường này vẫn vẽ hoạ tiết SVG như cũ.

**Trang gợi ý** cho người tìm trên Google: `/thiep-moi-tat-nien-online`, `/thiep-sinh-nhat-online`, `/thiep-cuoi-online`, `/website-ban-hang-mien-phi`, `/thiep-tet-2027` (chữ ở
`apps/web/src/guides/guide-content.ts`, chỉ tiếng Việt), mỗi trang dẫn vào `/new?template=<mẫu>` (thẻ kiểu dẫn kèm
`&variant=<kiểu>`), landing có mục "Gợi ý" tới mọi trang. Máy tìm kiếm cần HTML thật nên lúc build các trang được render sẵn
(cùng cách trang năm của tu-vi-next): `vite build --ssr src/guides/guide-prerender.tsx`, rồi `prerender.ts` ghi
`dist/<đường dẫn>/index.html` với title, description, canonical, `og:*`, JSON-LD `WebPage` + `FAQPage`
(`vite-guide-pages.ts`; thiếu thẻ là build hỏng). Build cũng ghi `robots.txt` và `sitemap.xml` (danh sách ở
`src/guides/guide-paths.ts`). nginx phục vụ `$uri/index.html` trước khi rơi về SPA: đổi cấu hình nginx nên cần một lần
`deploy.sh release` tay (CI không đổi nginx; trước đó các trang vẫn chạy như SPA).

**Thử trước, đăng ký khi bấm Đăng** (cờ `TRY_FIRST` ở `apps/web/src/features.ts`, mặc định bật; build với
`VITE_TRY_FIRST=0` là về luồng cũ: đăng ký rồi mới vào trình sửa). Nút chính của landing là "Chọn mẫu miễn phí" (`/new`),
đăng nhập chỉ còn ở header; mỗi ảnh trên tường mẫu mở thẳng kiểu đó (`/new?template=…&variant=…`). `/new` chọn mẫu và
kiểu, không hỏi địa chỉ; "Sửa mẫu này" mở `/new/edit` (`src/guest/`): trình sửa như của site (cùng form, cùng
`renderDraft` trong cùng khung xem trước) nhưng bản nháp chỉ ở trình duyệt: nháp và danh sách ảnh trong localStorage, ảnh
khách chọn (thu nhỏ còn cạnh dài 1600 px, JPEG) trong IndexedDB; mọi lần đọc ghi đều bắt lỗi, nháp đọc lại không trọn thì
mở mẫu mới. Ảnh của kiểu là file của app; ảnh khách chọn hiện trong bản xem trước bằng URL `data:` (CSP của khung chỉ
thêm `data:` cho ảnh, `guest-preview.ts`). **Khung xem trước** (`PreviewFrame` trong `src/editor/site-editor.tsx`) là
`iframe srcdoc` `sandbox="allow-scripts"`, không `allow-same-origin`, không `allow-forms`/`allow-popups`: trang trong khung
chạy script cố định của mẫu (form, Rạp phim) nhưng ở origin ẩn danh, không đọc được cookie, storage hay API của app; form
trong xem trước gửi tới `https://preview.invalid` (không gửi đi đâu). Ảnh của chủ site và phông của kiểu được app tải
một lần rồi nhúng thành `data:` (`src/editor/preview-files.ts`) vì khung ẩn danh không kèm cookie, tải phông bị CORS chặn.
Thiệp Rạp phim có thanh "Xem như: khách chưa chọn / nhà trai / nhà gái" (`data-preview-side` chỉ renderer đặt cho bản
xem trước; chọn hồ sơ trong khung báo về bằng `postMessage`, app chỉ nhận tin từ đúng khung đó). Server không nhận gì trước khi đăng nhập. Bấm "Đăng website": khách chưa đăng
nhập đi tới đăng ký (`/auth/login?signup=1`) kèm `utm_source`, `utm_medium`, `utm_campaign` của địa chỉ khách vào trang
đầu tiên (giữ trong sessionStorage, mỗi thẻ một giá trị đầu; server chuyển tiếp nguyên cho IdP, `signUpSource` trong
`auth-routes.ts`), quay về `/new/publish`: chọn địa chỉ, rồi `guest-transfer.ts` tạo site từ cùng kiểu (`POST /api/sites`
trả thêm `slotImages`: ảnh của kiểu thành ảnh nào của site), tải ảnh khách chọn lên (server kiểm và làm sạch như mọi
ảnh), lưu nháp, xếp lệnh đăng, mở trang sửa của site. Mỗi bước được ghi lại, tải lại giữa chừng thì làm tiếp với cùng site;
nháp chỉ bị quên sau khi lệnh đăng đã nhận. Nhiều tab (`guest-locks.ts`): tab thấy tab khác ghi nháp thì ngừng lưu và hỏi;
việc chuyển nháp chạy dưới khoá loại trừ (Web Locks, thiếu thì một lease trong localStorage) nên không tạo hai site; ảnh
không dùng chỉ bị dọn khi không tab nào mở trình sửa. Ảnh khách chọn được đọc kích thước từ header trước (quá 60 MP thì từ
chối) rồi giải nén thẳng ở cỡ nhỏ. Bấm Đăng mà còn ô bắt buộc trống hay sai (trình sửa của khách và của site như nhau): trình sửa
cuộn tới ô đầu tiên, ghi "Còn N ô cần điền hoặc sửa" kèm nút "Tới ô tiếp theo" (`editor/issue-navigator.tsx`).

## Cấu trúc

| Thư mục | Vai trò |
|---|---|
| `apps/server` (`@webnhanh/server`) | Báo cáo lạm dụng công khai (`POST /api/reports`: trường bẫy, thời gian điền, giới hạn theo IP, báo admin qua hàng đợi báo đơn), công cụ admin `/api/admin/*` (chỉ tài khoản trong `ADMIN_SUBS`, người khác nhận 404; mỗi thao tác ghi `admin_actions`). API Express 5: đăng nhập BFF với `auth.hoandat.com` (Code + PKCE, client `webnhanh-web`), phiên cookie `__Host-webnhanh_session`, `/api/me`, `/healthz`, API site của chủ trang (danh sách, tạo site của mọi mẫu, nháp kiểm theo mẫu bằng `parseDraft`, đổi tên, ảnh, đăng, trạng thái job, xoá site `DELETE /api/sites/:id` qua `site-deletion.ts`); làm sạch ảnh bằng ffmpeg; nhận đơn và xác nhận tham dự (`kind=rsvp`) từ trang đã đăng (`POST /f/<tên>`: CORS đúng origin của trang, token ký, trường bẫy, thời gian điền tối thiểu, giới hạn theo IP và theo trang), hộp đơn, cài đặt báo đơn, webhook bot Chat (`/hooks/chat`), gửi báo đơn từ hàng đợi `notification_deliveries` (Web Push, Chat; mỗi kênh thử lại riêng); chạy migration khi mở database |
| `apps/worker` (`@webnhanh/worker`) | Hai tiến trình. **Builder** (`src/builder-main.ts`, `src/build/`): nhận job `build`, lấy mã (`git clone --depth 1` ngoài container, không hook; giải zip có kiểm), nhận dạng framework, cài và build trong Docker (`run-build.ts` là module duy nhất gọi `docker`, chỉ nhận mảng tham số đã kiểm), chép output vào thư mục chờ, cache thư viện theo từng site, rồi trả job về hàng đợi cho worker phát hành. **Worker**: hàng đợi job (`FOR UPDATE SKIP LOCKED`), phát hành output của build (`build-publish.ts`), job `publish`: render nháp của mọi mẫu bằng `renderDraft` của `@webnhanh/templates` (kèm form đặt hàng hoặc form xác nhận tham dự có token ký), lưu trang đang chạy vào `sites.live_page`, mỗi ngày render lại thiệp cưới chưa qua ngày cưới khi hàng đợi trống (`wedding-refresh.ts`), chụp ảnh xem trước `og:image` 1200×630 bằng Chrome headless (`CHROME_PATH`; cửa sổ cao hơn thẻ rồi ffmpeg cắt đúng khung; không có thì đăng không kèm ảnh), chép ảnh và phông của kiểu trang, kiểm trước khi phát (`review.ts`: ô mật khẩu, tên ngân hàng, ví, cơ quan nhà nước;
trang bị giữ thì chép vào `releases/` mà không đổi `current`, chờ admin duyệt), đăng qua `@webnhanh/publish`, áp dụng
thao tác admin chạm file (gỡ, khôi phục, duyệt, từ chối; `admin-actions.ts`), gỡ tên cũ sau khi đổi tên, gỡ site chủ trang đã xoá (`site-deletion.ts`, hàng đợi `site_deletions`); dọn phiên, tên giữ chỗ, mã liên kết Chat hết hạn, bản ghi báo đơn cũ, ảnh không dùng |
| `apps/web` (`@webnhanh/web`) | React 19 + Vite; khung và giao diện riêng (sáng, khối màu, phông Bricolage Grotesque + Be Vietnam Pro tự host; ngôn ngữ chung qua `@achoo254/app-shell/preferences`; menu tài khoản `AccountMenu` của gói, tên và ảnh từ hoandat.com); danh sách website (kèm số đơn hoặc xác nhận mới), chọn mẫu, trình sửa có form riêng cho từng mẫu (`src/editor/forms/`) và xem trước (`iframe srcdoc`, cùng `renderDraft` với trang thật), tiến độ đăng, hộp đơn `/sites/<id>/orders` (đơn hàng, hoặc xác nhận tham dự kèm tổng số khách) với cài đặt báo đơn, `/credits`; service worker `public/sw.js` (chỉ hiện thông báo, không cache), manifest sinh từ `brand.config.json` |
| `packages/templates` (`@webnhanh/templates`) | Năm mẫu sau một bộ hàm chung (`templates.ts`: `parseDraft`, `publishIssues`, `templateImageIds`, `renderDraft`, `draftShareCard`, `templateDraft`); link bản đồ, web, email, mạng xã hội chỉ dựng bằng `web-links.ts`; form xác nhận tham dự `rsvp-form.ts` dùng nguyên script của form đặt hàng. Thiệp cưới kiểu Rạp phim
(`wedding-cinema-render.ts`, `wedding-cinema-styles.ts`, phông Anton) có script cố định riêng `CINEMA_SCRIPT`
(`wedding-cinema-script.ts`, đọc dữ liệu từ `data-*` của trang, cho phép bằng `CINEMA_SCRIPT_HASH`). Mẫu "Bán hàng nhận đơn": schema zod, kiểm liên hệ (Zalo, điện thoại, Facebook), `renderShop` ra HTML tĩnh (CSS inline, ảnh WebP `srcset`, CSP trong thẻ meta; script duy nhất là script nhỏ cố định của form đặt hàng, cho phép bằng hash) theo ba kiểu trang "Rực rỡ", "Tinh tế", "Ấm cúng" (`shop-styles.ts`, `shop-style-*.ts`; nháp cũ không có `style` đọc thành "Rực rỡ") với phông tự host trong mỗi bản đăng (`shop-fonts.ts`: Bricolage Grotesque, Newsreader, Baloo 2, Be Vietnam Pro, Nunito từ `@fontsource`, đều OFL-1.1; chỉ tập Latin và tiếng Việt), form đặt hàng và schema đơn (`order-form.ts`), thẻ chia sẻ `og:*`, HTML ảnh chia sẻ (`share-card.ts`), ảnh mẫu trong `samples/` |
| `packages/db` (`@webnhanh/db`) | Schema Drizzle (tài khoản, phiên, site và nháp, trang đang chạy `live_page`, ảnh, tên giữ chỗ, bản phát hành, hàng đợi job, đơn và xác nhận tham dự `submissions`, đăng ký push, liên kết Chat, hàng đợi báo đơn và báo build, nguồn của site lập trình viên `developer_sites`, log build `job_logs`), hạn mức và hàng đợi build (`builds.ts`), token form (`form-token.ts`), migration, quy tắc tên site (`checkSiteName`), bố cục file ảnh, dọn dẹp |
| `packages/publish` (`@webnhanh/publish`) | Phát hành nguyên tử vào `SITES_DIR/<tên>/releases/<id>` và đổi `current`, giữ 3 bản, quay lại bản trước, chép bản chờ duyệt không đổi `current` (`stageRelease`, `activateRelease`, `deleteRelease`), gỡ site (`removeSite`) |
| `infra/` | nginx cho `webnhanh.hoandat.com` (kèm chuyển hướng từ tên cũ `trang.hoandat.com`) và `*.hoandat.io.vn`, trang 404 chung, systemd `webnhanh-server`, `webnhanh-worker`, `webnhanh-builder`, `webnhanh-build-network`, `builder/` (image build Node 22 ghim digest, mạng Docker và tường lửa `DOCKER-USER` của bước cài), `deploy.sh` (`setup`, `hosting`, `release`), `pack-release.sh` và `activate-incoming.sh` (đóng gói và đổi bản, chung cho deploy tay và CI), `setup-deploy-user.sh` (user CI hạn chế) |
| `brand.config.json`, `brand/` | Tên, mô tả, màu, dấu app (`@achoo254/brand`); `pnpm check:brand` chặn viết cứng tên sản phẩm |
| `docs/deployment-guide.md` | Triển khai lên `.65` |

## Chạy ở máy dev

Cần Node ≥ 22.12, pnpm 11.9 (`packageManager`).

```bash
pnpm install
pnpm dev                  # server 127.0.0.1:5296 + web http://localhost:5297 (proxy /api, /auth, /healthz)
pnpm lint && pnpm typecheck && pnpm test && pnpm build
```

Ở máy dev không cần env nào: database là PGlite trong `.data/pglite`, đăng nhập tắt (bấm đăng nhập sẽ báo "chưa dùng
được"), ảnh ở `.data/uploads`, worker và builder chạy ngay trong server dev (PGlite chỉ một tiến trình mở được) và đăng site vào
`.data/sites/<tên>/current/`. Build ở máy dev: HTML thuần (repo hoặc zip) chạy không cần gì thêm; project Node cần Docker
với image `webnhanh-build:node22` (`docker build -t webnhanh-build:node22 infra/builder`) và network `webnhanh-build`,
không có thì build báo "Máy build đang bảo trì". Tải ảnh lên cần ffmpeg có libwebp (`FFMPEG_PATH`, `FFPROBE_PATH`); ffmpeg của Homebrew
bản 8 trở lên không có, server báo ngay khi khởi động và test chuyển ảnh thật tự bỏ qua (CI cài ffmpeg của Ubuntu nên
test đó chạy ở CI). Báo đơn qua Web Push và Chat tắt khi chưa có khoá (nút tương ứng không hiện); đơn vẫn vào hộp đơn. Ảnh chia sẻ ở
máy dev cần `CHROME_PATH` (ví dụ `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`); test chụp ảnh thật
chỉ chạy khi có biến này. Muốn đăng nhập thật thì chép `.env.example` thành `.env` và đặt `AUTH_CLIENT_SECRET`, rồi chạy server với
env đó (`pnpm --filter @webnhanh/server exec tsx --env-file=../../.env src/server.ts`). Test database chạy trên PGlite trong bộ nhớ, không cần Postgres.

Icon app là ảnh AI vẽ trên PC bằng skill `inet-artgen` (`brand/app-icon-master-1024.png`, cùng phong cách icon của hệ
sinh thái; thuộc về hoandat, giữ mọi quyền, không phải CC0). `pnpm exec tsx scripts/brand-gen.ts` (cần `cwebp`) nhúng nó
vào `brand/icon.svg` và `brand/icon-maskable.svg`; favicon, manifest và dấu app trên header đều đọc `brand/icon.svg`.

Ảnh mẫu của các biến thể (`packages/templates/library/`) vẽ bằng `pnpm exec tsx scripts/gen-template-art.ts` (xem đầu
file); mỗi ảnh ghi seed vào file biến thể: ảnh không có `ref` vẽ lại được y như cũ, ảnh vẽ theo `ref` chỉ gần giống (ảnh tham chiếu giờ là bản đã thu nhỏ). Ảnh lưu đúng cỡ trang hiển thị (`librarySize`: ảnh 1472 px
cạnh dài, đúng cỡ model vẽ, hoạ tiết 1024 px) kèm ảnh thu nhỏ cho trang chọn mẫu (`packages/templates/thumbs/`); `--refit`
thu nhỏ lại ảnh có sẵn và viết ảnh thu nhỏ còn thiếu mà không cần PC.

## Giấy phép

MIT (xem `LICENSE`).
