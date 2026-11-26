# Báo cáo Day 13 — HoangThuHuong, 2A202603143

> **Cách dùng mẫu này:** đổi tên file thành `<MSSV>_<HoTen>.md` (họ tên không dấu, viết liền), ví dụ `2A202600123_NguyenVanAn.md`. Đổi tên, đừng chép thành file thứ hai.
>
> Xoá mọi dấu TODO và dòng gợi ý (dòng bắt đầu bằng `>`). Mỗi con số lấy từ **bảng A** hoặc **phiếu tự kiểm** trong `submission/`, kèm đơn vị (m, °). Ảnh để trong `report/individual/images/` (nộp LMS trong file zip, không commit); trong báo cáo chỉ ghi **tên file ảnh**. Báo cáo này nằm trên repo public: không chép biển số, chữ trên biển hiệu hay biển chỉ đường, tên đường, địa danh; nhắc tới bạn khác thì ghi MSSV, không ghi họ tên. Cả báo cáo ~2 trang.

## 1. Kết luận trước
mã số, task `D13-…`, 10 frame của bạn; hệ điều hành, trình duyệt, phiên bản CVAT (tên tài khoản → About); MSSV bạn ngồi cạnh. Rồi 2–3 câu: tổng bao nhiêu cuboid, frame nào ít nhất và vì sao; `selfcheck` cờ bao nhiêu cuboid trên tổng số; bạn tin phần nào nhất và phần nào còn yếu nhất (hướng, đáy, kích thước, class, vật xa).
- MSSV: 2A202603143
- Tên task CVAT: D13-2A202603143
- 10 frame đã gán nhãn
[s01f04, s01f45, s02f02, s02f31, s03f17, s03f42, s04f08, s04f44,s05f07, s05f37]
- Hệ điều hành: MacOS
- Trình duyệt: Chrome
- Phiên bản CVAT: CVAT Comm
unity v2.74.1
- MSSV của người ngồi cạnh:
- Tổng số cuboid: 119 cuboid
- Frame có ít cuboid nhất và lý do: s03f42 (5) lý do: đường vắng, xung quanh làn đường có nhiều cây chắn như hàng rào.
- Số cuboid có self-check flag: 7
- Phần bạn tin chắc nhất: hướng di chuyển của object, kích thước những vật ở gần.
- Phần còn yếu nhất: hướng, đáy, kích thước, class hoặc vật xa: vật ở xa hoặc người đi đường bị khuất sẽ cần nhớ hướng di chuyển và đoán kích thước.
- Mô tả ngắn cách dùng CVAT: 
1. Xác định hướng di chuyển của camera, sau đó nội suy hướng di chuyển của những xe cùng chiều. 
2. Gắn nhãn những xe gần, rõ, cùng chiều trước, lần lượt từ BEV, Side, Front. 
3. Copy shape của object rõ ràng nhất, sử dụng lại cho những object cùng chiều / cùng class. 
4. Gắn nhãn những object ngược chiều. 
5. Gắn nhãn những object nhỏ (người lái xe, người đi bộ, edge case). (Note: trong quá trình gắn nhãn, reference với ảnh 2D để kiểm tra và đếm object, xem cuboid có xuất hiện / bỏ sót vật thể nào không).

cách dùng CVAT, 3 dòng: 
**đổi góc nhìn** (nhìn từ trên xuống, xoay, dời): sử dụng chuột kéo thả, zoom in/out, hoặc các phím tắt (UIOJKL + Option); **vẽ và chỉnh một cuboid** (Shape, nháy đúp, Top/Side/Front): Ấn nút Draw a cuboid hoặc phím tắt N để chuẩn bị vẽ object mới, đưa chuột tới nơi cần vẽ và click đúp, lần lượt chỉnh kích thước box theo thứ tự Top/Side/Front (nhớ bật Cuboid orientation trước để chỉnh hướng di chuyển cho khớp); **bật mũi tên hướng** (Cuboid orientation) và xem cuboid trên ảnh camera (`preview`).

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ. Ảnh: `t1-<frame>-3d`, `t1-<frame>-top` (ảnh nhìn từ trên xuống, có đánh dấu phía trước, +x, +y).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f04 | phía trước xe theo hướng -y của ảnh | phẳng; 1,7m | 9.66 | Truck, Car | Truck, Car | Cụm thưa ở đằng xa phía trước / sau, không đủ điểm để đọc rõ |
| s01f45 | phía trước xe theo hướng -y của ảnh | phẳng; 1,7m | 9.45 | không thấy rõ bằng điểm cuboid | Car, Cyclist, Pedestriant | Cụm phía trước và hai bên không đủ điểm để đọc rõ |

