# ẢNH SINH BẰNG AI (AI-GENERATED IMAGES)

## 1. Mục tiêu và phạm vi

Phần ảnh sinh bằng AI được thực hiện nhằm bổ sung các tình huống giao thông Việt Nam còn thiếu trong bộ dữ liệu CARLA S-01. Bộ dữ liệu tập trung vào góc nhìn camera hành trình phía trước xe (front-facing dashcam), bao gồm nhiều điều kiện môi trường, mật độ giao thông và tình huống che khuất khác nhau.

Theo yêu cầu của bài Lab Day 17, bộ ảnh gồm 20–30 ảnh, chia thành 5 nhóm kịch bản, mỗi nhóm tối thiểu 4 ảnh.

Bộ dữ liệu được thực hiện gồm 25 ảnh PNG, phân bố đều 5 ảnh cho mỗi nhóm. Tất cả ảnh có độ phân giải 2688 × 1512 pixel, tỷ lệ khung hình 16:9.

| Nhóm | Kịch bản | Số ảnh |
|---|---|---:|
| G1 | Trẻ em xuất hiện từ sau xe buýt đang đỗ | 5 |
| G2 | Đêm mưa, người đi bộ băng qua đường | 5 |
| G3 | Ngõ hẹp ban ngày, nhiều người và xe đỗ | 5 |
| G4 | Sương mù, xe buýt và ô tô phía trước | 5 |
| G5 | Giao thông đô thị đông đúc giờ tan tầm | 5 |
| **Tổng** | **5 nhóm kịch bản** | **25** |

## 2. Công cụ và mô hình sinh ảnh

- **Công cụ:** Google Gemini.
- **Chức năng:** AI Image Generation.
- **Phương pháp:** Sử dụng prompt bằng tiếng Anh để mô tả bối cảnh, đối tượng, góc nhìn camera, điều kiện môi trường và phong cách hình ảnh.
- **Định dạng đầu ra:** PNG.
- **Độ phân giải:** 2688 × 1512 pixel.

Các prompt được xây dựng trong quá trình thực hiện bài lab với sự hỗ trợ của ChatGPT, sau đó sử dụng trên Google Gemini để tạo ảnh. Nội dung prompt được điều chỉnh theo từng nhóm kịch bản nhằm tạo ra các tình huống giao thông khác nhau.

Phiên bản model Gemini cụ thể không được lưu lại trong quá trình tạo ảnh.

## 3. Prompt sử dụng

### G1 – Trẻ em xuất hiện từ sau xe buýt

```text
Photorealistic front-facing dashcam photograph on a Vietnamese residential street, a child stepping out from behind a parked city bus, partially occluded pedestrian, realistic vehicle proportions, natural daylight, camera height 1.6 meters, wide-angle 90-degree field of view, realistic road geometry, landscape 16:9, no watermark, no annotations.
```

### G2 – Đêm mưa, người đi bộ băng qua đường

```text
Photorealistic dashcam photograph of a Hanoi street at night during heavy rainfall, pedestrian crossing in front of traffic, wet asphalt reflecting headlights, city bus and passenger cars, realistic low-light visibility, landscape 16:9, no watermark, no annotations.
```

### G3 – Ngõ hẹp ban ngày

```text
Photorealistic dashcam photograph driving through a narrow Vietnamese residential alley in daylight, parked cars along both sides, pedestrians walking between vehicles, realistic occlusion, crowded buildings and street details, landscape 16:9, no watermark, no annotations.
```

### G4 – Sương mù

```text
Photorealistic front-facing vehicle dashcam photograph on a Vietnamese road in dense morning fog, a city bus and passenger cars ahead, pedestrian walking near the roadside, low visibility, natural atmospheric scattering, landscape 16:9, no watermark, no annotations.
```

### G5 – Giao thông giờ tan tầm

