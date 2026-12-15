---
title: "Giữ hàng khi flash sale: mỗi món hàng là một dòng trong database"
date: 2026-12-15
description: "Redis + DB để giữ hàng thì có hai nơi lưu và có thể lệch nhau. Shopify bỏ Redis, mỗi món hàng là một dòng trong MySQL, dùng SKIP LOCKED để không ai phải chờ ai"
categories: ["database", "system-design"]
---

<style>
.fs-sim{background:#073b38;color:#eaf6f4;border-radius:12px;padding:16px;margin:1.4em 0}
.fs-sim .fs-cols{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.fs-sim .fs-lane{background:#0c4d49;border-radius:10px;padding:12px;min-width:0}
.fs-sim h4{margin:0 0 2px;font-size:15px;color:#fff}
.fs-sim .fs-sub{font-size:13px;color:#a9cfcb;margin:0 0 8px;line-height:1.45}
.fs-sim .fs-grid{display:grid;grid-template-columns:repeat(20,minmax(0,1fr));gap:3px}
.fs-sim .fs-grid i{aspect-ratio:1;border-radius:3px;background:#2c6f6a;transition:background .12s}
.fs-sim .fs-grid i.l{background:#f0a35e}.fs-sim .fs-grid i.s{background:#e9fbf8}
.fs-sim .fs-conns{display:flex;flex-wrap:wrap;gap:4px;margin:8px 0 4px;min-height:22px}
.fs-sim .fs-conns b{font:500 11.5px var(--mono);padding:1px 7px;border-radius:999px;background:#1c5f5a;color:#cfe9e6}
.fs-sim .fs-conns b.w{background:transparent;box-shadow:inset 0 0 0 1px #f0a35e;color:#f6c899}
.fs-sim .fs-conns b.r{background:#f0a35e;color:#3a1d05}
.fs-sim .fs-stats{display:flex;flex-wrap:wrap;gap:2px 14px;font-size:13px;color:#a9cfcb;align-items:baseline;line-height:1.5}
.fs-sim .fs-stats b{color:#fff;font:500 13.5px var(--mono)}
.fs-sim .fs-big{font:700 26px/1.2 var(--font);color:#fff}
.fs-sim .fs-ctl{display:flex;flex-wrap:wrap;gap:8px 14px;align-items:center;margin-top:12px;font-size:14px;color:#c4dedb}
.fs-sim button{font:inherit;font-size:14px;border-radius:8px;padding:8px 16px;min-height:40px;cursor:pointer;background:#e9fbf8;color:#073b38;border:1px solid #e9fbf8;font-weight:500}
.fs-sim button.g{background:transparent;color:#e9fbf8;border-color:#5a9b96}
.fs-sim label{display:flex;align-items:center;gap:8px}
.fs-sim input{accent-color:#8fe3db;width:140px}
.fs-sim output{font:500 14px var(--mono);color:#fff}
.fs-sim .fs-key{font-size:12.5px;color:#a9cfcb;margin-top:8px;line-height:1.5}
.fs-sim .fs-key span::before{content:"";display:inline-block;width:10px;height:10px;border-radius:2px;margin:0 5px 0 10px;vertical-align:-1px;background:var(--c)}
.fs-sim .fs-key span:first-child::before{margin-left:0}
.prose figure.fs-fig{margin:1.6em auto;max-width:620px}
.prose figure.fs-fig.w{max-width:none}
.prose figure.fs-fig img{display:block;width:100%;border:0;border-radius:10px}
.prose figure.fs-fig figcaption{font-size:14px;color:var(--mute);margin-top:6px;line-height:1.55}
.prose .fs-two{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:16px}
.prose .fs-two figure.fs-fig{margin:1em 0;max-width:none}
@media(max-width:700px){.fs-sim .fs-cols,.prose .fs-two{grid-template-columns:minmax(0,1fr)}}
@media(prefers-reduced-motion:reduce){.fs-sim .fs-grid i{transition:none}}
</style>

100 chiếc áo, 300 người bấm mua cùng lúc. Nếu ai cũng tranh một dòng `stock = 100` thì phải xếp hàng chờ nhau. Còn nếu mỗi chiếc áo là một dòng riêng thì mỗi người cầm một chiếc rồi đi tiếp. Bấm **Chạy** để xem hai cách khác nhau thế nào.

<div class="fs-sim" id="fs-sim">
<div class="fs-cols">
<div class="fs-lane" id="fs-hot"><h4>Tranh một dòng: FOR UPDATE</h4><p class="fs-sub">Mọi transaction cùng khóa một chỗ, người sau chờ người trước commit</p><div class="fs-grid"></div><div class="fs-conns"></div><div class="fs-stats"><span class="fs-big">0 ms</span><span>đã bán <b class="fs-sold">0</b>/100</span><span>đang chờ khóa <b class="fs-wait">0</b></span></div></div>
<div class="fs-lane" id="fs-skip"><h4>Mỗi món một dòng: SKIP LOCKED</h4><p class="fs-sub">Dòng nào đang bị khóa thì bỏ qua, lấy ngay dòng kế tiếp</p><div class="fs-grid"></div><div class="fs-conns"></div><div class="fs-stats"><span class="fs-big">0 ms</span><span>đã bán <b class="fs-sold">0</b>/100</span><span>đang chờ khóa <b class="fs-wait">0</b></span></div></div>
</div>
<div class="fs-ctl"><button id="fs-run" type="button">Chạy</button><button id="fs-reset" type="button" class="g">Đặt lại</button><label for="fs-conn">Số connection song song <input id="fs-conn" type="range" min="1" max="20" value="8"><output id="fs-connv">8</output></label></div>
<div class="fs-key"><span style="--c:#2c6f6a">còn trên kệ</span><span style="--c:#f0a35e">đang bị khóa</span><span style="--c:#e9fbf8">đã giữ cho khách</span> · Mô phỏng: mỗi transaction giữ khóa 20 ms, 300 người mua, mỗi người 1 món</div>
</div>

Bài này giải thích lại bài [Scaling inventory reservations](https://shopify.engineering/scaling-inventory-reservations) của Shopify Engineering (12/05/2026). Shopify chuyển phần giữ hàng từ Redis về MySQL và chạy qua Black Friday 2025 với đỉnh 5,1 triệu USD doanh thu mỗi phút. Tóm tắt trong ba ý:

- **Một nơi lưu, một transaction.** Giữ hàng và trừ kho nằm chung một database. Không còn cảnh Redis nói một đằng, DB nói một nẻo.
- **Mỗi món hàng là một dòng.** Kết hợp với `SELECT … FOR UPDATE SKIP LOCKED`, mỗi người mua lấy một dòng khác nhau nên không ai phải chờ ai.
- **Không bày hết hàng lên kệ.** Mỗi cặp sản phẩm và kho chỉ có tối đa 1000 dòng sẵn sàng. Một bước bổ sung sẽ lấy thêm hàng từ sổ kho khi kệ vơi.

## Bài toán: giữ hàng trong lúc khách thanh toán

Checkout có hai bước, và chúng cách nhau vài phút:

1. **Giữ hàng (reserve).** Khách bấm thanh toán thì hệ thống giữ món hàng cho họ trong một khoảng ngắn, ví dụ vài phút, để người khác không mua mất.
2. **Trừ hàng (claim).** Thanh toán thành công thì trừ hẳn khỏi tồn kho. Nếu khách bỏ đi hoặc hết thời gian giữ thì trả hàng lại.

Hệ thống có thể sai theo hai hướng, và cả hai đều mất tiền:

- **Bán vượt (oversell):** hai người cùng mua được chiếc áo cuối cùng. Một người sẽ bị huỷ đơn sau khi đã trả tiền.
- **Bán thiếu (undersell):** kho vẫn còn hàng nhưng web báo hết. Khách đi mua chỗ khác.

Bình thường thì chuyện này dễ. Khó là lúc flash sale: hàng nghìn người cùng nhắm vào *một* sản phẩm trong vài giây.

## Vì sao khó: hai cách quen thuộc đều có chỗ hỏng

### Cách 1: trừ trực tiếp trên một dòng

```sql
UPDATE inventory SET stock = stock - 1
WHERE item_id = 42 AND stock > 0;
```

Câu này đúng, vì không bao giờ bán vượt. Vấn đề là **mọi người mua cùng sản phẩm phải khóa cùng một dòng**. Transaction B phải chờ A commit, C chờ B, và cứ thế nối đuôi nhau. Ở phần mô phỏng đầu bài, bên trái chính là cảnh này: có 8 connection nhưng tại mỗi thời điểm chỉ một connection làm việc, các connection còn lại đứng chờ. Người ta gọi đây là **hot row**.

Thêm connection cũng không giúp được, vì nghẽn nằm ở khóa chứ không nằm ở số connection. Thậm chí còn tệ hơn: connection đứng chờ vẫn chiếm chỗ trong pool, trong khi cart, payment và order cũng cần connection.

### Cách 2: Redis giữ số lượng, DB giữ đơn hàng

Đây là cách Shopify từng dùng: mỗi sản phẩm có một key trên Redis. Giữ hàng thì `DECR`, trả hàng thì `INCR`. Redis chạy đơn luồng nên các lệnh này rất nhanh và không phải chờ khóa. Còn đơn hàng và sổ kho (ledger) thì nằm ở MySQL.

Chỗ hỏng: **có hai nơi lưu cùng một sự thật**, và không có transaction nào bao trùm được cả hai. Chỉ cần một bên sập giữa chừng là hai bên lệch nhau.

<div class="fs-two">
<figure class="fs-fig"><a href="/assets/images/post/2026-12-15/giu-hang-flash-sale/redis-app-crash.html"><img src="/assets/images/post/2026-12-15/giu-hang-flash-sale/redis-app-crash.svg" alt="App DECR Redis thành công, pod bị kill trước khi ghi MySQL, không ai INCR trả lại" loading="lazy"></a><figcaption>Ứng dụng sập giữa hai bước: Redis đã trừ, MySQL không biết. Kết quả là <b>bán thiếu</b>.</figcaption></figure>
<figure class="fs-fig"><a href="/assets/images/post/2026-12-15/giu-hang-flash-sale/redis-failover.html"><img src="/assets/images/post/2026-12-15/giu-hang-flash-sale/redis-failover.svg" alt="Master nhận 5 DECR rồi chết trước khi đồng bộ, replica lên với số cũ, MySQL thấy kho âm" loading="lazy"></a><figcaption>Redis failover mất các lệnh DECR chưa kịp đồng bộ. Kết quả là <b>bán vượt</b>.</figcaption></figure>
</div>

Có thể vá bằng job đối soát, outbox hay saga. Nhưng mỗi miếng vá lại thêm một thành phần có thể hỏng, và giữa hai lần đối soát dữ liệu vẫn lệch. Ngoài ra, Shopify còn gặp thêm hai vấn đề với Redis: nó không phân biệt được hàng ở kho nào (multi-location), và phải vận hành thêm một cụm Redis riêng chỉ để giữ hàng.

## Những câu hỏi cần trả lời

Muốn bỏ Redis và chỉ dùng database thì phải trả lời được hết những câu này:

- Làm sao để 300 người mua cùng một sản phẩm mà không phải xếp hàng chờ một dòng?
- Sản phẩm có 50.000 cái ở 10 kho thì có cần 500.000 dòng không?
- Kệ hết giữa flash sale mà kho vẫn còn hàng thì xử lý thế nào?
- Khách bỏ giỏ thì món hàng quay về kệ bằng cách nào?
- `SKIP LOCKED` có tự sinh ra deadlock hay gap lock không?
- Đang chạy Redis thật thì chuyển sang mà không làm mất đơn bằng cách nào?

## Mỗi món hàng là một dòng, và đừng chờ dòng đang bị khóa

Thay vì một dòng `stock = 100`, ta tạo **100 dòng**, mỗi dòng là một món hàng. Giữ 3 món nghĩa là chuyển 3 dòng từ "trên kệ" sang "đang giữ" trong cùng một transaction.

Chìa khoá là `SKIP LOCKED` (có từ MySQL 8.0 và PostgreSQL 9.5). Bình thường `FOR UPDATE` gặp dòng đang bị khóa thì sẽ đứng chờ. Có `SKIP LOCKED` thì database bỏ qua dòng đó và trả về dòng chưa ai đụng tới.

<figure class="fs-fig"><a href="/assets/images/post/2026-12-15/giu-hang-flash-sale/skip-locked.html"><img src="/assets/images/post/2026-12-15/giu-hang-flash-sale/skip-locked.svg" alt="FOR UPDATE: Tx B chờ Tx A commit. SKIP LOCKED: Tx B lấy unit 4 đến 6 ngay" loading="lazy"></a><figcaption>Cùng hai transaction, cùng 6 dòng. Chỉ khác ở chỗ B gặp dòng đang khóa thì chờ hay bỏ qua. Bấm vào hình để mở bản tương tác.</figcaption></figure>

Một lượt giữ hàng có dạng như sau. Lưu ý: bài gốc chỉ nêu tên hai bảng `reservation_units`, `reserved_quantities` và khóa chính. Các cột còn lại và câu SQL là mình viết minh hoạ theo mô tả.

```sql
START TRANSACTION;

-- 1. Lấy 3 món còn trên kệ; món nào người khác đang khóa thì bỏ qua
SELECT id FROM reservation_units
WHERE shop_id = 1 AND inventory_item_id = 42 AND inventory_group_id = 7
LIMIT 3
FOR UPDATE SKIP LOCKED;            -- giả sử trả về 18, 19, 21

-- 2. Lấy khỏi kệ (luôn làm bước này TRƯỚC, xem phần thứ tự khóa)
DELETE FROM reservation_units
WHERE shop_id = 1 AND inventory_item_id = 42 AND inventory_group_id = 7
  AND id IN (18, 19, 21);

-- 3. Ghi vào danh sách đang giữ, kèm hạn giữ
INSERT INTO reserved_quantities
  (shop_id, inventory_item_id, inventory_group_id, checkout_id, quantity, expires_at)
VALUES (1, 42, 7, 'chk_9f2', 3, NOW() + INTERVAL 10 MINUTE);

COMMIT;
-- Nếu bước 1 trả về ít hơn 3 dòng: ROLLBACK, bổ sung kệ rồi thử lại, hoặc báo hết hàng
```

Hãy để ý rằng Shopify **không đánh dấu `status = 'reserved'`** trên dòng mà xoá hẳn dòng khỏi kệ rồi ghi sang bảng khác. Nhờ vậy kệ chỉ chứa hàng còn trống, câu `SELECT` không phải lọc qua hàng nghìn dòng đã giữ, và bảng luôn nhỏ.

Giỏ có nhiều sản phẩm thì Shopify gộp các câu `SELECT` bằng `UNION ALL` để lấy đủ hàng cho cả giỏ trong **một lượt gọi database** thay vì N lượt.

## Không bày hết hàng: mỗi kệ tối đa 1000 dòng

Nếu bày cả 50.000 cái áo ở 10 kho lên kệ thì riêng một sản phẩm đã tốn **500.000 dòng**. Nhân với hàng triệu sản phẩm thì bảng phình to, và mỗi lần nhập kho lại phải chèn hàng loạt dòng.

Shopify giới hạn **mỗi cặp (sản phẩm, kho) chỉ có tối đa 1000 dòng sẵn sàng**. Con số này được chọn theo tốc độ giữ hàng cao nhất mà họ đo được cho một sản phẩm ở một kho trong các đợt flash sale. Phần hàng còn lại vẫn nằm trong sổ kho (ledger). Một bước bổ sung sẽ lấy hàng từ sổ kho ra lấp kệ.

<figure class="fs-fig w"><a href="/assets/images/post/2026-12-15/giu-hang-flash-sale/unit-lifecycle.html"><img src="/assets/images/post/2026-12-15/giu-hang-flash-sale/unit-lifecycle.svg" alt="Vòng đời: trong sổ kho, bổ sung lên kệ, SKIP LOCKED sang đang giữ, thanh toán xong thành đã bán; quá hạn thì xoá và tính lại tồn" loading="lazy"></a><figcaption>Vòng đời một món hàng. Ba chỗ chứa hàng nhưng nằm chung một database, mỗi mũi tên là một transaction ACID.</figcaption></figure>

### Kệ hết giữa flash sale thì sao?

Khi một request giữ hàng thấy kệ rỗng, chính request đó sẽ **bổ sung ngay lúc ấy**. Có một khóa bảo đảm **chỉ một transaction được bổ sung tại một thời điểm**. Các request khác của cùng sản phẩm thì chờ, không cùng lúc lao vào chèn dòng (tránh "thundering herd").

<figure class="fs-fig w"><a href="/assets/images/post/2026-12-15/giu-hang-flash-sale/reserve-flow.html"><img src="/assets/images/post/2026-12-15/giu-hang-flash-sale/reserve-flow.svg" alt="Bấm thanh toán, lấy món SKIP LOCKED, đủ thì chuyển sang đang giữ và commit; thiếu thì khóa bổ sung, kho còn thì chèn dòng và thử lại, kho hết thì báo hết hàng" loading="lazy"></a><figcaption>Kệ đủ hàng thì đi thẳng hàng trên. Kệ thiếu thì rẽ xuống làn bổ sung: chỉ một transaction được bổ sung, xong quay lại lấy hàng.</figcaption></figure>

Đây là chỗ duy nhất trong thiết kế có chuyện chờ, và chỉ xảy ra khi kệ cạn. Vài request bị chậm thêm một chút, nhưng khách vẫn mua được nếu kho còn hàng.

Lượng cần bổ sung, theo cách mình hình dung (bài gốc không cho công thức):

```text
còn_bán_được = tồn_trong_sổ_kho - đang_giữ - đang_trên_kệ
cần_thêm     = min(1000 - đang_trên_kệ, còn_bán_được)
```

Bất biến cần giữ: **trên kệ + đang giữ ≤ tồn khả dụng trong sổ kho**. Đúng bất biến này thì không thể bán vượt, kể cả khi bước bổ sung chạy lệch thời điểm.

## Thanh toán xong và bỏ giỏ

Bước trừ hàng (claim) chỉ động vào `reserved_quantities`:

```sql
START TRANSACTION;
DELETE FROM reserved_quantities
WHERE shop_id = 1 AND inventory_item_id = 42 AND inventory_group_id = 7
  AND checkout_id = 'chk_9f2';
-- 0 dòng bị xoá nghĩa là lượt giữ đã hết hạn: không claim, phải giữ lại từ đầu

INSERT INTO inventory_ledger (inventory_item_id, inventory_group_id, delta, reason)
VALUES (42, 7, -3, 'order:1001');
INSERT INTO orders (...) VALUES (...);
COMMIT;
```

**Khách bỏ giỏ thì sao?** Bài gốc không mô tả cơ chế trả hàng. Một cách đơn giản và an toàn là chạy một job định kỳ xoá các lượt giữ đã quá hạn. Lần bổ sung kế tiếp sẽ tự tính lại `còn_bán_được` và đưa số hàng đó lên kệ, không cần chèn lại từng dòng.

```sql
-- chạy vài giây một lần, xoá theo lô nhỏ để không giữ khóa lâu
DELETE FROM reserved_quantities
WHERE expires_at < NOW()
LIMIT 500;
```

## Những chi tiết khóa giúp nó chạy được ở quy mô lớn

Ý tưởng thì đơn giản. Phần lớn công sức của Shopify dồn vào việc làm cho InnoDB khóa đúng những gì cần khóa, không hơn.

### Đưa cột lọc vào khóa chính: từ 2 khóa xuống 1 khóa mỗi dòng

Bản thử đầu tiên dùng khóa chính `id` tự tăng cộng với index phụ trên `(shop, item, kho)`. InnoDB khóa bản ghi trên **index phụ** mà câu `WHERE` dùng, sau đó khóa thêm bản ghi trên **clustered index**, tức là 2 khóa cho mỗi dòng. Khi chuyển khóa chính thành `(shop_id, inventory_item_id, inventory_group_id, id)`, câu truy vấn đi thẳng trên clustered index và chỉ còn **1 khóa mỗi dòng**. Khi mỗi giây có hàng nghìn lượt giữ hàng, giảm một nửa số khóa nghĩa là giảm một nửa số chỗ có thể tranh chấp.

### Gap lock khi kệ rỗng: chuyển sang READ COMMITTED

Ở mức cô lập mặc định của MySQL là `REPEATABLE READ`, khi truy vấn trên một khoảng index không có dòng nào (kệ rỗng), InnoDB sẽ khóa cả **khoảng trống** (gap lock). Khoảng này có thể gồm cả bản ghi ảo "supremum" ở cuối index. Gap lock chặn mọi lệnh chèn vào khoảng đó, nên bước bổ sung kệ đụng nhau và sinh deadlock.

Shopify chuyển riêng các transaction này sang `READ COMMITTED`, mức cô lập gần như không dùng gap lock. Đây là lần đầu codebase của họ dùng isolation level khác mặc định, nên họ phải bổ sung vào framework khả năng đặt isolation cho từng transaction.

### Thống nhất thứ tự khóa để không có vòng chờ

Ban đầu, bước giữ hàng *chèn vào* `reserved_quantities` trước rồi mới *xoá khỏi* `reservation_units`, còn bước claim lại động vào `reserved_quantities`. Các transaction khóa hai bảng theo thứ tự khác nhau nên tạo thành vòng chờ, tức là deadlock. Cách sửa: bước giữ hàng **luôn xoá khỏi kệ trước, rồi mới ghi vào danh sách đang giữ**. Bước claim chỉ động vào `reserved_quantities`.

<figure class="fs-fig"><a href="/assets/images/post/2026-12-15/giu-hang-flash-sale/lock-order.html"><img src="/assets/images/post/2026-12-15/giu-hang-flash-sale/lock-order.svg" alt="Trước: Tx 1 giữ reserved_quantities chờ reservation_units, Tx 2 ngược lại, thành vòng. Sau: cả hai khóa reservation_units trước" loading="lazy"></a><figcaption>Deadlock cần một vòng chờ. Khi mọi transaction khóa bảng theo cùng một thứ tự, chỉ còn chờ chứ không thành vòng.</figcaption></figure>

### Nghẽn thật nằm ở connection, không phải CPU

Khi load test, CPU vẫn còn dư, nhưng thread xếp hàng trong MySQL và connection ở tầng ProxySQL bị cạn. Để tìm thủ phạm, họ gắn tag vào từng câu SQL, ví dụ `/* conn_tag:checkout_completion */`. ProxySQL đọc tag này và đo xem mỗi nghiệp vụ giữ connection bao lâu. Kết quả cho thấy những đoạn code checkout *khác* giữ connection quá lâu. Họ dọn lại đường checkout và nâng `innodb_thread_concurrency`, một giá trị đã bị đặt quá thận trọng từ nhiều năm trước.

> Bài học: giữ hàng dùng chung database với giỏ hàng, thanh toán và tạo đơn. Chuyển giữ hàng về DB cũng có nghĩa là mọi đoạn code giữ connection lâu đều trở thành vấn đề của giữ hàng.

## Chuyển đổi khi hệ thống đang chạy thật

1. **Shadow mode:** mỗi lượt giữ hàng ghi vào cả Redis và MySQL. Redis vẫn là nguồn sự thật.
2. **Đối chiếu:** so sánh kết quả của hai bên cho đến khi đủ tin cậy.
3. **Đổi nguồn sự thật:** MySQL thành nguồn chính. Vẫn ghi song song, có kill switch để quay về Redis.
4. **Rollout từng pod:** từ pod ít traffic đến pod lớn nhất, mỗi pod là một cụm shard database.

Điểm đáng học: không có ngày "cắt điện" nào cả. Lúc nào cũng có đường lui, và đường lui đó luôn được giữ ấm vì vẫn đang nhận dữ liệu.

## Kết quả mùa Black Friday 2025

| Chỉ số | Giá trị |
|---|---|
| Doanh thu mỗi phút lúc đỉnh | 5,1 triệu USD (tăng 11% so với năm trước) |
| CPU database writer trong flash sale | dưới 50% |
| CPU database reader cùng thời gian | dưới 16% |
| Lượt đọc / transaction trên primary sau khi dọn checkout | giảm 50% / giảm 33% |

Số liệu theo bài viết của Shopify Engineering. Bài không công bố độ trễ hay số lượt giữ hàng mỗi giây.

Quay lại phần mô phỏng đầu bài: với 100 món, mỗi transaction giữ khóa 20 ms và 8 connection, kiểu tranh một dòng mất 2.000 ms, còn `SKIP LOCKED` mất khoảng 260 ms. Kiểu tranh một dòng thì luôn mất 100 × 20 ms, bất kể có bao nhiêu connection. Với `SKIP LOCKED`, thời gian giảm tỉ lệ với số connection, cho tới khi chạm giới hạn khác của database.

## Đánh đổi: khi nào nên dùng cách này

| Tiêu chí | Redis + DB | Một DB, mỗi món một dòng |
|---|---|---|
| Nguồn sự thật | Hai nơi, cần đối soát | Một nơi, ACID |
| Tranh chấp | Không có, Redis chạy đơn luồng | Không có, nhờ SKIP LOCKED |
| Rủi ro khi sập | Lệch số: bán vượt hoặc bán thiếu | Transaction rollback, không lệch |
| Tải lên DB primary | Thấp | Cao, cạnh tranh connection với checkout |
| Độ khó vận hành | Thêm một cụm Redis | Phải tinh chỉnh khóa: PK, isolation, thứ tự khóa, cỡ kệ |
| Yêu cầu | Redis | MySQL 8.0+ hoặc PostgreSQL 9.5+ |

**Nên dùng** khi bán vượt hoặc bán thiếu gây thiệt hại thật (hàng giới hạn, vé, slot), và database chính còn dư sức. **Chưa cần** nếu lượng truy cập nhỏ: một câu `UPDATE … WHERE stock > 0` vẫn đủ dùng, và đơn giản hơn rất nhiều.

### Những gì bài gốc chưa nói, bạn phải tự thiết kế

- Cơ chế hết hạn và trả hàng giữ về kệ cụ thể (phần dọn lượt giữ ở trên là gợi ý của mình).
- Mỗi lần bổ sung bao nhiêu dòng, và ngưỡng nào thì kích hoạt bổ sung nền thay vì đợi kệ rỗng.
- SQL đầy đủ của lượt giữ hàng và câu gộp `UNION ALL`. Các câu SQL trong bài này là minh hoạ.
- Đếm "trên kệ" và "đang giữ" thế nào cho nhất quán khi có lượt giữ hàng chạy song song. Nên có thêm một chốt chặn cuối ở bước claim: kiểm tra sổ kho không âm.

---

Nguồn: Emilie Noel, [Scaling inventory reservations](https://shopify.engineering/scaling-inventory-reservations), Shopify Engineering, 12/05/2026. Sơ đồ vẽ bằng [archify](https://github.com/tt-a1i/archify); bấm vào từng hình để mở bản tương tác.

<script>
(function () {
  var N = 100, BUYERS = 300, HOLD = 4, MS = 5; // 4 nhịp × 5 ms = 20 ms mỗi transaction
  var root = document.getElementById('fs-sim');
  if (!root) return;
  var connIn = document.getElementById('fs-conn'), connOut = document.getElementById('fs-connv'), runBtn = document.getElementById('fs-run');
  var timer = null;
  function mk(id, skip) {
    var el = document.getElementById(id), grid = el.querySelector('.fs-grid');
    grid.innerHTML = new Array(N + 1).join('<i></i>');
    return { skip: skip, cells: [].slice.call(grid.children), conEl: el.querySelector('.fs-conns'),
      big: el.querySelector('.fs-big'), sold: el.querySelector('.fs-sold'), wait: el.querySelector('.fs-wait') };
  }
  var sims = [mk('fs-hot', false), mk('fs-skip', true)];
  function busy(s) { return s.conns.some(function (c) { return c.u >= 0; }); }
  function draw(s) {
    s.units.forEach(function (v, i) { s.cells[i].className = v === 1 ? 'l' : v === 2 ? 's' : ''; });
    var w = 0;
    s.conEl.innerHTML = s.conns.map(function (c, i) {
      if (c.u >= 0) return '<b class="r">c' + (i + 1) + ' #' + (c.u + 1) + '</b>';
      if (c.w && !s.done) { w++; return '<b class="w">c' + (i + 1) + ' chờ</b>'; }
      return '<b>c' + (i + 1) + '</b>';
    }).join('');
    s.big.textContent = (Math.max(0, s.t - 1) * MS).toLocaleString('vi-VN') + ' ms';
    s.sold.textContent = s.n; s.wait.textContent = w;
  }
  function reset(s) {
    s.units = []; for (var i = 0; i < N; i++) s.units.push(0);
    s.conns = []; for (var j = 0; j < +connIn.value; j++) s.conns.push({ u: -1, left: 0, w: false });
    s.buyers = BUYERS; s.t = 0; s.n = 0; s.done = false; draw(s);
  }
  function step(s) {
    if (s.done) return;
    s.t++;
    s.conns.forEach(function (c) { if (c.u >= 0 && --c.left === 0) { s.units[c.u] = 2; s.n++; c.u = -1; } });
    s.conns.forEach(function (c) {
      if (c.u >= 0 || s.buyers === 0) return;
      var free = s.units.indexOf(0);
      if (free < 0) return;
      if (!s.skip && busy(s)) { c.w = true; return; }
      c.w = false; c.u = free; c.left = HOLD; s.units[free] = 1; s.buyers--;
    });
    if (s.units.indexOf(0) < 0 && !busy(s)) s.done = true;
    draw(s);
  }
  function stop() { clearInterval(timer); timer = null; runBtn.textContent = 'Chạy'; }
  function all() { stop(); sims.forEach(reset); }
  runBtn.addEventListener('click', function () {
    if (timer) return stop();
    if (sims.every(function (s) { return s.done; })) sims.forEach(reset);
    runBtn.textContent = 'Tạm dừng';
    timer = setInterval(function () { sims.forEach(step); if (sims.every(function (s) { return s.done; })) stop(); }, 28);
  });
  document.getElementById('fs-reset').addEventListener('click', all);
  connIn.addEventListener('input', function () { connOut.textContent = connIn.value; all(); });
  all();
})();
</script>
