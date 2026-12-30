# Báo cáo bài tập — Mục 4: Viết test bảo vệ & Tách `server/bookings.js`

## 1. Danh sách đường API và các trường hợp chưa có test

### 1.1. Các đường API hiện có

| # | Method | Đường dẫn | Chức năng |
|---|---|---|---|
| 1 | `GET` | `/api/health` | Kiểm tra trạng thái server (`{ok: true}`) |
| 2 | `GET` | `/api/rooms` (tùy chọn `?date=YYYY-MM-DD`) | Lấy danh sách phòng; nếu có `date` thì kèm `bookedSlots` của ngày đó |
| 3 | `GET` | `/api/bookings` (tùy chọn `?owner=...`) | Lấy danh sách lịch đặt (tất cả hoặc lọc theo `owner`), sắp xếp theo `date ASC, start_time ASC, id ASC` |
| 4 | `POST` | `/api/bookings` | Tạo lịch đơn hoặc chuỗi lặp hàng tuần (`repeatWeekly`, `weeks`, `skipConflicts`) |
| 5 | `PATCH` hoặc `POST` | `/api/bookings/:id/cancel` | Hủy 1 lịch (`scope: 'single'` hoặc mặc định) hoặc hủy các buổi từ lịch đó trở đi (`scope: 'following'`) |
| 6 | `PATCH` | `/api/bookings/:id/reschedule` | Đổi giờ (`startTime`, `endTime`) cho lịch đang ở trạng thái `booked` và chưa bắt đầu |
| 7 | Mọi method | `/api/*` (không khớp route nào) | Trả về `404 {error: 'Không tìm thấy'}` |

### 1.2. Các trường hợp chưa có test ban đầu (rà soát từ `server/index.js`, `tests/booking.api.test.js`, `tests/safety.api.test.js`)

| STT | API | Trường hợp / nhánh chưa có test | Đã chọn viết test |
|---|---|---|---|
| 1 | `GET /api/rooms` | Gọi không có `?date=` trả về danh sách phòng sắp theo `id`, không có `bookedSlots` | **Có** |
| 2 | `GET /api/rooms?date=...` | Lịch đã hủy không xuất hiện trong `bookedSlots` và các khung giờ sắp xếp tăng dần | Chưa |
| 3 | `GET /api/bookings?owner=...` | Kiểm chứng lịch của người khác không bị lọt vào kết quả lọc | Chưa |
| 4 | `POST /api/bookings` | Lặp hàng tuần bị trùng tất cả các tuần → `409` | Chưa |
| 5 | `POST /api/bookings` | `weeks > 12` hoặc không phải số nguyên → `400` | Chưa |
| 6 | `POST /api/bookings` | `owner` rỗng (`""`) hoặc chỉ chứa khoảng trắng (`"   "`) → `400` | **Có** |
| 7 | `POST /api/bookings/:id/cancel` | Gọi hủy bằng HTTP method `POST` (ngoài `PATCH`) | Chưa |
| 8 | `PATCH /api/bookings/:id/cancel` | Gửi body rỗng → mặc định `scope = 'single'` | Chưa |
| 9 | `PATCH /api/bookings/:id/cancel` | Hủy lại lịch tương lai đã `cancelled` → `200`, `cancelledIds: []` | Chưa |
| 10 | `PATCH /api/bookings/:id/cancel` | `scope: 'following'` nhưng mọi buổi từ ngày chọn trở đi đều đã bắt đầu/đã qua → `409` | Chưa |
| 11 | `PATCH /api/bookings/:id/cancel` | `scope: 'following'` trên lịch đơn (`seriesId === null`) | Chưa |
| 12 | `PATCH /api/bookings/:id/reschedule` | Gửi JSON lỗi → `400` và server không crash | Chưa |
| 13 | `PATCH /api/bookings/:id/reschedule` | Đổi giờ vào khung giờ trước đó thuộc lịch đã `cancelled` → `200` | **Có** |
| 14 | `/api/*` | Đường dẫn `/api/...` không tồn tại hoặc sai method → `404` | Chưa |