```text
Photorealistic dashcam photograph of a crowded Vietnamese urban street during rush hour, buses, passenger cars, motorcyclists and pedestrians, realistic traffic density, natural vehicle proportions and partial occlusion, landscape 16:9, no watermark, no annotations.
```

## 4. Số lượng ảnh sinh ra và giữ lại

- Số ảnh được đưa vào bộ dữ liệu: 25 ảnh.
- Số ảnh phân bố theo 5 nhóm: 5 ảnh/nhóm.
- Số ảnh có nội dung khác biệt: 24 ảnh.
- Số ảnh trùng lặp: 1 cặp, gồm G2-3.png và G2-5.png.
- Số ảnh sinh ban đầu trước khi lựa chọn: không có nhật ký thống kê.

Qua kiểm tra, G2-3.png và G2-5.png trùng nhau hoàn toàn. Đây là hạn chế về tính đa dạng của bộ dữ liệu. Cần thay một trong hai ảnh bằng ảnh mới có nội dung khác biệt để hoàn thiện bộ dữ liệu 25 ảnh độc lập.

## 5. Nhận xét chất lượng ảnh theo từng nhóm

### G1 – Trẻ em xuất hiện từ sau xe buýt

Các ảnh mô tả đường dân cư Việt Nam với nhà phố, cửa hàng, phương tiện đỗ ven đường và xe buýt. Người đi bộ hoặc trẻ em xuất hiện gần phần đầu hoặc cạnh xe buýt, tạo ra tình huống có khả năng bị che khuất bởi phương tiện lớn.

**Ưu điểm:**
- Bối cảnh đô thị Việt Nam tương đối rõ ràng.
- Có sự xuất hiện đồng thời của xe buýt và người đi bộ.
- Vị trí xe buýt và người đi bộ thay đổi giữa các ảnh.
- Phù hợp để bổ sung tình huống người đi bộ xuất hiện tại điểm mù.

**Hạn chế:**
- Các ảnh chủ yếu được tạo trong điều kiện ban ngày.
- Mức độ che khuất chưa đồng đều; một số người đi bộ đã xuất hiện khá rõ thay vì chỉ vừa xuất hiện từ sau xe buýt.

### G2 – Đêm mưa

Các ảnh thể hiện đường phố vào ban đêm, mưa lớn, mặt đường ướt và phản chiếu ánh sáng từ đèn đường, đèn xe. Có sự xuất hiện của xe buýt, ô tô và người đi bộ trong khu vực giao thông.

**Ưu điểm:**
- Thể hiện điều kiện ánh sáng yếu và thời tiết mưa.
- Có phản chiếu ánh sáng trên mặt đường.
- Bổ sung tình huống nhận diện người đi bộ trong môi trường có nhiều nguồn sáng phức tạp.

**Hạn chế:**
- G2-3.png và G2-5.png trùng hoàn toàn.
- Phản chiếu ánh sáng và vùng tối có thể làm khó xác định đường biên của đối tượng.
- Cần kiểm tra kỹ các Bounding Box người đi bộ và phương tiện ở vùng nền xa.

### G3 – Ngõ hẹp ban ngày

Các ảnh mô tả đường/ngõ đô thị hẹp với nhà dân sát đường, ô tô đỗ hai bên, xe máy và người đi bộ.

**Ưu điểm:**
- Không gian lưu thông bị giới hạn bởi các phương tiện đỗ ven đường.
- Có nhiều đối tượng xuất hiện gần nhau.
- Bổ sung bối cảnh ngõ hẹp khác với những tuyến đường rộng ở các nhóm còn lại.

**Hạn chế:**
- Người và phương tiện ở xa có kích thước nhỏ.
- Một số đối tượng có thể bị che khuất bởi xe đỗ.
- Cần phân biệt người điều khiển xe hai bánh với phương tiện theo đúng taxonomy của bài.

### G4 – Sương mù

Các ảnh mô tả đường có sương mù dày, xe buýt và ô tô ở phía trước, người đi bộ xuất hiện ở khu vực ven đường.

