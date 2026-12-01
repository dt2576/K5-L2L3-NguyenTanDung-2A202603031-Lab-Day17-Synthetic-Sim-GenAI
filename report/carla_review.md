# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt trắng xanh chắn ngang đường trước khối nhà đỏ; người áo nâu ở giữa lệch phải, toàn thân rõ. Trời tối, mặt đường có vùng bóng ướt nhưng không thấy vệt mưa rõ; chưa có pha người ló ra từ điểm mù.
- Nhận xét nhãn: Box bus #1 bao cả gương phải; person #3 sát đầu và chân, mask tách người khỏi thân xe tốt ở mức quan sát. Không thấy thiếu nhãn đối tượng rõ; các car có box null không phải nhãn thừa.
- Cần cải thiện kịch bản: Giữ bố cục làm mẫu dễ; thêm người xuất hiện từ đầu xe buýt với visibility tăng dần, thử precipitation 60 và wetness 80 để tăng dấu hiệu đêm mưa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt nằm ngang sát tường phải, phần đuôi chiếm vỉa hè có cây; thân cây hiện ngay trong vùng thân xe. Đường có phản chiếu đèn, người bên phải rõ; bố trí bus–cây thiếu hợp lý, nghi giao cắt hình học nhưng cần tọa độ 3D để xác nhận va chạm.
- Nhận xét nhãn: Mask bus chừa thân và tán cây phía trước, visibility 0,938 phù hợp che khuất; box rộng chứa vùng cây là hợp lệ với box chữ nhật. Person #3 được bao sát, chưa thấy lỗi class hay tràn mask rõ.
- Cần cải thiện kịch bản: Dời vị trí spawn bus khỏi gốc cây/vỉa hè và kiểm tra collision trước chụp; giữ khoảng cách 10–12 m nhưng đổi yaw để xe không chiếm vùng cây.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Tại giao lộ có đèn tín hiệu và cột đèn, người nằm gần vạch vàng ở giữa ảnh. Xe buýt gần ngang đường, người rõ; đường bóng nhẹ và nền mờ nhưng mưa chưa rõ, chưa thấy xe con độc lập.
- Nhận xét nhãn: Hai đối tượng bus #1 và person #3 có box/mask phù hợp phần nhìn thấy; mép chân người hơi mềm trong RGB nên chưa kết luận sai biên vài pixel. Visibility người 0,999 không phải che khuất đáng kể.
- Cần cải thiện kịch bản: Thêm xe con tiến vào giao lộ ở khoảng cách khác nhau, giữ một phần đường thoát; lấy cả pha người vừa ra khỏi đầu bus để tăng giá trị nhận diện nguy cơ.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây lớn ở trái che đuôi xe buýt; người đi sát lề trái, xe con đỏ nằm xa bên phải. Có đường ướt và đèn nền, nhưng bus chiếm cả vùng vỉa hè; vị trí người chưa thể hiện rõ băng qua giữa làn.
- Nhận xét nhãn: Mask bus loại vùng cây che, visibility 0,926; person #3 rõ toàn thân, car #16 bên phải có box 129×39 px phù hợp hình xe thấp trong phối cảnh. Không thấy nhãn thiếu ở ba đối tượng rõ.
- Cần cải thiện kịch bản: Đặt điểm bắt đầu người trên vỉa hè rồi cho đi xuống lòng đường trước đầu bus; dịch bus ra khỏi lề trái, thêm frame người bị cây/bus che từng phần.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất lớn, đuôi gần mép trái và đầu sát khu vực chậu hoa bên phải; người áo nâu ở giữa đường. Ánh sáng khá mạnh so với kỳ vọng đêm mưa; tương quan bánh xe, bóng và mặt đường tạo cảm giác xe nhấc khỏi nền, cần kiểm tra tiếp xúc 3D.
- Nhận xét nhãn: Bus và người có mask/box sát ở mức quan sát. Car #4 chỉ còn box 77×5 px, 55 pixel, visibility 0,012 dưới gầm; không đủ hình dạng nhận diện xe bằng RGB, nên đánh dấu ignore/lọc cho detection thay vì kết luận sai class.
- Cần cải thiện kịch bản: Đưa bus về vùng 10–12 m có đo bằng transform, kiểm tra bánh chạm mặt đường; đổi vị trí xe con để thấy ít nhất một phần thân thay vì chỉ dải dưới gầm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường cong cạnh nhà mái đỏ, bus chắn cả hướng đi và người ở nửa phải. Tư thế người hợp lý, có vùng phản chiếu dưới xe; đầu bus rất gần lề/rào, chưa thấy quá trình vượt qua điểm mù.
- Nhận xét nhãn: Box bus chứa cả gương phải; mask không phủ lên person #3, box người sát bàn chân và tay. Chưa thấy lỗi gán nhầm lớp hay bỏ sót vật thể rõ trong cảnh.
- Cần cải thiện kịch bản: Lùi điểm đặt bus khỏi rào, biến thiên yaw quanh hướng ngang để tạo khe nhìn; thêm người đi ngược chiều và chụp trước/sau khi người tới giữa đường cong.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe con tối màu bị cắt ở mép trái, một phần xe khác lộ dưới gầm bus; người ở gần giữa. Bối cảnh nhà đỏ và đảo/vỉa hè trái tạo nhiều tầng che khuất, nhưng người chính vẫn rõ toàn thân; mưa khó thấy.
- Nhận xét nhãn: Car #12 được clip tại x=0, box 207×71 px phù hợp phần nhìn thấy; car #7 dưới gầm chỉ 82×18 px, visibility 0,183, nên đưa vào nhóm ignore cho detection nhỏ. Bus/người có biên mask hợp lý; box chồng nhau do che khuất là bình thường.
- Cần cải thiện kịch bản: Giữ ca cắt mép ảnh, bổ sung xe trái vào trọn khung ở frame khác; điều chỉnh xe dưới gầm lệch sang bên bus để tạo chuỗi che khuất có hình dạng nhận diện được.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm có cột trái và tường gạch sáng mạnh bên phải; người đứng trước phần bánh sau bus, mặt đường phản chiếu rõ. Đây là ca ánh sáng nhân tạo hữu ích, nhưng không quan sát được mưa ngoài trời và bus gần chắn kín bề ngang hầm.
- Nhận xét nhãn: Person #3 và bus #1 bám đối tượng; car #2 chỉ là dải 38×9 px, 185 pixel, visibility 0,031 sát gầm trái, không đủ bằng chứng nhận diện hình dạng từ RGB. Nên ignore dải xe này, không coi cột/tường là thiếu nhãn trong bộ ba lớp.
- Cần cải thiện kịch bản: Chụp thêm ở cửa hầm để cùng thấy mưa và chuyển tiếp sáng–tối; dịch xe con sang khe bên bus, kiểm tra khoảng hở bus với cột/tường.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bus nằm ngang trước dãy nhà trắng có nhiều điều hòa; người ở nửa phải gần vạch trắng. Mặt đường có mảng phản chiếu nhưng thiếu dấu hiệu mưa rõ; bố cục sát lề phải cần kiểm tra khoảng hở đầu xe.
- Nhận xét nhãn: Box bus gồm gương ngoài thân nên có khoảng nền ở góc, không phải box rộng sai; person #3 có mask tách khỏi bánh và thân xe. Chưa thấy lỗi annotation rõ tại các đối tượng nhìn được.
- Cần cải thiện kịch bản: Dịch đầu bus khỏi vỉa hè, thêm người đi từ sau đầu xe về phía camera; thử sun altitude −12° và kiểm soát exposure để tăng khó mà vẫn giữ người nhận diện được.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong giữa nhà thấp và cây tối; người ở phía trái trước bánh sau bus. Phản chiếu mặt đường có các mảng hình học với ranh thẳng nổi bật, nghi chuyển tiếp vật liệu/render; không xác nhận bánh lơ lửng chỉ bằng bóng trong ảnh.
- Nhận xét nhãn: Hai box bus/person đúng vị trí, mask người không dính vào bánh sau. Không thấy vật rõ khác thiếu nhãn; biên mềm do dựng hình chưa đủ để kết luận mask lệch.
- Cần cải thiện kịch bản: Thử thay vật liệu/wetness và vị trí đèn để giảm mảng phản chiếu có ranh hình học; thêm người ở phía đầu bus thay vì chỉ trước bánh sau.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường có mũi tên chỉ hướng, tường gạch và cây phải; người nhỏ hơn một số ảnh gần, đứng trước thân xe. Đường sáng, có các ô phản chiếu ranh thẳng; đêm thể hiện qua bầu trời nhưng mưa vẫn khó nhận ra.
- Nhận xét nhãn: Bus #1 và person #3 có mask liền theo hình đối tượng, box người 38×115 px vẫn đủ dùng detection. Không thấy lỗi thiếu/thừa nhãn rõ ở các vật thể thuộc ba lớp.
- Cần cải thiện kịch bản: Giữ mẫu ở tỷ lệ nhỏ này, bổ sung bus xa hơn và gần hơn; thay góc đèn/độ nhám đường để kiểm tra các ô phản chiếu, tăng precipitation theo từng mức thay vì chỉ một thời tiết.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus chiếm phần lớn chiều ngang, đuôi gần mép trái; người ở trước bánh sau, trên vùng vạch vàng. Nhà cao tầng và mặt đường sáng làm cảnh khá dễ; bề mặt ướt có nhưng không thấy mưa rõ.
- Nhận xét nhãn: Person #3 có box 52×146 px sát phần nhìn thấy; bus chưa bị cắt tại biên trái nên không cần cắt box giả tạo. Mask tách người khỏi thân bus tốt ở mức hiển thị, không thấy lỗi class.
- Cần cải thiện kịch bản: Giảm kích thước bus trên ảnh bằng cách tăng khoảng cách lên 14–16 m cho một nhóm bổ sung; chuyển người sang đầu bus và thêm pha chỉ lộ nửa thân.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bus cạnh tường đá bên phải, người nằm trong vùng tối trước thân xe; đèn pha tạo đốm rất sáng trên tường. Một xe con chỉ ló bên trái và dải xe khác dưới gầm; độ tương phản cao hữu ích, mưa chưa rõ.
- Nhận xét nhãn: Car #17 chỉ lộ 23×29 px, visibility 0,265: giữ có cờ che khuất nhưng cần kiểm tra thủ công khi huấn luyện. Car #2 80×6 px, visibility 0,028 nên ignore; bus/người có box đúng vùng và mask không tràn tường sáng.
- Cần cải thiện kịch bản: Giảm chênh sáng bằng điều chỉnh đèn/exposure có kiểm soát; dịch xe con trái thêm ra ngoài bus và thêm người bước vào vùng tối từ sau đầu xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tại đoạn tường đá, xe con đỏ bị cắt ở mép phải, người trước nửa trái bus. Ánh sáng đường rõ, phản chiếu có nhưng mưa khó thấy; đây là ca phương tiện đi qua sau bus và bị giới hạn khung hình.
- Nhận xét nhãn: Car #14 có box tới x=959, được clip đúng mép ảnh; visibility 0,968 không có nghĩa là xe nguyên vẹn trong khung. Mask xe đỏ, bus và người đúng lớp, chưa thấy bỏ sót đối tượng rõ.
- Cần cải thiện kịch bản: Giữ ca cắt mép, bổ sung frame xe đỏ vào giữa khung và bị bus che nhiều hơn; đổi chiều đi người để tránh lặp cùng mẫu hình.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người ở sát đầu bus bên phải, trước tường đá; bánh sau bus nằm trên vùng lề trái. Mặt đường có bóng đèn và vùng ướt, nhưng người đã hiện rõ chứ chưa là ca bất ngờ từ sau xe.
- Nhận xét nhãn: Person #3 visibility 0,999, box bao cả chân và tay; mask người che đúng phần bánh bus phía sau. Bus có gương phải trong box; chưa thấy lỗi nhãn rõ.
- Cần cải thiện kịch bản: Lấy sớm hơn khi người mới ló khỏi đầu bus, bổ sung bước từ lề xuống đường; chỉnh yaw và vị trí bus để không đặt bánh trên mép vỉa hè.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có thêm người áo xanh đứng trên vỉa hè phải cạnh ghế và thùng rác; người áo nâu ở lòng đường sát đầu bus. Hai vị trí người tạo giá trị phân biệt người ven đường với người băng qua; ánh sáng khá đều, đường có phản chiếu.
- Nhận xét nhãn: Cả person #3 và #7 đều được gán, box riêng sát toàn thân; bus mask không tràn sang ghế/thùng rác. Không phát hiện thiếu nhãn người áo xanh hay nhầm hai người thành một instance.
- Cần cải thiện kịch bản: Giữ cấu hình hai người, cho người trên vỉa hè bắt đầu bước xuống ở một nhánh; biến thiên tốc độ và thời điểm xuất hiện để tạo tương tác thay vì chỉ đứng nền.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus lớn trước tường gạch, người ở nửa trái trên vạch vàng. Mặt đường có nhiều mảng bóng ranh hình học; tỷ lệ bus/người rõ nhưng lặp kiểu bố cục những ảnh trước, không có người bị che đáng kể.
- Nhận xét nhãn: Box person #3 sát người, mask tách khỏi bánh sau; bus #1 không bị cắt mép ảnh dù rất lớn. Chưa thấy lỗi lớp hay đối tượng rõ thiếu nhãn; các mảng đường không thuộc ba lớp cần gán.
- Cần cải thiện kịch bản: Đổi yaw bus và hướng đi người, chọn frame theo trạng thái che khuất; thử vật liệu đường/chiếu sáng khác để kiểm tra các mảng bóng vuông.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rất lớn trên đoạn có mũi tên rẽ phải, hàng rào trắng và cây; người gần giữa lệch phải rõ toàn thân. Đầu xe sát vỉa hè phải, đường sáng có phản chiếu; chưa thấy mưa rơi hoặc xe con rõ.
- Nhận xét nhãn: Bus #1 có box 726×292 px chứa gương và các bánh; person #3 52×163 px bao sát. Không thấy mask lẫn người vào bus hoặc sai class ở hai đối tượng chính.
- Cần cải thiện kịch bản: Giảm tỷ lệ mẫu bus quá lớn bằng nhóm khoảng cách 14–16 m; thêm xe rẽ qua phía đầu bus và người đi chéo thay vì chỉ ngang hông.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ rộng với nhiều đèn đỏ và vạch dừng; người ở gần giữa trước thân bus. Có vùng đường ướt phản chiếu và nền tối, hữu ích cho nhận diện ở nút giao, nhưng xe buýt chặn ngang toàn hướng đi và người chưa bị khuất.
- Nhận xét nhãn: Box người hẹp 27×126 px phù hợp tư thế nghiêng, không tự coi là box quá nhỏ; bus mask theo thân/gương, chừa người phía trước. Chưa thấy đối tượng rõ bị bỏ nhãn.
- Cần cải thiện kịch bản: Thêm chuỗi bus đang rẽ với quỹ đạo khả thi, người bước qua vạch sang đường; thay trạng thái đèn và luồng xe để tăng tính hợp lý của xung đột giao thông.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn, đầu bus nằm rất sát cột trụ phải và người ở phía trước bánh trước. Ánh sáng dưới cầu và đường bóng tạo cảnh khác nền trời, nhưng khoảng hở bus–trụ khó xác định từ ảnh 2D.
- Nhận xét nhãn: Mask bus kết thúc theo thân/gương trước trụ, person #3 sát hình người; không gán trụ là bus. Chưa xác nhận xuyên cột hoặc lỗi nhãn; cần transform/collision để phân biệt tiếp xúc thật với chồng hình chiếu.
- Cần cải thiện kịch bản: Dời bus khỏi trụ với khoảng hở kiểm chứng bằng collision, giữ che khuất một phần do trụ ở nhóm riêng; lấy thêm frame người đi vào vùng bóng cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con tối ló bên trái đuôi bus, người trước bánh sau; giao lộ và cầu cạn tạo nhiều nguồn sáng. Đường có phản chiếu đèn pha, xe con che khuất là tình huống hữu ích nhưng người vẫn hiện trọn thân.
- Nhận xét nhãn: Car #4 box 129×77 px, visibility 0,58 đúng phần xe lộ bên trái; car #2 chỉ 6×2 px/9 pixel, visibility 0,001, không thể nhận diện xe độc lập từ RGB, nên ignore. Bus/person có mask phân tách phù hợp.
- Cần cải thiện kịch bản: Giữ xe #4 làm ca che khuất vừa; đổi vị trí xe #2 để tránh nhãn vài pixel, bổ sung người thực sự đi ra từ vùng bị bus che.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột trái che một phần đuôi bus; người bên phải được đèn tường chiếu khá rõ. Có tương phản mạnh và mặt đường bóng, phù hợp thử nghiệm trong hầm nhưng không đủ bằng chứng mưa ngoài trời.
- Nhận xét nhãn: Bus visibility 0,862, mask loại cột che đúng vùng; box chữ nhật chứa nền cột là hợp lệ. Person #3 visibility 1, box không bị cột cắt; không nên gán người là occluded chỉ vì bus bị che.
- Cần cải thiện kịch bản: Giữ ca cột che bus, thêm người bị cột che một phần ở frame kế tiếp; chụp cả cửa hầm với precipitation 42/60 để thể hiện chuyển tiếp từ mưa vào hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bus chắn ngang dưới kết cấu cầu cạn cạnh nhà gạch, người ở giữa ảnh. Ánh sáng khá mạnh và đường ướt rõ; đầu bus gần vỉa hè, bố cục nhận diện dễ và tương tự nhiều frame khác.
- Nhận xét nhãn: Bus #1 và person #3 được bao đúng phần nhìn thấy, mask người chừa thân bus phía sau. Không thấy đối tượng ba lớp rõ nào khác thiếu nhãn; ghế và cây trái không thuộc phạm vi nhãn.
- Cần cải thiện kịch bản: Thay điểm chụp dọc đoạn cầu, giảm cường độ sáng ở một nhánh; thêm người mặc màu khác đi từ phía đầu bus để giảm phụ thuộc vào một mẫu người áo nâu.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột lớn giữa trái che mạnh phần giữa bus; người rất tối đứng trước bề mặt cột, vẫn thấy đường nét toàn thân. Đường hầm ướt phản chiếu rõ; độ tương phản người–nền thấp là ca khó hữu ích, không thể thấy mưa trực tiếp.
- Nhận xét nhãn: Bus visibility 0,66 và mask tách thành các vùng hai bên cột đúng che khuất. Person #3 visibility 1 dù rất tối: thiếu sáng khác với bị che; box/mask bám silhouette quan sát được, chưa xác nhận nhãn sai.
- Cần cải thiện kịch bản: Giữ làm ca thiếu sáng, thêm nhánh người bị mép cột che thực sự rồi ló ra; điều chỉnh đèn/exposure từng mức và lưu metadata để tách ảnh tối với ảnh occluded.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngoài trời tại vạch sang đường, người và bus tối rõ hơn đa số mẫu; xe đỏ ló bên phải đầu bus. Đường ướt và đèn pha xe tạo tương phản, gần mục tiêu đêm hơn, nhưng mưa chưa rõ và người vẫn không bị bus che.
- Nhận xét nhãn: Car #6 phần lộ 57×36 px, visibility 0,457 hợp lý; car #2 chỉ 3×3 px/7 pixel, visibility 0,002 nên ignore. Box/mask người và bus phù hợp mức quan sát; không kết luận sai class cho dấu vài pixel.
- Cần cải thiện kịch bản: Giữ mức tối này, tăng precipitation lên 60 ở một nhánh và cho người xuất hiện sau đầu bus ngay trên vạch; dịch xe con gần camera hơn để có hình dạng đủ học.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Bus dưới cầu với đường rẽ và trụ trái; người gần giữa, mặt đường có các mảng phản chiếu ranh thẳng rõ. Mẫu khá sáng, nhận diện hai vật chính dễ; xe ở nền xa quá nhỏ để đánh giá bằng mắt.
- Nhận xét nhãn: Bus/person có box sát và mask tách nhau. Car #4 phía xa trái chỉ 9×4 px/27 pixel dù visibility 1: nhìn trọn vật không đồng nghĩa đủ kích thước dùng detection; nên ignore, chưa thể xác minh class từ RGB.
- Cần cải thiện kịch bản: Giảm lấy mẫu các xe quá xa bằng khoảng cách spawn phù hợp; kiểm tra vật liệu/phản chiếu đường và thêm frame người bị trụ hoặc bus che một phần.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn hẹp tối có khối tường lớn trái che đuôi bus; người áo nâu gần như hòa vào vùng tối cạnh tường. Có phản chiếu đường và đốm sáng tường phải, hữu ích cho low-light nhưng khó đánh giá khoảng cách thật tới các tường.
- Nhận xét nhãn: Bus visibility 0,797, mask chừa tường trái; person #3 vẫn visibility 1, box 29×131 px sát silhouette mảnh. Không có bằng chứng người bị tường che; chưa thấy lỗi mask lớn dù RGB rất tối.
- Cần cải thiện kịch bản: Giữ mẫu tối và thêm bản exposure cao hơn có cùng bố cục để QC biên; dịch quỹ đạo người qua mép tường để tạo pha che khuất một phần có kiểm chứng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Bus trước dãy nhà cao tầng, người áo nâu sát đầu xe và người áo tối đứng xa trên vỉa hè phải. Hai khoảng cách người khác nhau hữu ích; đường khá sáng và bố cục đêm mưa vẫn thiếu mưa rơi rõ.
- Nhận xét nhãn: Person #3 và #29 đều có box/mask riêng; người #29 40×92 px gần mép phải vẫn nằm trọn khung, không phải thiếu nhãn/cắt mép. Bus mask tách hai người, chưa thấy sai class.
- Cần cải thiện kịch bản: Cho người #29 bước xuống đường ở một nhánh và thêm che khuất bởi đầu bus; đa dạng trang phục, hướng nhìn và khoảng cách để tránh chỉ học một silhouette.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có cột tín hiệu phải; người ở trước bánh sau bus, nền và cạnh người hơi mềm. Đường có những mảng phản chiếu ranh hình học, chưa thấy mưa rõ; không suy ra tốc độ hay motion blur chỉ từ ảnh tĩnh.
- Nhận xét nhãn: Person #3 visibility 1, mask theo phần người rõ; bus box chứa gương phải. Biên RGB mềm khiến đánh giá lệch vài pixel chưa chắc chắn, không xác nhận lỗi nhãn khi chưa có ảnh nét hơn.
- Cần cải thiện kịch bản: Chụp thêm với thiết lập shutter/anti-aliasing được ghi lại để kiểm tra độ mềm biên; thay vị trí người sang đầu bus và chọn frame theo độ mới của cảnh.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Bus nhỏ hơn nhóm cận cảnh, cạnh tường đá phải có đốm đèn pha sáng; người ở nửa phải toàn thân rõ. Đường có phản chiếu, nhưng bối cảnh gần giống ảnh 13/15 và không thấy mưa rơi rõ.
- Nhận xét nhãn: Car #2 chỉ còn dải 81×11 px, visibility 0,094 dưới đuôi bus, nên ignore trong detection; bus/person box và mask phù hợp phần nhìn được. Dải xe được mask hóa không chứng minh đủ tín hiệu nhận diện từ RGB.
- Cần cải thiện kịch bản: Giảm chọn các frame cùng tường đá/bố cục; chuyển xe con sang bên bus, thêm người ló đầu–nửa thân–toàn thân và thay khoảng cách bus theo các nhóm có đo.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Độ đa dạng tương tác thấp: cả 30/30 ảnh có cùng bus trắng xanh và người chính áo nâu ở phía trước hông xe, visibility người #3 từ 0,999 đến 1,000; không có mẫu người chính bị che đáng kể rồi ló ra từ điểm mù. Nền có thay đổi nhưng bố cục và tỷ lệ vật thể lặp lại. Chỉ ảnh 16 và 28 có thêm người nhìn thấy rõ trên vỉa hè; không suy ra các frame trùng pixel hoặc thứ tự thời gian từ tên băm.
  2. Dấu hiệu đêm mưa chưa thuyết phục: không thấy vệt hạt mưa rõ trong 30/30 RGB ở mức xem 960×540, dù có đường bóng và phản chiếu đèn. Đây là thiếu bằng chứng thị giác, không chứng minh precipitation bằng 0. Cảnh hầm sáng nhân tạo (08, 22, 24) không cho phép xác minh mưa ngoài trời; trời tối không bảo đảm phơi sáng tương đương đêm thực. Các mảng bóng có ranh hình học nổi ở 10, 11, 17, 26, 29 (5 ảnh), nghi vật liệu/render, chưa xác nhận nguyên nhân.
  3. Nhãn có tín hiệu quá nhỏ để dùng trực tiếp: 8/30 ảnh (05, 07, 08, 13, 21, 25, 26, 30) có ít nhất một box car rộng hoặc cao dưới 20 px; 7 ảnh trong nhóm có visibility car dưới 0,20, riêng ảnh 26 xe quá nhỏ dù visibility 1. Đây là vấn đề tiêu chí chọn mẫu/ignore, chưa phải lỗi tọa độ hoặc class đã xác nhận. Bố trí bus chiếm vỉa hè/sát vật cản cũng cần QC mô phỏng; ảnh 02 nổi bật ở vùng cây–bus, chưa xác nhận va chạm vật lý bằng 3D.

  **Điểm tốt và giá trị AD:** đủ 30 cặp RGB–overlay đọc được, người và bus có tỷ lệ đủ lớn cho detection, đường ướt và phản chiếu tạo thách thức tương phản. Có giao lộ, đường cong, nhà thấp/cao, cầu cạn và hầm; có xe con che khuất vừa (21, 25), xe cắt mép (07 trái, 14 phải), cột/tường che bus mạnh (22, 24, 27), và người thiếu sáng (24, 27). Những ca đạt nhãn nên được giữ, không cần tạo lỗi giả.

  **Chất lượng annotation và thống kê QC:** đã quan sát 30/30 RGB, 30/30 overlay và hoàn thành 30/30 mục. Đối chiếu 30 mask instance Gray16, 30 mask class và 533 bản ghi trong [objects.json](../labels_carla/objects.json): số pixel, bbox cực trị của phần nhìn thấy, ánh xạ instance sang class và quy tắc box null khi không có pixel đều nhất quán, 0 bản ghi sai trong các kiểm tra này. Chưa xác nhận lỗi thiếu/thừa/sai class, box lệch hoặc tràn/thiếu mask lớn qua quan sát; điều này không tương đương bảo đảm đúng từng pixel. Hai ảnh có xe cắt mép rõ (07, 14) được clip hợp lý; ba ảnh bus visibility <0,90 (22: 0,862; 24: 0,660; 27: 0,797) có mask chừa vật che. Box chữ nhật chứa khoảng nền và box chồng hình chiếu không tự là lỗi. Lọc/ignore 8 nhãn car rất nhỏ nêu trên khi xuất tập detection; vẫn lưu nhãn gốc để nghiên cứu occlusion. Ngưỡng khoảng 20×20 px trong GUIDE nằm ở Phần B; với CARLA đây là đề xuất QC theo mục tiêu huấn luyện, không tự coi là vi phạm guideline bắt buộc của Phần A.

  **Độ đa dạng, tính chân thực và giới hạn:** nền đa dạng hơn tương tác; cùng mô hình bus, người chính và kiểu chắn ngang tạo nguy cơ mô hình học bố cục thay vì nguy hiểm giao thông. Tư thế người nhìn chung nhận diện được, chưa xác nhận người biến dạng. Một số bánh xe/bóng tạo cảm giác thiếu tiếp xúc và bus sát cây/cột/tường, nhưng ảnh 2D không đủ kết luận vật thể lơ lửng hoặc xuyên nhau. CARLA có thể cấp nhãn hình học nhất quán nhưng vật liệu, mưa, nhiễu cảm biến, phản chiếu, hành vi người và giao thông hỗn hợp Việt Nam còn khoảng cách so với thực tế; không đại diện đầy đủ xe hai bánh, áo mưa/ô, nước bắn, vệt nước trên kính và hành vi khó dự đoán. Cần kiểm chứng trên dữ liệu đường thật trước khi suy rộng chất lượng AD.

  **Phạm vi xác minh:** các mức CARLA 0.9.16/Town03/seed 1729, sun −8°, mưa 42, mây 66, sương 12, tối đa 40 xe/20 người, camera trước 1,5 m–cao 1,6 m–pitch −5°–FOV 90° và bus 10–12 m là yêu cầu S-01, không phải số đo suy ra từ RGB. Ảnh và mask kiểm tra có kích thước 960×540. Không xác minh được chính xác tham số thời tiết, camera ngoại tại, khoảng cách, vận tốc, mật độ toàn bản đồ, va chạm 3D hoặc mẫu số visibility nếu không có log/capture đồng bộ ánh xạ đúng 30 tên ảnh này. Không dùng nhãn cũ v1.json và không lấy log của bộ khác để chứng nhận lô review. Phần A gồm 35 điểm nhận xét từng ảnh/nhãn và 15 điểm tổng kết/đề xuất theo README; không tự chấm điểm khi chưa có người chấm.
