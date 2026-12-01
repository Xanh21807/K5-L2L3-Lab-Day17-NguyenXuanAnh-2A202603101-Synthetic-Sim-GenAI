# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh ngã tư chập tối trên Town03, mặt đường ẩm có phản chiếu đèn pha nhưng không thấy hạt mưa rơi. Xe buýt nằm ngang chắn cả hai chiều đường và vạch vàng kép; người đi bộ (`person #3`, đồng phục màu be) đi ngay phía trước thân xe buýt thay vì ló ra từ phía sau xe buýt như mục tiêu kịch bản S-01. Không thấy xe con hay người đi bộ nào khác trên đường.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, kích thước `42×128`) có mask và box ôm sát phần nhìn thấy, không thiếu vật thể nào trong khung hình. Có 1 xe con phía sau bị xe buýt che hoàn toàn (`bbox_xywh=null`), không có ca che khuất một phần để học.
- Cần cải thiện kịch bản: Di chuyển `person #3` ra phía sau hoặc mép đầu/đuôi xe buýt để tạo trạng thái bị che một phần (`visibility` 0.3–0.7), tăng hạt mưa hiển thị trên không trung (`precipitation_deposits` và hiệu ứng vệt mưa), và bổ sung thêm xe cộ chạy quanh ngã tư.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường hẹp kẹp giữa vỉa hè có cây bên trái và tường chắn bê tông bên phải; đèn pha xe buýt chiếu sát vào tường. Xe buýt đâm xuyên trực tiếp qua thân và tán cây trên vỉa hè bên trái (lỗi va chạm/spawn phi thực tế), đuôi xe nằm hẳn trên vỉa hè. `person #3` đi phía trước bánh trước xe buýt, hoàn toàn lộ thiên; không có xe khác hay mưa rõ rệt.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.94`) tách chính xác phần tán lá/thân cây che phía trước thân xe, còn `person #3` (`vis=1.00`) sát người. Tuy nhiên do xe buýt xuyên qua cây nên khung hình không hợp lệ về vật lý để huấn luyện.
- Cần cải thiện kịch bản: Thêm kiểm tra khoảng trống (clearance check) và loại bỏ các điểm spawn ngang đường quá hẹp gần tường chắn/cây xanh; đặt xe buýt đỗ dọc lề đường hoặc chếch góc tự nhiên hơn (~15–30° hoặc song song làn) thay vì vuông góc mọi nơi.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ rộng chập tối có đèn tín hiệu và cột đèn đường; mặt đường ướt mờ nhưng thiếu hạt mưa. Xe buýt chắn ngang vạch vàng kép giữa giao lộ; `person #3` đi ngang ngay chính diện cửa sổ xe buýt nên không có tình huống bị che khuất bất ngờ như S-01. Ở phía xa bên phải đầu xe buýt có một khối màu đỏ rất nhỏ nhưng không rõ xe hay ki-ốt; giao lộ hầu như vắng tanh.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`, `40×120`) được gán box và mask chính xác, sạch sẽ. Không có nhãn `car` nào lộ diện trong khung hình dù S-01 yêu cầu có xe con phía trước và xe chạy tự do.
- Cần cải thiện kịch bản: Bổ sung ít nhất 2–4 xe con (`car`) lưu thông ở các làn cắt ngang/phía sau để đúng mật độ tối đa 40 xe của S-01, đồng thời thay đổi vị trí `person` sang đi từ sau đầu/đuôi xe buýt bước ra.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Góc đường cong, có một xe con màu đỏ (`car #16`) chạy ở nhánh đường bên phải và một cây xanh trên vỉa hè trái. Đuôi xe buýt lấn lên vỉa hè sát thân cây; `person #3` đứng trên mép vỉa hè trái ngay phía trước đuôi xe buýt chứ không phải đang băng qua đường từ sau xe buýt. Bóng dưới gầm xe buýt mờ, mặt đường ướt nhưng không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.93`) bị tán lá góc trên trái che nhẹ nên mask khuyết đúng phần lá; `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`, `129×39`) có box và mask rất sát. Không thiếu vật thể nào.
- Cần cải thiện kịch bản: Đưa `person #3` xuống lòng đường và dịch về phía sau/đầu xe buýt để tạo tình huống che khuất thật sự; đảm bảo bánh sau xe buýt không trèo lên vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera đặt rất gần xe buýt ở khu vực quảng trường/vỉa hè gạch lát có chậu hoa bên phải; đầu xe buýt chồm qua mép vỉa hè suýt chạm chậu hoa. `person #3` đi giữa khung hình phía trước xe buýt. Phía sau xe buýt có một xe con bị che gần như toàn bộ, chỉ ló một vệt gầm/bánh rất mảnh dưới gầm xe buýt; trời chập tối ẩm ướt nhưng chưa rõ hiệu ứng mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) bám sát. Đáng chú ý có `car #4` với box `[444, 295, 77, 5]` và `visibility=0.012` — chỉ là vệt 5 px dưới gầm xe buýt, nên **lọc bỏ** (theo ngưỡng diện tích hoặc `min_visible`, ví dụ `< 0.10`) để tránh gây nhiễu cho bộ detector.
- Cần cải thiện kịch bản: Lùi khoảng cách camera/xe buýt về đúng 10–12 m để đầu/đuôi xe không vượt khỏi lòng đường lên vỉa hè, và áp dụng bộ lọc nhãn `min_visible` cho các xe bị che quá 90%.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường thẳng hai chiều với tường gạch bên phải và tòa nhà xa bên trái, mặt đường hằn ô vuông texture lặp lại khá giả khi phản sáng ướt. Xe buýt đỗ chắn ngang cả hai làn, đầu xe chồm lên vỉa hè cỏ sát hàng cây; `person #3` đi phía trước cửa trước xe buýt. Hoàn toàn không có xe khác hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.00`, `44×138`) có mask và box chính xác; không có nhãn nhiễu hay vật thể bị sót. Thiếu các đối tượng bị che khuất một phần như kịch bản S-01 mô tả.
- Cần cải thiện kịch bản: Sửa vật liệu mặt đường để giảm lặp ô vuông (tiling artifact), giảm góc quay ngang của xe buýt để đầu xe không leo vỉa hè cỏ, và thêm xe con/người đi bộ nền.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có tới 2 xe con lộ diện ngoài xe buýt và người đi bộ, gần với mật độ S-01 hơn. Tuy nhiên đuôi xe buýt vẫn chồm lên vỉa hè bên trái; xe con xanh `car #12` bên trái bị cắt nửa thân ở mép khung hình và nằm ngay mép vỉa hè. `person #3` vẫn đi phía trước xe buýt thay vì ló ra từ sau xe.
- Nhận xét nhãn: `bus #1` (`vis=0.986`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.935`) đều khớp. Riêng `car #7` (`[428, 283, 82, 18]`, `vis=0.183`) chỉ lộ phần gầm và cản dưới gầm xe buýt; nếu huấn luyện detector 2D chuẩn thì box mảnh 18 px dưới gầm dễ gây nhiễu hoặc cần gắn cờ `occluded`/xem xét ngưỡng lọc.
- Cần cải thiện kịch bản: Đưa `car #12` vào đúng làn đường thay vì sát mép vỉa hè, lùi xe buýt vào lòng đường, và đặt `person` bước ra từ phía đầu/đuôi xe buýt để có sự che khuất thực sự giữa người và xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh bên trong **đường hầm**, hoàn toàn sai với bối cảnh "đêm mưa" ngoài trời của S-01 (trong hầm không có mưa, dù sàn hầm vẫn bóng loáng như ướt). Xe buýt nằm chắn ngang toàn bộ chiều rộng hầm, kẹt sát giữa trụ bê tông lớn bên trái và tường gạch men trắng bên phải — phi thực tế về giao thông. `person #3` đi phía trước đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.00`) bám sát vật. Tuy nhiên `car #2` (`[240, 286, 38, 9]`, `vis=0.031`) chỉ là dải 9 px nằm dưới gầm sau xe buýt, ngay phía sau chân `person #3` — cần **lọc bỏ** vì `visibility` quá thấp và hầu như không thể nhận diện bằng mắt.
- Cần cải thiện kịch bản: Loại bỏ các waypoint trong đường hầm (tunnel) khỏi kịch bản trời mưa S-01, đồng thời bật lọc `min_visible >= 0.1` (hoặc `0.15`) để loại `car #2`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu phố chập tối gần tòa nhà trắng có nhiều cục nóng điều hòa. Bánh trước xe buýt leo hẳn lên vỉa hè bên phải; `person #3` đi trên vạch kẻ trắng phía trước thân xe buýt. Không thấy hạt mưa hay xe cộ và người đi bộ nào khác ngoài hai đối tượng chính.
- Nhận xét nhãn: `bus #1` (`vis=0.988`) và `person #3` (`vis=1.00`) có mask và box chính xác. Không có vật thể nào bị bỏ sót hoặc bị che khuất một phần.
- Cần cải thiện kịch bản: Thu hẹp vị trí đặt xe buýt vào trong lòng đường để bánh trước không trèo lên vỉa hè, bổ sung thêm người đi bộ trên vỉa hè trước tòa nhà và xe cộ lưu thông xung quanh.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư; đầu xe buýt chồm qua vỉa hè lên hẳn bãi cỏ bên phải sát tường nhà dân, còn mặt đường bên trái lộ rõ các ô vuông texture tiling rất giả. `person #3` đi trước bánh sau xe buýt; không có mưa rơi rõ rệt và không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.980`) và `person #3` (`vis=1.00`) khớp sát phần nhìn thấy, không sót đối tượng. Không có ca che khuất nào.
- Cần cải thiện kịch bản: Tránh spawn xe buýt chắn ngang tại đoạn đường cong hẹp sát bãi cỏ nhà dân, sửa shader mặt đường ướt để hết vết ô vuông, và thêm xe con theo yêu cầu kịch bản.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường hai làn cạnh tường gạch và cột đèn cao áp; đầu xe buýt lấn lên mép cỏ/vỉa hè phải. Mặt đường phía trước bị lỗi lặp ô vuông khá rõ; `person #3` bước trước thân xe buýt, không có xe cộ hay người khác và không thấy hạt mưa rơi.
- Nhận xét nhãn: Nhãn `bus #1` (`vis=0.989`) và `person #3` (`vis=1.00`, `38×115`) chính xác, ôm khít đối tượng. Không có vật thể thừa/thiếu.
- Cần cải thiện kịch bản: Tăng mật độ giao thông (`car` và `person` phụ), đặt `person #3` ở vị trí vừa ló khỏi đầu xe buýt (chớm xuất hiện) và chỉnh tham số mưa để thấy vệt mưa dưới ánh đèn đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt nằm rất gần camera (gần hơn mốc 10–12 m trong S-01, chiếm phần lớn chiều ngang ảnh), chắn ngang đường trước tòa nhà có cửa cuốn bên phải. `person #3` đi ngay trước bánh sau xe buýt; vẫn là nhân vật mặc đồ be lặp lại, không có xe khác và thiếu mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.978`) và `person #3` (`vis=1.00`, `52×146`) chính xác, không thiếu nhãn. Tuy nhiên người đi bộ quá gần nền bánh xe tối nên độ tương phản ở phần thân không cao.
- Cần cải thiện kịch bản: Giữ đúng khoảng cách xe buýt 10–12 m như S-01, đổi ngoại hình/trang phục đa dạng cho người đi bộ (thêm áo sáng/tối, ô hoặc áo mưa cho hợp trời mưa), và thêm xe cộ nền.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh tường chắn bê tông bên phải trùng lặp với ảnh 02 (`097fbf54.png`); đầu xe buýt đâm sát vào tường chắn làm vệt đèn pha loáng trắng trực tiếp trên mặt tường. Phía sau đuôi xe buýt có xe con (`car #17`) ló phần đầu ở bên trái và một xe khác bị che dưới gầm; `person #3` đi ở giữa phía trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.989`), `person #3` (`vis=1.00`) đúng. `car #17` (`[222, 235, 23, 29]`, `vis=0.265`) là ca che khuất hợp lệ nên giữ lại để học tình huống bị khuất sau xe buýt; ngược lại `car #2` (`[256, 284, 80, 6]`, `vis=0.028`) chỉ là vệt 6 px dưới gầm nên **lọc bỏ**.
- Cần cải thiện kịch bản: Không spawn xe buýt vuông góc sát tường chắn, giữ khoảng hở lề hợp lý và lọc bỏ các nhãn `car` có `visibility < 0.1` hoặc chiều cao box `< 12 px`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh gần khu vực tường chắn có thêm ngã rẽ bên phải với một xe con thể thao màu đỏ (`car #14`) đang đi tới. Đuôi xe buýt vẫn trèo lên vỉa hè trái; `person #3` đi phía trước xe buýt hoàn toàn không bị che.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.968`, `181×59`, bị cắt nhẹ ở mép phải) đều có mask và box rất chuẩn. Đây là một trong số ít ảnh có xe con rõ ràng, đủ lớn.
- Cần cải thiện kịch bản: Chỉnh vị trí xe buýt lùi khỏi vỉa hè trái, và cho `person` xuất hiện từ mép đầu xe buýt phía gần `car #14` để tạo tình huống giao cắt nguy hiểm thực tế hơn.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường có tường chắn bê tông bên phải và tường cam bên trái giống ảnh 02 và 13. Bánh sau xe buýt đè hẳn lên dải phân cách/vỉa hè giữa đường, đầu xe sát tường chắn; `person #3` đứng trước bánh trước xe buýt. Không có xe con hay mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.981`) và `person #3` (`vis=0.999`, `38×122`) chính xác, không sót vật thể nào. Không có đối tượng bị che khuất.
- Cần cải thiện kịch bản: Giãn các điểm lấy mẫu (sampling distance/spawn zone) trên Town03 để tránh lặp lại cùng một hành lang tường bê tông, đồng thời dịch xe buýt ra đúng làn xe chạy.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đoạn đường hai chiều khu dân cư có ghế băng và thùng rác bên phải. Ngoài `person #3` đi trước bánh trước xe buýt, có thêm một người đi bộ thứ hai (`person #7`, nữ mặc áo xanh) đứng bất động trên vỉa hè bên phải nhìn thẳng khá đơ cứng. Đuôi và đầu xe buýt đều chồm sát hai bên vỉa hè; không có xe con nào và không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.978`), `person #3` (`vis=0.999`) và `person #7` (`vis=1.00`, `53×187`) đều được gán nhãn chuẩn xác, tách biệt rõ. Đây là ảnh hiếm hoi có 2 người đi bộ nhưng cả hai đều lộ diện 100%.
- Cần cải thiện kịch bản: Cho `person #7` di chuyển tự nhiên (không đứng cứng như tượng) hoặc bước từ vỉa hè xuống đường, đặt `person #3` khuất một phần sau xe buýt, và bổ sung xe con.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng cạnh bờ tường gạch và cầu vượt phía xa trái; mặt đường tiếp tục lộ rõ các ô vuông lát gạch bóng loáng không tự nhiên. Xe buýt nằm ngang đè lên vạch vàng kép; `person #3` đi gần bánh sau xe buýt, không có người hay xe khác, thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.984`) và `person #3` (`vis=1.00`, `53×148`) có box và mask sát; không thiếu đối tượng nào trong khung hình.
- Cần cải thiện kịch bản: Bổ sung xe cộ ở các làn trống xung quanh, giảm hiệu ứng tiling trên mặt đường và đặt người đi bộ phía sau đầu xe buýt để tạo ca che khuất.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường thẳng hai làn cạnh hàng rào gỗ trắng và cây xanh bên phải. Đuôi xe buýt chồm hẳn lên vỉa hè gạch bên trái; `person #3` đi ở khoảng giữa phía trước thân xe buýt. Mũi tên rẽ phải trên mặt đường thấy rõ độ bóng ẩm nhưng không thấy mưa rơi và không có xe con nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) và `person #3` (`vis=1.00`, `52×163`) có nhãn sạch và ôm sát, không sót vật thể.
- Cần cải thiện kịch bản: Dịch xe buýt sang phải hoặc thu góc xoay để đuôi xe không tràn lên vỉa hè trái, tăng mật độ xe lưu thông và thay đổi tư thế/hướng đi của người đi bộ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn giao thông đỏ và dãy nhà gạch phía sau. Xe buýt nằm ngang ngay giữa giao lộ chắn vạch dừng; `person #3` đi ngang hướng sang trái (`bbox` hẹp `27×126`), vẫn nằm phía trước thân xe buýt nên hoàn toàn không bị che khuất. Giao lộ trống trải không có xe cộ nào khác.
- Nhận xét nhãn: `bus #1` (`vis=0.988`) và `person #3` (`vis=1.00`) được gán nhãn chuẩn. Không có lỗi thiếu hoặc lệch box.
- Cần cải thiện kịch bản: Ở giao lộ có đèn đỏ, nên có các xe khác dừng chờ đèn hoặc đi ngang để giống giao thông thật, đồng thời cho người đi bộ đi trên vạch qua đường phía sau hoặc đầu xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu vượt/đường sắt trên cao có kết cấu thép vàng. Đầu xe buýt và phần gương chiếu hậu bên phải **đâm xuyên/kẹt sát trụ bê tông** đỡ cầu vượt ở bên phải (trụ che mất góc đầu xe trong khi gương vẫn nhô ra ngoài trụ). `person #3` đi trước bánh trước xe buýt; không có xe khác, và dưới gầm cầu không thấy mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.986`) có mask tách phần trụ bê tông che trước đầu xe nhưng box vẫn nối trùm qua gương bên phải trụ. `person #3` (`vis=1.00`) sát người. Khung hình bị lỗi va chạm vật lý nặng ở đầu xe buýt.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm (collision check) khi đặt xe buýt gần trụ cầu vượt, tránh đặt xe buýt vuông góc dưới các đoạn có trụ sát lề đường.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Giao lộ cạnh cầu vượt sắt; xe buýt chắn ngang làn, phía sau đuôi xe bên trái có một xe con màu xanh đậm (`car #4`) bật đèn pha sáng trên đường ướt. `person #3` đi phía trước đuôi xe buýt, tạo cảm giác bước ngang gần vùng đầu xe con nhưng vẫn hoàn toàn lộ diện trước xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.580`, `129×77`) hợp lệ và rất hữu ích vì `car #4` bị xe buýt che một phần. Ngược lại `car #2` (`[307, 294, 6, 2]`, `vis=0.001`) chỉ là một chấm 6×2 px cạnh bánh sau xe buýt — bắt buộc **lọc bỏ** vì hoàn toàn là nhãn rác.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_area_px2` và `min_visible` để loại các chấm nhiễu như `car #2` (`vis=0.001`), và giữ các cảnh có xe con bị che một phần như `car #4` (`vis=0.580`).

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Tiếp tục lặp lại bối cảnh bên trong **đường hầm** giống ảnh 08 (`40394169.png`): không có mưa, ánh sáng đèn hầm nhân tạo. Xe buýt nằm kẹt ngang lòng hầm, phần đuôi xe bị trụ bê tông lớn bên trái che khuất/xuyên vào, còn mũi xe sát tường gạch trắng bên phải. `person #3` đi trước phần đầu xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.862`) có mask cắt theo cạnh vát của trụ hầm bên trái rất chính xác; `person #3` (`vis=1.00`) sát người. Tuy nhiên bối cảnh trong hầm sai với điều kiện thời tiết S-01 và tư thế xe buýt bất hợp lý.
- Cần cải thiện kịch bản: Cấm spawn kịch bản trời mưa ngoài trời S-01 tại các đoạn đường hầm kín trên bản đồ Town03.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường sát cầu vượt thép vàng và ghế công viên bên trái; bánh trước xe buýt leo lên vỉa hè bên phải sát mặt tiền tòa nhà cửa kính xanh. `person #3` đi giữa thân xe buýt; không có xe cộ hay người khác và chưa thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.984`) và `person #3` (`vis=1.00`) gán nhãn chuẩn xác, không sót vật thể. Không có ca che khuất.
- Cần cải thiện kịch bản: Chỉnh vị trí xe buýt lùi khỏi vỉa hè phải, tăng số lượng xe cộ/người đi bộ nền và thêm hiệu ứng hạt mưa rõ hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi nặng nhất lô trong **đường hầm cong**: xe buýt spawn **xuyên thẳng qua giữa trụ bê tông lớn** của hầm, bị cột chia làm hai nửa tách rời nhau. `person #3` đi ngay sát phần tối của trụ hầm nên trong ảnh RGB rất khó phân biệt bằng mắt thường. Sai cả về bối cảnh mưa lẫn vật lý.
- Nhận xét nhãn: `bus #1` (`vis=0.660`) bị tách làm 2 mảng mask rời nhau nhưng vẫn nối thành 1 box lớn trùm qua cả trụ bê tông, dễ làm nhiễu khi train detector. `person #3` (`vis=1.00`) bám đúng người dù ảnh RGB rất tối.
- Cần cải thiện kịch bản: Loại bỏ hoàn toàn đường hầm khỏi danh sách vị trí chạy S-01 và bắt buộc kiểm tra va chạm (bounding volume overlap check) trước khi lưu frame.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư tối hơn hẳn các ảnh khác, có vạch qua đường cho người đi bộ (zebra crossing) rõ nét ở tiền cảnh và một xe con màu đỏ (`car #6`) lộ đầu phía trước mũi xe buýt bên phải. Tuy nhiên `person #3` lại đi lùi vào sát thân xe buýt thay vì đi trên vạch kẻ qua đường, và xe buýt vẫn nằm ngang chắn trước vạch.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.457`, `57×36`) đều hợp lệ (`car #6` là ca che khuất tốt). Riêng `car #2` (`[294, 283, 3, 3]`, `vis=0.002`) chỉ là điểm 3×3 px sát bánh sau xe buýt — cần **lọc bỏ**.
- Cần cải thiện kịch bản: Cho người đi bộ di chuyển đúng trên vạch qua đường hoặc xuất hiện từ sau đầu xe buýt hướng về phía `car #6`, đồng thời lọc bỏ các box quá nhỏ (`< 20×20 px` hoặc `vis < 0.1`).

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường dưới cầu vượt thép vàng (giống ảnh 20 và 23); bánh trước xe buýt leo lên vỉa hè bên phải, mặt đường phía trước có các ô vuông phản sáng giả. Xa tít phía sau bên trái dưới gầm cầu có một xe con rất nhỏ (`car #4`). `person #3` vẫn đi phía trước thân xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=1.00`) chuẩn. `car #4` tuy có `visibility=1.0` nhưng kích thước box chỉ là `9×4` px (diện tích `36 px²`) ở quá xa — nên **lọc bỏ** theo ngưỡng diện tích tối thiểu (`min_area_px2`) vì không đủ chi tiết để học.
- Cần cải thiện kịch bản: Bật bộ lọc kích thước box tối thiểu cho các xe ở quá xa, sửa lỗi bánh xe buýt leo lề và đa dạng hóa khu vực bản đồ ngoài đoạn cầu vượt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cửa hầm/hành lang hẹp có tường chắn tối lớn bên trái và tường gạch men bên phải. Khoảng 20% phần đuôi xe buýt bị tường tối bên trái che khuất/cắt cụt (va chạm tường), trong khi đầu xe sát tường phải. `person #3` đứng ngay vùng bóng tối góc tường và bánh sau nên rất tối, khó nhìn rõ trong RGB.
- Nhận xét nhãn: `bus #1` (`vis=0.797`) có mask cắt dọc theo mép tường bên trái, box ôm phần nhìn thấy; `person #3` (`vis=1.00`, `29×131`) khớp người. Tuy nhiên hình ảnh bị lỗi giao cắt tường và thiếu sáng cục bộ ở nhân vật.
- Cần cải thiện kịch bản: Không đặt xe buýt ở miệng hầm hẹp giữa hai tường chắn; cải thiện chiếu sáng đèn đường/đèn xe hoặc độ tương phản trang phục người đi bộ.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Giao lộ khu nhà cao tầng chập tối; xe buýt chắn ngang đường, `person #3` đi ngay trước bánh trước xe buýt. Trên vỉa hè bên phải có thêm một người đàn ông mặc áo sơ mi kẻ (`person #29`) đứng quay lưng nhìn vào tòa nhà. Vẫn thiếu xe con xung quanh và không thấy hạt mưa.
- Nhận xét nhãn: `bus #1` (`vis=0.980`), `person #3` (`vis=1.00`) và `person #29` (`vis=0.999`, `40×92`) đều có mask và box chuẩn xác, không sót nhãn. Đây là ảnh thứ 2 trong lô có nhiều hơn 1 người đi bộ.
- Cần cải thiện kịch bản: Bổ sung xe con đang lưu thông trên giao lộ, cho `person #29` di chuyển trên vỉa hè/xuống lòng đường và đưa `person #3` ra phía sau/đầu xe buýt để tạo che khuất.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có dải phân cách vỉa hè bên trái và đèn tín hiệu đỏ phía sau. Bánh trước xe buýt trèo lên vỉa hè bên phải sát ngay cột đèn tín hiệu; `person #3` đi phía trước thân xe buýt. Không có xe con, không có người đi bộ khác và mặt đường thiếu hiệu ứng mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.982`) và `person #3` (`vis=1.00`, `40×131`) có nhãn khớp sát. Không có nhãn nhiễu hay bị sót.
- Cần cải thiện kịch bản: Dịch xe buýt lùi vào trong vạch đường để tránh trèo vỉa hè sát cột đèn, bổ sung xe cộ dừng chờ đèn đỏ và thêm người bị che khuất một phần sau xe buýt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lặp lại đoạn đường tường chắn bê tông bên phải (cùng vị trí với ảnh 02, 13, 15); đầu xe buýt đâm sát vào tường chắn với quầng đèn pha trắng xóa trên tường. `person #3` đi trước bánh trước xe buýt; phía sau dưới gầm đuôi xe buýt lộ một phần bánh và gầm của xe con (`car #2`). Không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.985`) và `person #3` (`vis=1.00`) khớp sát. Riêng `car #2` (`[295, 278, 81, 11]`, `vis=0.094`) chỉ là dải hẹp 11 px dưới gầm sau xe buýt — nên **lọc bỏ** theo ngưỡng `min_visible >= 0.1` hoặc `0.15`.
- Cần cải thiện kịch bản: Loại bỏ vị trí spawn sát tường chắn, giữ khoảng cách lề an toàn và lọc nhãn `car` có `visibility` quá thấp.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Sai mục tiêu che khuất và thiếu đa dạng đối tượng (30/30 ảnh):** Cả 30 ảnh đều chỉ dùng đúng 1 nhân vật chính `person #3` mặc đồ be đi **phía trước** (về phía camera) thân xe buýt (`vis ≈ 1.00`), hoàn toàn không có ca người đi bộ bị xe buýt che khuất một phần rồi bất ngờ ló ra như mục tiêu của S-01. Chỉ 2/30 ảnh (`8a6f0943.png`, `e04b23dc.png`) có người thứ hai (đứng thụ động trên vỉa hè) và chỉ 10/30 ảnh có xe con xuất hiện.
  2. **Đặt xe buýt phi thực tế và lỗi va chạm hình học (~21/30 ảnh):** Do ép xe buýt nằm ngang đường tại nhiều đoạn hẹp/cong, xe buýt thường xuyên trèo lên vỉa hè/bãi cỏ (13 ảnh), đâm sát tường chắn (5 ảnh), xuyên qua cây/trụ cầu/tường hầm (5 ảnh, nặng nhất là `ba18d40f.png` bị cột hầm chẻ đôi xe), hoặc nằm trong đường hầm kín không có mưa (`40394169.png`, `aa16401a.png`, `ba18d40f.png`).
  3. **Nhiễu nhãn ở mức `visibility`/kích thước cực nhỏ & hiệu ứng thời tiết thiếu thuyết phục:** Trong 14 nhãn `car` lộ diện có tới 7 box quá nhỏ hoặc bị che trên 90% (`vis = 0.001–0.094` như vệt 3–11 px dưới gầm xe buýt ở `2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`, hoặc chấm `9×4` px ở `d5f2d73a`) chưa được lọc. Ngoài ra, cả lô hầu như không thấy hạt mưa rơi trong không trung (chỉ có mặt đường phản sáng kèm lỗi ô vuông texture) và lặp cảnh mạnh ở khu vực tường chắn bê tông, cầu vượt, đường hầm trên Town03.