**Ưu điểm:**
- Sương mù ảnh hưởng rõ đến tầm nhìn.
- Có sự xuất hiện của người đi bộ và phương tiện.
- Bổ sung điều kiện thời tiết bất lợi khác với tình huống đêm mưa.

**Hạn chế:**
- Đối tượng ở xa có độ tương phản thấp.
- Khó xác định chính xác đường biên trong vùng sương mù.
- Cần tránh mở rộng Bounding Box dựa trên phần vật thể không thực sự quan sát được.

### G5 – Giao thông giờ tan tầm

Các ảnh mô tả đường phố đô thị đông đúc với nhiều ô tô, xe buýt, người đi bộ và xe hai bánh.

**Ưu điểm:**
- Mật độ đối tượng cao.
- Có nhiều tình huống che khuất giữa người và phương tiện.
- Phù hợp để bổ sung các trường hợp nhận diện nhiều đối tượng trong một khung hình.

**Hạn chế:**
- Các đối tượng ở gần nhau khiến Bounding Box có nguy cơ chồng lấn.
- Người điều khiển xe hai bánh cần được gán đúng class `person`; không gán class cho bản thân xe máy.
- Các đối tượng sát mép ảnh cần được kiểm tra thuộc tính `truncated`.

## 6. Lỗi và hạn chế thường gặp

Qua rà soát bộ ảnh, xác định các vấn đề sau:

1. **Ảnh trùng lặp:** G2-3.png và G2-5.png trùng hoàn toàn, làm giảm tính đa dạng thực tế của dữ liệu.
2. **Watermark:** Các ảnh xuất hiện biểu tượng lấp lánh ở góc dưới bên phải, mặc dù prompt đã yêu cầu không có watermark.
3. **Đối tượng nhỏ:** Người đi bộ và phương tiện ở xa khó xác định chính xác đường biên, đặc biệt trong nhóm G3 và G4.
4. **Che khuất:** Các tình huống có nhiều đối tượng gần nhau, đặc biệt trong G2 và G5, cần được kiểm tra kỹ.
5. **Tính nhất quán hình học:** Ảnh AI có thể tạo ra các chi tiết không hoàn toàn chính xác về tỷ lệ, khoảng cách hoặc quan hệ không gian giữa các vật thể.

Những vấn đề này cho thấy ảnh sinh bằng AI cần được kiểm tra và chọn lọc trước khi đưa vào bộ dữ liệu huấn luyện.

## 7. Thống kê annotation

Sau khi sinh ảnh, bộ dữ liệu được gán nhãn Bounding Box theo ba class được quy định trong bài lab: `person`, `car` và `bus`.

Kết quả thống kê từ file annotation hiện tại:

| Class | Số Bounding Box |
|---|---:|
| person | 140 |
| car | 83 |
| bus | 27 |
| **Tổng** | **250** |

Quy tắc gán nhãn:
- `person`: Người đi bộ và người đang điều khiển xe hai bánh.
- `car`: Ô tô con, xe tải và xe van.
- `bus`: Xe buýt và xe khách.
- Không gán nhãn xe máy và xe đạp.
- Bounding Box bao sát phần vật thể nhìn thấy.
- Bỏ qua vật thể nhỏ hơn khoảng 20 × 20 pixel.
- Đánh dấu `occluded` khi đối tượng bị che khuất.
- Đánh dấu `truncated` khi đối tượng bị cắt bởi biên ảnh.

File annotation được xuất theo định dạng CVAT for images 1.1 và lưu tại `ai_images/boxes.xml`.

Các thống kê trên phản ánh file XML hiện tại và cần được rà soát trực quan lần cuối trên CVAT trước khi sử dụng làm dữ liệu cuối cùng.

## 8. So sánh ảnh AI với ảnh CARLA