- Tình huống còn thiếu: người thực sự bị bus che (chỉ đầu/tay, nửa thân rồi toàn thân), trẻ em/người thấp, người chạy hoặc dừng/đổi hướng, nhiều người đồng thời và trang phục tối/áo mưa/ô; người ở khoảng cách xa và cắt mép ảnh; xe buýt đang rẽ/dừng với khoảng hở và quỹ đạo hợp lý; giao thông đông và tương tác xe hai bánh nếu mở rộng bộ nhãn. Thiếu mưa nhìn rõ, nước bắn từ bánh, đọng nước/kính ướt, sương dày, chói đèn pha/ngược sáng và chuyển tiếp cửa hầm. Các tình huống này là đề xuất bổ sung mô phỏng, không thực hiện sinh ảnh AI trong Phần A.
- Đề xuất kịch bản cho lần chạy sau:
  - **Sun altitude:** giữ −8° làm baseline, thêm −12° và −18° cho đêm sâu; lưu exposure/shutter và trạng thái đèn, kiểm tra người vẫn có tín hiệu RGB. Mục tiêu là bù các cảnh đang sáng dễ nhận diện, tránh tạo ảnh tối đen không sử dụng được.
  - **Precipitation:** giữ 42, thử 60 và 80 theo nhóm; phối hợp wetness 60–90, precipitation deposits 30–70 và kiểm tra trực quan ở từng lần chạy. Mưa tăng không tự bảo đảm có vệt mưa/nước bắn trong camera; bổ sung hiệu ứng được renderer hỗ trợ và ghi lại cấu hình. Chụp ngoài trời/cửa hầm để xác minh dấu hiệu mưa, không chỉ dựa đường bóng.
  - **Cloudiness:** giữ 66 để so sánh, thêm 85–100 cho trời âm u; kết hợp mức mặt trời và exposure cố định trong từng phép so sánh để đo tác động, thay vì quy mọi khác biệt sáng tối cho mưa.
  - **Fog density:** giữ 12 cho sương nhẹ, thêm 25 và 40 cho ca giảm tương phản xa; lưu thêm fog distance/falloff và kiểm tra tầm nhìn. Không tăng sương đồng loạt vì bộ hiện tại vẫn cần giữ mẫu dễ có hình dạng rõ.
  - **Mật độ:** baseline tối đa 40 xe/20 người trên bản đồ không đồng nghĩa đông trong khung. Thử các nhóm 20/10, 40/20 và 60/30 nếu hiệu năng cho phép, đồng thời bố trí có kiểm soát 1–3 xe và 1–4 người nhìn thấy quanh vùng xung đột. Kiểm tra collision/navmesh và tỷ lệ thực sự lọt camera; bù cảnh đơn điệu mà không tạo đám đông xuyên vật thể.
  - **Khoảng cách bus:** xác nhận baseline 10–12 m bằng transform camera–bus; thêm nhóm 8–10 m và 14–18 m, lưu cả khoảng cách và kích thước box. Đổi yaw quanh hướng ngang (khoảng 70°/90°/110° so với hướng camera) và kiểm tra không chặn xuyên cây, cột, tường/vỉa hè; bù thiếu tỷ lệ xa/gần và bố cục tự nhiên. Kiểm tra bánh chạm nền bằng dữ liệu 3D, không kết luận từ bóng.
  - **Vị trí/hướng người:** chọn waypoint đi bộ từ lề qua vùng trước đầu bus, cả trái→phải và phải→trái, thêm đường chéo; thay model người, chiều cao, trang phục và tốc độ đi bộ 0,8–1,8 m/s, nhóm chạy 2,5–3,5 m/s nếu animation hỗ trợ. Lưu quỹ đạo và thời điểm để kiểm chứng băng qua, tránh chỉ lặp người hiện toàn thân trước hông xe.
  - **Che khuất:** chủ động lấy mẫu người visibility 0–0,25; 0,25–0,60; 0,60–0,90 và >0,90 qua bus/cột/xe đỗ, kiểm tra lại tỷ lệ thực tế. Người che hoàn toàn giữ metadata với box null; người có tín hiệu ít cần cờ ignore theo chính sách huấn luyện. Với xe con, đổi vị trí để có thêm thân xe đủ lớn thay cho dải dưới gầm; không sửa nhãn gốc của lô hiện tại.
  - **Đa dạng frame và QC:** lấy theo sự kiện trước khi ló ra–ló một phần–qua giữa làn–ra khỏi vùng xung đột, thay vị trí camera dọc quỹ đạo, seed, tuyến đường và thời tiết theo nhóm. Chọn theo độ khác biệt thị giác/box/visibility, giới hạn mẫu gần giống; chia train/validation/test theo lần chạy/tuyến/seed để tránh rò rỉ. Giữ 960×540, FOV 90°, camera 1,5 m/1,6 m/pitch −5° làm baseline và lưu calibration; chỉ thêm biến thiên camera có kiểm soát khi cần. Trước xuất dữ liệu, kiểm tra hình học spawn, tiếp xúc bánh, mask–RGB và kích thước đối tượng; lưu manifest ánh xạ tên ảnh với frame/log để các nghi vấn nêu trên có thể kiểm chứng.