### 1.3. Ba trường hợp đã chọn, mã test đã thêm và commit

Ba test bảo vệ hành vi hiện tại được thêm vào `tests/booking.api.test.js` (không sửa `server/`), commit tại **`a18c11a`** (`Add characterization tests for booking API before refactor`):

```js
  it('returns rooms ordered by id without bookedSlots when date query is omitted', async () => {
    const res = await api('/api/rooms');
    assert.equal(res.status, 200);
    assert.ok(Array.isArray(res.body));
    assert.ok(res.body.length > 0);

    for (let i = 0; i < res.body.length; i += 1) {
      const room = res.body[i];
      assert.equal('bookedSlots' in room, false);
      if (i > 0) {
        assert.ok(res.body[i - 1].id < room.id);
      }
    }
  });

  it('rejects booking when owner is empty or whitespace-only with 400', async () => {
    for (const owner of ['', '   ']) {
      const res = await api('/api/bookings', {
        method: 'POST',
        body: JSON.stringify({
          roomId: 1,
          owner,
          title: 'Họp thiếu người đặt',
          date: '2030-12-23',
          startTime: '09:00',
          endTime: '10:00',
        }),
      });
      assert.equal(res.status, 400);
      assert.ok(res.body.error);
    }
  });

  it('allows rescheduling into a slot previously held by a cancelled booking', async () => {
    const futureDate = localIsoDate(10);

    const firstCreate = await api('/api/bookings', {
      method: 'POST',
      body: JSON.stringify({
        roomId: 2,
        owner: 'Hà',
        title: 'Lịch sẽ hủy để nhường chỗ',
        date: futureDate,
        startTime: '09:00',
        endTime: '10:00',
      }),
    });
    assert.equal(firstCreate.status, 201);

    const secondCreate = await api('/api/bookings', {
      method: 'POST',
      body: JSON.stringify({
        roomId: 2,
        owner: 'Nam',
        title: 'Lịch sẽ đổi sang giờ đã hủy',
        date: futureDate,
        startTime: '11:00',
        endTime: '12:00',
      }),
    });
    assert.equal(secondCreate.status, 201);

    const allBookings = (await api('/api/bookings')).body;
    const toCancel = allBookings.find(
      (b) => b.title === 'Lịch sẽ hủy để nhường chỗ' && b.date === futureDate,
    );
    const toMove = allBookings.find(
      (b) => b.title === 'Lịch sẽ đổi sang giờ đã hủy' && b.date === futureDate,
    );
    assert.ok(toCancel);
    assert.ok(toMove);

    const cancelRes = await api(`/api/bookings/${toCancel.id}/cancel`, {
      method: 'PATCH',
      body: JSON.stringify({scope: 'single'}),
    });
    assert.equal(cancelRes.status, 200);

    const rescheduleRes = await api(`/api/bookings/${toMove.id}/reschedule`, {
      method: 'PATCH',
      body: JSON.stringify({startTime: '09:00', endTime: '10:00'}),
    });
    assert.equal(rescheduleRes.status, 200);
    assert.equal(rescheduleRes.body.ok, true);
    assert.equal(rescheduleRes.body.startTime, '09:00');
    assert.equal(rescheduleRes.body.endTime, '10:00');

    const updated = (await api('/api/bookings?owner=Nam')).body.find((b) => b.id === toMove.id);
    assert.equal(updated.startTime, '09:00');
    assert.equal(updated.endTime, '10:00');
    assert.equal(updated.status, 'booked');
  });
```

---

## 2. Tách các đường API về lịch sang `server/bookings.js`

- Toàn bộ xử lý cho `GET /api/bookings`, `POST /api/bookings`, `PATCH|POST /api/bookings/:id/cancel` và `PATCH /api/bookings/:id/reschedule` được chuyển sang hàm `handleBookingRoutes(request, response, url, send)` trong `server/bookings.js`.
- Trong `server/index.js`, chỉ còn giữ `/api/health`, `/api/rooms`, gọi `await handleBookingRoutes(request, response, url, send)`, fallback `404` cho `/api/*`, và phục vụ frontend tĩnh.
- Commit refactor: **`c6050a2`** (`done`).