| Tiêu chí | Ảnh AI (Gemini) | Ảnh CARLA |
|---|---|---|
| Bối cảnh | Linh hoạt tạo nhiều bối cảnh giao thông Việt Nam theo prompt | Phụ thuộc bản đồ và tài sản 3D |
| Thời tiết | Dễ mô tả đêm mưa, sương mù và điều kiện ánh sáng | Có thể cấu hình thời tiết có kiểm soát |
| Tính lặp lại | Phụ thuộc model và prompt | Tốt hơn khi giữ nguyên cấu hình mô phỏng và seed |
| Hình học | Có thể xuất hiện chi tiết không nhất quán | Có cấu trúc không gian 3D rõ ràng hơn |
| Annotation | Cần gán nhãn và kiểm tra thủ công | Có thể khai thác nhãn từ simulator |
| Độ phân giải | 2688 × 1512 pixel | Kịch bản S-01 quy định 960 × 540 pixel |
| Hạn chế | Có thể trùng ảnh, watermark và lỗi sinh ảnh | Phụ thuộc chất lượng asset và độ đa dạng kịch bản |

### Ưu điểm của ảnh AI

- Có thể bổ sung nhanh các bối cảnh giao thông Việt Nam còn thiếu.
- Linh hoạt thay đổi điều kiện ánh sáng, thời tiết và mật độ giao thông.
- Có thể tạo nhiều tình huống mà không cần xây dựng thêm môi trường mô phỏng 3D.
- Hình ảnh có độ chi tiết cao và bối cảnh tương đối chân thực.

### Hạn chế của ảnh AI

- Không kiểm soát chính xác các thông số vật lý, vị trí và chuyển động của từng đối tượng như trong CARLA.
- Có thể xuất hiện ảnh trùng lặp, watermark và các chi tiết hình học không nhất quán.
- Không có Ground Truth annotation tự động, cần gán nhãn và kiểm tra thủ công.
- Khả năng tái tạo chính xác cùng một kịch bản phụ thuộc vào model và prompt.

### Đánh giá chung

CARLA phù hợp khi cần kiểm soát các tham số mô phỏng, tái lập tình huống và khai thác nhãn từ môi trường 3D.

Ảnh AI sinh bằng Gemini phù hợp khi cần mở rộng độ đa dạng của dữ liệu, đặc biệt là các bối cảnh giao thông Việt Nam và những tình huống khó có thể tạo nhanh bằng mô phỏng.

Hai nguồn dữ liệu có vai trò bổ trợ cho nhau. Không nên xem ảnh AI là nguồn thay thế hoàn toàn cho dữ liệu CARLA.

## 9. Kết luận

Bộ dữ liệu sinh bằng Google Gemini hiện có 25 ảnh thuộc đủ 5 nhóm kịch bản, đáp ứng yêu cầu về số lượng file và phân bố nhóm của bài Lab Day 17.

Các nhóm đã bổ sung được những tình huống khác nhau gồm người đi bộ gần xe buýt, giao thông đêm mưa, ngõ hẹp, sương mù và giao thông đô thị đông đúc.

Quá trình thực hiện cho thấy công cụ sinh ảnh bằng AI có khả năng hỗ trợ mở rộng dữ liệu giao thông nhanh chóng và linh hoạt. Tuy nhiên, ảnh đầu ra vẫn cần được chọn lọc, kiểm tra tính đa dạng và gán nhãn thủ công để bảo đảm chất lượng.

Trước khi chốt dữ liệu cuối cùng cần:
- Thay một ảnh G2 bị trùng bằng ảnh mới có nội dung khác biệt.
- Rà soát Bounding Box ở nhóm G5 và các đối tượng nhỏ, bị che khuất.
- Kiểm tra watermark và tính nhất quán của dữ liệu.
- Cập nhật lại XML sau khi thay đổi danh sách ảnh.

Sau khi hoàn thành các bước trên, bộ ảnh AI có thể được sử dụng làm nguồn dữ liệu bổ sung cho bộ CARLA, góp phần tăng tính đa dạng của các tình huống giao thông trong bài thực hành.