3 điều **chỉ camera** cho biết và 3 điều **chỉ LiDAR** cho biết, lấy từ chính hai frame trên.
**Chỉ camera**:
s01f45: phía trước object (s01f45,idx:1,Car,) có nhiều xe nhìn thấy trên ảnh 2D, nhưng trên lidar điểm ảnh thưa, gần như không nhìn thấy.
s01f45: bên phải trên object (s01f45,13,Car), cam03 có xuất hiện Cyclist, Car, nhưng trên lidar điểm ảnh thưa, không thấy rõ.
s01f04: cam08 cho thấy có xe bus, car. Nhưng trên liDAR chỉ nhìn thấy ~15% điểm ảnh của object.

**Chỉ LiDAR**:
s01f04: cam01 phía phải trên, ở xa không nhìn rõ object, nhưng trên liDAR vẫn thấy khoảng 15% điểm ảnh.
s01f45: cam01 cho thấy car object bị che khuất nhiều, trên liDAR vẫn cho thấy ~30% điểm ảnh.
s01f45: cam01 cho thấy phía ngã tư có object Car nhưng khá nhỏ, trên liDAR vẫn thấy được ~15-30% điểm ảnh.


Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
|s02f02|Cạnh dưới ảnh Top, hướng phía trước là -y | có vài cụm điểm ảnh thưa ở hướng -y và y |
|s02f31|Cạnh dưới ảnh Top, hướng phía trước là -y  | cụm ảnh thưa hướng x, y, -y |
|s03f17| Cạnh dưới ảnh Top, hướng phía trước là -y | không có |
|s03f42|Cạnh dưới ảnh Top, hướng phía trước là -y | không có |
|s04f08|Cạnh dưới ảnh Top, hướng phía trước là -y  | không có |
|s04f44|Cạnh dưới ảnh Top, hướng phía trước là -y  | không có |
|s05f07|Cạnh dưới ảnh Top, hướng phía trước là -y  | không có |
|s05f37|Cạnh dưới ảnh Top, hướng phía trước là -y  | phía bên trái (x) có một chiếc xe nhưng không nằm trong các class có trong guideline|

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f04, 6 | Car | Có | Có | Có [images/t2-a-car.png] | Có |
| (b) xe buýt hoặc xe tải | s04f08, 14 | Bus | Có | Có | Có [images/t2-b-bus-truck.png] | Có |
| (c) người đi bộ hoặc xe hai bánh | s03f17, 1| Có | Có | Có | Có [images/t2-c-ped-cyclist.png] | Có |

TODO(học viên): vòng hiệu chuẩn: cuboid của bạn lệch so với các bạn ở điểm nào, cả lớp chốt cách hiểu guideline nào? Và các vật bạn **bỏ qua vì không đủ cơ sở** (frame, vị trí, mô tả, loại nghi vấn như UNCERTAIN_CLASS / LOW_VISIBILITY), hoặc ghi "không có".

## 4. Bốn hiện tượng chất lượng (Bước 4)
Nguyên nhân ghi là **giả thuyết**. Frame mượn thì ghi rõ nguồn: task chung, hoặc MSSV của bạn cho mượn.

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s01f45`, `t4-1-bong-che.png`, task của tôi | Các xe ở gần có thể chặn tia LiDAR truyền tới vùng phía sau nó. | Vùng phía sau 3 xe gần như ít hoặc không có điểm, trong khi các vùng hai bên vẫn có điểm. Đây là vùng chưa quan sát được, không nên xem ngay là đường trống. | Nếu vẫn suy luận được vật phía sau, tạo cuboid bao phần quan sát/suy luận hợp lý và bật `occluded`; không kéo cuboid quá rộng vào vùng không có bằng chứng. |
| 2. Thưa ở xa | `s04f08`, `t4-2-thua-o-xa.png`, task của tôi; `idx 14` ở khoảng 51.5 m có 53 điểm | Khoảng cách xa làm mật độ điểm giảm; nguyên nhân cụ thể của độ thưa là giả thuyết từ khoảng cách và góc phản xạ. | Vật ở xa chỉ còn ít điểm, biên và hình dạng khó xác định. Cuboid `s04f08, idx 14` nằm ở vùng `>=50 m`, nên cần thận trọng khi đánh giá. | Chỉ gán khi còn khoảng 15–20% thể tích hoặc có đủ cơ sở suy luận; nếu không đủ cơ sở thì bỏ qua và ghi `LOW_VISIBILITY`, không nới cuboid tùy ý. |
| 3. Phản xạ thấp / ít điểm bất thường | `s03f42`, `t4-3-phan-xa-thap.png`, task của tôi | Màu tối, kính hoặc bề mặt phản xạ kém có thể làm tín hiệu LiDAR yếu; đây chỉ là giả thuyết, không kết luận từ intensity đơn lẻ. | So với vật cùng khoảng cách, một vật có thể có ít điểm hơn hoặc intensity thấp hơn; cần đối chiếu camera và point cloud. | Không dùng số điểm ít để tự đổi class hoặc nới hộp; ghi nhận độ không chắc chắn, chỉ gán khi hình dạng/vị trí đủ cơ sở. |
| 4. Điểm lạ | không có | không có | không có | Không gán cụm điểm này thành vật thể. Chỉ tạo cuboid cho vật có hình dạng/vị trí phù hợp; ghi lại như điểm bất thường trong QC. |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202603143-bangA.csv`; số điểm lấy từ cột `points_in` của `D13-2A202603143-tukiem.csv`. Mặt đường khoảng −1,7 m: z đáy lệch hơn 0,3 m là lơ lửng hoặc chìm.

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---:|---:|---:|---:|---:|---:|---|
| s04f08, 1, Car | -0.887 | 1.688 | -1.731 | 8.40 | 8.446 | 272.1 | Chạm đường; `ground_gap_m = 0.05` |
| s04f08, 7, Truck | -0.372 | 2.936 | -1.840 | 20.21 | 20.212 | 85.0 | Chạm đường trong ngưỡng; `ground_gap_m = 0.35` |
| s04f08, 8, Bus | -0.464 | 3.311 | -2.120 | 20.16 | 20.163 | 85.0 | Chạm đường; `ground_gap_m = 0.19` |