Trích đoạn gọi lại trong `server/index.js`:

```js
import {handleBookingRoutes} from './bookings.js';
...
  if (await handleBookingRoutes(request, response, url, send)) {
    return;
  }
  if (url.pathname.startsWith('/api/')) {
    return send(response, 404, {error: 'Không tìm thấy'});
  }
```

---

## 3. So sánh số test trước và sau & Danh sách file thay đổi

### 3.1. Bảng so sánh kết quả test (`node --test` / `npm.cmd test`)

| Thời điểm | Tổng số test | Pass | Fail | Skipped | Chi tiết theo suite |
|---|---|---|---|---|---|
| Trước khi thêm 3 test mới | 27 | 27 | 0 | 0 | `Booking API`: 14, `date helpers`: 7, `Booking API safety`: 6 |
| Sau khi thêm 3 test (trước tách file, commit `a18c11a`) | **30** | **30** | **0** | **0** | `Booking API`: 17, `date helpers`: 7, `Booking API safety`: 6 |
| Sau khi tách sang `server/bookings.js` (commit `c6050a2`) | **30** | **30** | **0** | **0** | `Booking API`: 17, `date helpers`: 7, `Booking API safety`: 6 |

### 3.2. Danh sách file thay đổi khi tách (`git diff --stat a18c11a..c6050a2`)

| File | Trạng thái | Thay đổi |
|---|---|---|
| `server/bookings.js` | Tạo mới | `+239` dòng (chứa toàn bộ route `/api/bookings*`) |
| `server/index.js` | Chỉnh sửa | `+3 / -203` dòng (gọi `handleBookingRoutes`, bỏ phần mã đã tách) |

- Không có thay đổi nào ở `tests/` hay `src/`.

---

## 4. Kiểm tra trên web: đặt, hủy một lịch, hủy một chuỗi lặp

Khởi chạy ứng dụng:
- Terminal 1: `npm.cmd run server` (API cổng `5191`)
- Terminal 2: `npm.cmd run dev` (Web cổng `5190`, mở `http://localhost:5190`)

| # | Kịch bản kiểm tra trên web | Các bước kiểm tra | Kết quả mong đợi | Trạng thái |
|---|---|---|---|---|
| 1 | **Đặt một lịch đơn** | Vào `Đặt phòng`, chọn phòng, ngày tương lai, giờ hợp lệ, nhập tiêu đề → bấm `Đặt phòng` | Tạo lịch thành công; thẻ xuất hiện ở `Lịch của tôi` với trạng thái `Đã đặt` và hiện khung giờ đã đặt bên `Phòng họp` | *(Tự kiểm và điền: Đạt / Chưa đạt)* |
| 2 | **Hủy một lịch đơn** | Vào `Lịch của tôi`, bấm `Hủy lịch` ở lịch vừa đặt → xác nhận hộp thoại tiếng Việt → tải lại trang | Trạng thái đổi sang `Đã hủy`, nút `Hủy lịch` biến mất, tải lại trang vẫn còn thẻ `Đã hủy`, khung giờ được mở lại để đặt mới | *(Tự kiểm và điền: Đạt / Chưa đạt)* |
| 3 | **Hủy một chuỗi lặp** | Vào `Đặt phòng`, bật lặp hàng tuần (vd. 3 tuần) và đặt → sang `Lịch của tôi`, bấm `Hủy lịch` ở một buổi trong chuỗi → chọn hủy các buổi từ buổi này trở đi và xác nhận | Các buổi từ buổi được chọn trở đi chuyển sang `Đã hủy`, buổi trước đó (nếu có) vẫn giữ `Đã đặt`, các khung giờ đã hủy mở lại | *(Tự kiểm và điền: Đạt / Chưa đạt)* |
