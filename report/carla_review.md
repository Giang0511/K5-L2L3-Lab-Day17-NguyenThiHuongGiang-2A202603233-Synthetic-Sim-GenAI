# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang gần hết đường, người đi bộ ở ngay trước thân xe nên đúng tình huống nguy hiểm S-01. Cảnh tối nhưng mặt đường khá khô, không thấy mưa rõ.
- Nhận xét nhãn: Box bus và person bám khá sát; người hiện gần như toàn thân. Không thấy xe con rõ trong ảnh; các nhãn có visibility 0 là vật thể bị che hoàn toàn.
- Cần cải thiện kịch bản: Tăng mưa nhìn thấy được và tạo phản chiếu nước trên đường; thêm frame người vừa ló ra sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt chiếm gần hết bề ngang đường và người đi bộ đang băng qua ngay phía trước xe, phù hợp với tình huống nguy hiểm chính của kịch bản. Cảnh là chập tối, nhưng mặt đường khô và không thấy mưa rõ; vì vậy chưa thể hiện đầy đủ điều kiện “đêm mưa”. Người đi bộ và xe buýt đều nhìn rõ, ít bị che khuất.
- Nhận xét nhãn: Nhãn bus và person đều có mặt, box ôm khá sát vật thể. Người đi bộ được nhìn thấy gần như toàn thân (vis=1.00); xe buýt cũng hiện rõ (vis=0.99). Không thấy vật thể car nào cần gán nhãn trong khung hình.
- Cần cải thiện kịch bản: Tăng lượng mưa để thấy rõ giọt mưa hoặc vệt nước, đồng thời làm mặt đường ướt và có phản chiếu ánh đèn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: ảnh trời chập tối, không có mưa, có xe buýt và người đi bộ qua thân xe buýt giống kịch bản yêu cầu
- Nhận xét nhãn: Nhãn bus và person đều có mặt, box ôm sát vật thể. Người đi bộ được nhìn thấy gần như toàn thân (vis=1.00); xe buýt cũng hiện rõ (vis=0.99). Không thấy vật thể car nào cần gán nhãn trong khung hình.
- Cần cải thiện kịch bản: Tăng lượng mưa để thấy rõ giọt mưa hoặc vệt nước, đồng thời làm mặt đường ướt và có phản chiếu ánh đèn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Xe buýt đang chắn ngang phần lớn con đường; người đi bộ ở ngay cạnh xe buýt, có vẻ vừa xuất hiện từ phía sau xe. Đây là tình huống che khuất phù hợp với mục tiêu của kịch bản. Cảnh tối và có đèn đường, nhưng mặt đường chưa thấy dấu hiệu ướt hoặc mưa rõ. Một xe con ở phía xa bên phải khá nhỏ.
- Nhận xét nhãn: Nhãn bus và person có vẻ khớp với các vật thể nhìn thấy; người đi bộ được gán box riêng dù đứng sát xe buýt. Nhãn car có box quanh xe ở xa, nhưng vật thể quá nhỏ và khó nhận diện rõ ở độ phân giải này; nên cân nhắc giữ làm ca vật thể nhỏ hoặc loại nếu không đủ thông tin để xác định chắc chắn. Box xe buýt có thể kiểm tra lại ở phần đầu xe và vùng bị cây che.
- Cần cải thiện kịch bản: Thêm mưa dễ nhận biết và phản chiếu trên mặt đường. Tạo thêm các frame người đi bộ mới ló ra sau xe buýt với mức che khuất khác nhau. Có thể giảm khoảng cách tới xe con để vật thể đủ lớn cho việc nhận diện và đánh giá nhãn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chắn gần hết làn đường, người đi bộ đang băng qua ngay trước xe. Tình huống chính phù hợp kịch bản S-01. Trời tối nhưng mặt đường trông khô, không thấy mưa rõ. Phía sau có các tòa nhà và chậu cây; xe buýt khá lớn trong khung hình và che khuất phần lớn cảnh phía sau.
- Nhận xét nhãn: Box bus và person bám khá sát. Nhãn car chỉ còn một dải rất mỏng dưới gầm bus, không thể nhận diện rõ; đây là vật thể bị che gần hoàn toàn, không nên dùng làm ví dụ car rõ.
- Cần cải thiện kịch bản: Làm mặt đường ướt và tăng lượng mưa để điều kiện thời tiết thể hiện rõ trong ảnh. Bổ sung các frame người đi bộ ở nhiều vị trí khi băng qua, đặc biệt lúc vừa ló ra khỏi xe buýt. Có thể đặt xe con lệch khỏi xe buýt một chút để quan sát và đánh giá nhãn rõ hơn.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn ngang đường trong khu phố tối; người đi bộ đang bước qua gần phần đầu xe. Bố cục rõ, không thấy xe khác hoặc mưa; mặt đường ít phản chiếu.
- Nhận xét nhãn: Box bus và person khớp vật thể, người thấy gần toàn thân. Không có xe con rõ để đánh giá.
- Cần cải thiện kịch bản: Thêm mưa và xe con phía trước như yêu cầu; thay đổi vị trí người qua nhiều frame.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang đường, người đi bộ ở trước thân xe. Một xe con sẫm màu hiện ở mép trái và bị cắt một phần khỏi khung; cảnh tối có ánh đèn và phản chiếu đỏ.
- Nhận xét nhãn: Box bus/person phù hợp. Xe con bên trái có nhãn và phần lớn thân xe nhìn thấy; các xe bị che hoàn toàn không cần đánh giá.
- Cần cải thiện kịch bản: Giữ một số xe bị cắt ở biên nhưng thêm xe hiện rõ; tăng mưa để có vệt nước thực sự.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc khu đỗ xe sáng đèn; xe buýt chắn đường và người đứng sát bánh sau. Mặt đường bóng nhưng không thấy mưa; bối cảnh khác đường phố ngoài trời S-01.
- Nhận xét nhãn: Box bus/person phù hợp. Nhãn car chỉ còn một phần rất nhỏ dưới gầm, khó nhận diện; xem là ca bị che mạnh.
- Cần cải thiện kịch bản: Giảm cảnh hầm hoặc tách thành biến thể riêng; bổ sung đường phố ngoài trời mưa và xe con nhìn rõ.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chắn đường trước dãy nhà sáng màu; người đi bộ đang bước qua gần đầu xe. Bố cục rõ nhưng không thấy mưa.
- Nhận xét nhãn: Box bus/person ôm khá sát. Không thấy xe con rõ; các nhãn visibility 0 không phải vật thể nhìn thấy bị thiếu.
- Cần cải thiện kịch bản: Thêm mưa và vệt nước; tạo frame người từ sau xe buýt bước ra giữa làn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt chắn ngang đoạn đường cong; người đi bộ ở sát bánh sau và chồng lên thân xe, tạo ca che khuất. Có nhà và cây thấp; không thấy mưa.
- Nhận xét nhãn: Box bus/person đúng đối tượng; cần để ý vùng chân người gần bánh xe. Người khác trong dữ liệu bị che hoàn toàn.
- Cần cải thiện kịch bản: Giữ ca người cạnh bánh xe nhưng thêm frame ló ra rõ hơn; tăng mưa và đa dạng giao thông.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt chắn ngang đường cạnh tường gạch và hàng cây; người ở trước xe, tương đối tách khỏi thân xe. Có đèn đường nhưng không thấy mưa hoặc nước đọng rõ.
- Nhận xét nhãn: Box bus/person nhìn chung sát vật thể; người đủ lớn để nhận diện. Không thấy xe con rõ.
- Cần cải thiện kịch bản: Tạo thêm người xuất hiện từ sau xe buýt thay vì luôn thấy toàn thân; làm rõ mưa và mặt đường ướt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chiếm phần lớn khung hình; người đi bộ sát bánh sau và bị xe che một phần. Bối cảnh phố tối, không thấy mưa; người chưa ở giữa làn nên hành động băng qua chưa rõ.
- Nhận xét nhãn: Box bus/person bao phần nhìn thấy. Nhiều xe và người khác có visibility 0 nên không thấy trong ảnh, không phải thiếu nhãn quan sát được.
- Cần cải thiện kịch bản: Đặt người tiến vào làn xe, thêm mưa và phản sáng mặt đường.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt chắn đoạn đường hẹp giữa vỉa hè và tường cao; người ở trước xe. Đèn phản chiếu trên đường khá rõ nhưng không thấy mưa trực tiếp.
- Nhận xét nhãn: Box bus/person ổn. Một xe con nhỏ chỉ lộ ở mép trái, visibility thấp; giữ như ca bị che nhưng không dùng làm ví dụ nhận diện rõ.
- Cần cải thiện kịch bản: Cho xe con lộ ra nhiều hơn ở một số frame; thể hiện rõ mưa để phân biệt với phản chiếu ánh sáng.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người đi bộ ở trước xe buýt; một xe con đỏ hiện khá rõ bên phải. Có tường và đèn đường, phản chiếu nhẹ nhưng mưa không rõ.
- Nhận xét nhãn: Box bus/person/car khớp các vật thể nhìn thấy; xe con đủ lớn để đánh giá, người tách khỏi xe.
- Cần cải thiện kịch bản: Giữ bố cục có xe con rõ, thêm mưa nhìn thấy được và thay đổi vị trí người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt chắn đường gần tường; người ở trước đầu xe nhưng chưa đi sâu vào làn. Cảnh tối, mặt đường phản sáng nhẹ nhưng không thấy mưa.
- Nhận xét nhãn: Box bus/person đúng vật thể; không thấy car rõ trong khung hình.
- Cần cải thiện kịch bản: Đưa người ra giữa làn ở một số frame và thêm khoảnh khắc vừa ló ra sau đầu xe; tăng mưa.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người: một người sát đầu xe buýt và một người trên vỉa hè bên phải; xe buýt chắn phần lớn đường. Đèn chiếu sáng mạnh, không thấy mưa.
- Nhận xét nhãn: Cần giữ hai box person riêng cùng box bus; người trên vỉa hè nhìn rõ. Kiểm tra box người sát xe để không lấn sang bánh/đầu xe.
- Cần cải thiện kịch bản: Tạo thêm cảnh người chính thực sự băng qua; giữ người thứ hai làm biến thể đông người và thể hiện mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Người đi bộ xuất hiện gần đuôi xe buýt và bánh sau, một phần bị xe che. Phố tối, tường gạch; không thấy xe con hoặc mưa rõ.
- Nhận xét nhãn: Box bus/person khớp phần nhìn thấy; người còn đủ rõ để gán nhãn. Không có car nhìn thấy cần bổ sung.
- Cần cải thiện kịch bản: Thêm nhiều mức che khuất và frame người bước khỏi bóng xe; tăng mưa và độ ướt đường.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Người đang đi qua trước xe buýt ở giữa khung hình; vỉa hè, hàng rào và cây tạo bối cảnh phố dân cư. Tầm nhìn đêm khá rõ nhưng không thấy mưa.
- Nhận xét nhãn: Box bus/person bao sát đối tượng. Không thấy xe con rõ; nhãn bị che hoàn toàn không phải đối tượng nhìn thấy bị thiếu.
- Cần cải thiện kịch bản: Bổ sung mưa và xe con phía trước; thay đổi khoảng cách để có người ở cả gần và xa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt chắn ngang giao lộ có đèn tín hiệu; người đi bộ ở trước xe. Vạch đường rõ nhưng mặt đường ít phản chiếu và không thấy mưa.
- Nhận xét nhãn: Box bus/person rõ. Không thấy car trong vùng ảnh; xe bị che sau bus không cần box hiển thị.
- Cần cải thiện kịch bản: Giữ giao lộ làm biến thể; thêm mưa đêm, mặt đường ướt và xe con lộ ra một phần.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt và người đi bộ ở dưới kết cấu cầu/giàn lớn; người đi gần đầu xe. Ánh sáng nhân tạo khiến cảnh giống dưới cầu hơn phố mưa; không thấy mưa.
- Nhận xét nhãn: Box bus/person phù hợp. Không thấy rõ xe hoặc người khác cần nhãn.
- Cần cải thiện kịch bản: Tách cảnh dưới cầu thành biến thể; tăng cảnh ngoài trời có xe con và mưa rõ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Người đi bộ ở trước xe buýt gần đuôi; một xe con sẫm màu xuất hiện bên trái, bị bus che một phần. Có kết cấu cầu phía sau; mưa không rõ.
- Nhận xét nhãn: Box bus/person phù hợp. Xe con có box riêng và đủ phần nhìn thấy để giữ làm ca che khuất vừa; một nhãn xe khác chỉ lộ vài pixel nên không hữu ích.
- Cần cải thiện kịch bản: Tăng số xe con hiện rõ, vẫn giữ vài ca che khuất vừa phải; bổ sung mưa và cảnh ngoài cầu.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt chắn đường trong hầm; cột lớn che phần trái xe, người đi bộ ở trước đầu xe. Ánh sáng tương phản mạnh, không có mưa.
- Nhận xét nhãn: Box bus thể hiện phần xe nhìn thấy quanh cột; box person rõ. Không thấy car.
- Cần cải thiện kịch bản: Giữ ít ca cột che làm biến thể nhưng giảm cảnh hầm; thêm đường ngoài trời mưa và giảm chênh sáng tối.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang đường dưới cầu; người đi bộ bước qua trước xe. Cây, ghế và dãy nhà tạo thêm chi tiết nền; không thấy mưa.
- Nhận xét nhãn: Box bus/person bám sát, người nhìn rõ. Không thấy xe con; không có thiếu nhãn rõ ràng.
- Cần cải thiện kịch bản: Bổ sung mưa và xe con phía trước, thêm nhiều tư thế người đang chuyển động; cân bằng cảnh dưới cầu với ngoài trời.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột bê tông lớn che gần hết người đi bộ và một phần xe buýt trong hầm; người rất tối và khó tách khỏi nền. Mặt đường phản chiếu đèn nhưng không thấy mưa.
- Nhận xét nhãn: Box bus bao phần thân còn nhìn thấy. Box person cần rà kỹ vì người khó phân biệt với bóng/cột; nếu không nhận ra được phần người, không dùng làm mẫu người rõ.
- Cần cải thiện kịch bản: Thêm ca che khuất vừa phải để người vẫn nhận diện được; tránh để người chìm trong bóng cột và bổ sung cảnh mưa ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Xe buýt và người đi bộ ở trên vạch qua đường; một xe con đỏ chỉ lộ một phần ở xa bên phải. Cảnh đêm có ánh sáng mờ và phản chiếu nhưng mưa chưa rõ.
- Nhận xét nhãn: Box bus/person phù hợp. Xe con bên phải bị che một phần nhưng còn nhận ra; kiểm tra box car chỉ ôm phần nhìn thấy.
- Cần cải thiện kịch bản: Giữ vạch qua đường; thêm frame xe con rõ hơn và làm mưa/vệt nước dễ thấy.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Người đi bộ bước qua trước xe buýt ở đoạn đường dưới cầu; mặt đường có phản chiếu. Không có xe con rõ và không thấy mưa trực tiếp.
- Nhận xét nhãn: Box bus/person rõ và sát. Xe ở rìa chỉ còn mảnh nhỏ, không đủ đánh giá car; bỏ qua vật thể bị che hoàn toàn.
- Cần cải thiện kịch bản: Cho xe con vào sâu hơn trong khung; tăng mưa và bổ sung cảnh ngoài cầu.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cột tối che phần trái xe buýt và gần hết người đi bộ; phần còn thấy của người nằm trong bóng nên rất khó quan sát. Hầm có đường bóng nhưng không thấy mưa.
- Nhận xét nhãn: Box bus bao vùng còn thấy. Box person cần rà ở vùng cột để không bao nhầm cột; visibility thực tế thấp, khó dùng làm mẫu rõ. Không thấy car.
- Cần cải thiện kịch bản: Giảm che khuất cực mạnh; bổ sung frame người vừa ló ra nhưng còn đủ pixel để gán nhãn tin cậy, ưu tiên đường ngoài trời mưa.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người đi bộ ở trước đầu xe buýt; một người khác đứng trên vỉa hè bên phải. Xe chắn ngang phố giữa các tòa nhà; không thấy mưa rõ.
- Nhận xét nhãn: Cần hai box person riêng cho hai người cùng box bus; cả hai người đều nhìn thấy, không nên bỏ nhãn người trên vỉa hè.
- Cần cải thiện kịch bản: Giữ biến thể nhiều người nhưng cho người chính băng qua làn rõ hơn; thêm mưa và xe con.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn ngang giao lộ; người đi bộ đứng trước vùng bánh sau. Có đèn tín hiệu và cảnh phố đêm, nhưng đường khá khô và không thấy mưa rõ.
- Nhận xét nhãn: Box bus/person bám vật thể; người khá rõ. Không thấy xe con dù có nhãn xe bị che trong dữ liệu.
- Cần cải thiện kịch bản: Cho xe con lộ ra trong một số frame; đưa người tiến xa hơn vào làn và tăng mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt chắn đường sát tường cao; người đi ngang trước đầu xe. Đèn tạo vùng sáng trên tường/đường nhưng không thấy mưa hoặc nước rõ.
- Nhận xét nhãn: Box bus/person phù hợp. Nhãn car chỉ lộ dải rất mỏng dưới bus nên khó nhận diện; xem như bị che gần hoàn toàn.
- Cần cải thiện kịch bản: Cho xe con lộ rõ ở trước hoặc cạnh bus; bổ sung mưa và frame người vừa xuất hiện từ sau đầu xe.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Hầu hết ảnh là cảnh đêm nhưng mưa không nhìn thấy rõ; phản chiếu trên đường không nhất quán. (2) Xe buýt chiếm gần hết đường, người thường đã lộ toàn thân; thiếu frame diễn tả từ lúc bị che đến khi băng qua. (3) Xe con thường bị che hoàn toàn hoặc chỉ lộ một dải nhỏ; nhiều ảnh không có car nhìn thấy rõ.
- Tình huống còn thiếu: Mưa rõ dưới ánh đèn, người vừa ló ra ở nhiều mức visibility, xe con đang tiến đến ở nhiều khoảng cách và cảnh đông xe/người. Cần thêm đường phố ngoài trời vì một số ảnh là hầm hoặc dưới cầu.
- Đề xuất kịch bản cho lần chạy sau: Giữ chập tối và xe buýt chắn tầm nhìn; sinh các frame liên tiếp với người còn khuất, ló ra một phần rồi băng qua. Đặt xe con nhìn thấy được trong ít nhất một nửa số frame, tăng mưa và phản chiếu nước. Để cảnh hầm/cột che mạnh thành biến thể riêng, đồng thời đổi vị trí bus, khoảng cách camera và bối cảnh phố.