(a) Cuboid **gần nhất** là `s03f17, idx 2, Car`: `dist_m = 3.18 m`, `r ≈ 3.297 m`. Cuboid **xa nhất** là `s03f42, idx 5, Car`: `dist_m = 76.24 m`, `r ≈ 76.243 m`.

(b) Một cuboid xe hai bánh trong bảng A: `s03f17, idx 4, Cyclist`, có kích thước `l = 1.433 m`, `w = 0.759 m`, `h = 1.708 m`. Một cuboid xe con: `s04f08, idx 1, Car`, có kích thước `l = 4.202 m`, `w = 1.900 m`, `h = 1.688 m`. Đối chiếu với bảng kích thước 4.3 và ghi bổ sung chiều nào ngoài khoảng cùng nguyên nhân quan sát được nếu có.

(c) Ví dụ xe có yaw gần hướng 270°: `s04f08, idx 1, Car`, `yaw_deg = 272.1°`. Ví dụ xe có yaw gần hướng 90°: `s04f08, idx 7, Truck`, `yaw_deg = 85.0°`. Cần đối chiếu thêm mũi tên trong CVAT để xác định cùng chiều hay ngược chiều trong ngữ cảnh frame.

Mật độ theo khoảng cách (4 cuboid ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---:|---:|
| s04f08, 6, Car | 7.57 | 2724 |
| s04f08, 1, Car | 8.40 | 2201 |
| s04f08, 10, Car | 12.90 | 1250 |
| s04f08, 12, Car | 27.76 | 210 |

Trong bốn cuboid trên, số điểm giảm khi khoảng cách tăng: từ 2724 điểm ở 7.57 m xuống 210 điểm ở 27.76 m. Điều này phù hợp với hiện tượng vật ở xa nhận được ít điểm LiDAR hơn; không suy ra một tỷ lệ cố định từ bốn mẫu.

Hai cuboid đã có cảnh báo trong phiếu tự kiểm là `s04f08, idx 9, Car`: 640 điểm, 258 điểm sát ngay ngoài mép; và `s04f08, idx 11, Car`: 269 điểm, 130 điểm sát ngay ngoài mép. Bổ sung lịch sử thao tác CVAT cho hai cuboid đã sửa sau `preview`/`selfcheck`: `<frame, idx, sửa gì>`. Nếu giữ nguyên hai cảnh báo trên, ghi lý do quan sát trong CVAT.

Đối kiểm: bổ sung MSSV người đã kiểm chéo, hai số đã đối chiếu từ bảng A, và ghi rõ khớp hay lệch cùng cách xử lý nếu lệch.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

**Ý nghĩa của nhãn:** Mô hình cần học vị trí và kích thước vật thể trong không gian 3D nên cuboid được đo bằng mét, thay vì chỉ dùng tọa độ pixel trong ảnh camera. Vật thưa điểm cần quy tắc riêng vì khoảng cách xa, che khuất hoặc bề mặt phản xạ yếu làm số điểm giảm; không thể áp dụng cùng mức bằng chứng như với vật có point cloud dày.

**Cách dùng AI:**

- Công cụ: Claude Sonnet 5.5.
- Câu hỏi chính: giải thích quy trình CVAT, hệ tọa độ/yaw, ý nghĩa các cột trong report, cách chạy `sync` và cách tổ chức báo cáo.
- Cách sử dụng kết quả: dùng phần giải thích để hiểu quy trình và kiểm tra cấu trúc report; cuboid được gán thủ công trong CVAT, còn các số liệu trong phần §5 được đối chiếu từ các file output của lab.

**Điều còn chưa chắc:** Một số vật ở xa hoặc bị che có thể còn thiếu điểm nên class, biên cuboid và hướng yaw cần được kiểm tra lại trong CVAT. Hai cảnh báo điểm sát ngoài mép ở `s04f08, idx 9` và `s04f08, idx 11` vẫn cần đối chiếu hình ảnh/point cloud để phân biệt giữa cuboid hơi chật và điểm của vật bên cạnh. Chưa ghi nhận lỗi mới sau hạn.