- Tình huống còn thiếu:
  - Người đi bộ (đặc biệt là **trẻ em**, người mặc áo mưa/cầm ô, người đi xe máy/xe đạp) thực sự **ló ra từ phía sau hoặc phía trước đầu/đuôi xe buýt đang đỗ**, với mức che khuất trung bình (`visibility` 0.3–0.8).
  - Bối cảnh đường phố chật hẹp/đông đúc kiểu Việt Nam (ngõ hẹp, giờ tan tầm, nhiều xe máy/ô tô đan xen), thời tiết mưa nặng hạt có vệt nước/ánh đèn phản chiếu thực sự, sương mù dày và ngược sáng.
  - Mật độ giao thông đầy đủ (xe chạy ngược chiều, xe cùng chiều, người đi bộ di chuyển tự nhiên trên vỉa hè và vạch qua đường).
- Đề xuất kịch bản cho lần chạy sau:
  - **Vị trí & hình học:** Chỉ lấy mẫu ở các đoạn đường thẳng/giao lộ đủ rộng ngoài trời (cấm tunnel và đoạn tường chắn hẹp), bật kiểm tra va chạm (collision/clearance check) với vỉa hè, cây, cột và tường. Cho xe buýt đỗ/dừng **song song hoặc lệch góc nhỏ (0–25°)** sát lề đường/bến xe buýt thay vì chắn vuông góc giữa đường.
  - **Kịch bản người & xe:** Bố trí 1–2 người đi bộ (đa dạng chiều cao, trang phục, có trẻ em) xuất phát **từ phía khuất sau đầu/đuôi xe buýt** tiến ra làn xe chạy, lấy chuỗi frame theo thời gian để thu được các mức `visibility` từ `0.25` đến `0.90`. Tăng số lượng xe lưu thông và người đi bộ ngẫu nhiên đúng mức S-01 (30–40 xe, 15–20 người) trên nhiều bản đồ khác ngoài Town03 (như Town05, Town10HD).
  - **Thời tiết & hậu xử lý nhãn:** Tăng cường độ hạt mưa rơi/sương mù và chỉnh vật liệu mặt đường để tránh lỗi ô vuông tiling; áp dụng bộ lọc sau sinh nhãn (ví dụ `min_area_px2 >= 225`–`400 px²` và `min_visible >= 0.15`) để loại bỏ các mảnh xe 3–11 px dưới gầm xe buýt.
