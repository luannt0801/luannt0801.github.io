---
layout: post
title: "Mạng tự trị ANL 4.0 đầu tiên của Viettel - tản mạn"
subtitle: "Viết lại một số suy nghĩ và hành trình trong quá trình giải các bài toán nhằm xây dựng hệ thống mạng tự trị đầu tiên của Viettel. Cũng như lưu lại một vài kỉ niệm sau này."
date: 2026-11-09
author: Nguyen Thanh Luan
categories:
  - etc
tags: [Thinking, Experiment]
description: ""
cover: /assets/imgs_post/an4-viettel/wkiduGZ.jpeg
cover_alt: "Ảnh cover minh hoạ"
published: true
---

Viettel vừa trở thành nhà mạng đầu tiên tại Việt Nam đạt cấp độ tự trị cao nhất thế giới tính đến hiện nay, là nhà mạng đầu tiên tại Đông Nam Á chinh phục chứng chỉ ANL4.

_Các nguồn báo đăng tin:_
- [Báo Viettel Family](https://vtnet.viettelfamily.com/news/vtnet-dat-chung-nhan-mang-tu-tri-cap-do-cao-nhat-the-gioi-hien-nay-tu-tm-forum)*.
- [Báo chính phủ - Viettel đạt chuẩn mạng tự trị cao nhất thế giới](https://baochinhphu.vn/viettel-dat-chuan-mang-tu-tri-cao-nhat-the-gioi-102261119230239182.htm)
- [Báo nhân dân - Viettel đạt chứng nhận mạng tự trị cấp độ 4 ở hai nghiệp vụ trọng điểm](https://nhandan.vn/viettel-dat-chung-nhan-mang-tu-tri-cap-do-4-o-hai-nghiep-vu-trong-diem-post1003982.html)
- [Báo Vietnam (english) - Viettel achieves the highest autonomous network standard in the world.](https://www.vietnam.vn/en/viettel-dat-chuan-mang-tu-tri-cao-nhat-the-gioi)

_Và video phóng sự trên đài truyền hình quốc gia  VTV1 đăng tin tại:_
- [Phóng sự VTV1 - Mạng tự trị](https://youtu.be/7XookLck0QA)

Mạng tự trị cấp độ 4 (Autonomous Networks Level 4 – ANL4) hướng tới khả năng vận hành mạng gần như hoàn toàn tự động, là một bước tiến lớn trong việc tự động hóa mạng viễn thông.

Hệ thống có thể tự giám sát chất lượng mạng, phát hiện những khu vực có vấn đề, phân tích nguyên nhân, tìm phương án khắc phục và chủ động điều chỉnh hệ thống để cải thiện chất lượng dịch vụ.

Để làm được điều đó, cần phải xây dựng những thuật toán và mô hình chính xác, có khả năng xử lý lượng dữ liệu khổng lồ từ hàng triệu thuê bao và dữ liệu giám sát khổng lồ trên toàn mạng lưới.

Tôi cảm thấy khá vui và có chút thành tựu khi là người nghiên cứu và phát triển chính các thuật toán, mô hình AI giải quyết các bài toán trong tự động hóa mạng lưới.

## Tổng quan về bài toán _“Tối ưu chất lượng mạng truy nhập vô tuyến - RAN Network Quality Optimization”_.

Bài toán đặt ra mục tiêu là điều chỉnh các tham số (Công suất phát, góc nghiêng, ...) của các thiết bị phát trong trong mạng sao cho đảm bảo vùng phủ không bị chồng lấn hoặc gây ra vùng phủ lõm và tối đa được thông lượng mạng.

Nếu các trạm phát sóng được cấu hình không hợp lý, chúng có thể gây ra những vấn đề như:

- **Vùng lõm sóng**: Đây là những khu vực mà tín hiệu từ các trạm phát sóng quá yếu, khiến thiết bị người dùng (điện thoại) khó kết nối Internet 4G/5G, mạng chập chờn hoặc thậm chí mất sóng.
- **Vùng chồng lấn**: Đây là khu vực có nhiều trạm phát sóng cùng phủ tới, nhưng tín hiệu từ các trạm lại gây ảnh hưởng lẫn nhau. Xảy ra do nhiễu giao thoa giữa các trạm.
- **Dung lượng và tốc độ mạng (Network Throughput):** Đây là lượng dữ liệu mà mạng có thể truyền tải trong một khoảng thời gian nhất định, thường được đo bằng Mbps.

Mục tiêu của bài toán là làm sao để người dùng có thể sử dụng mạng nhanh và ổn định nhất, đồng thời hạn chế tối đa vùng mất sóng và vùng bị ảnh hưởng bởi các trạm lân cận. 

## Tại sao đây là một bài toán khó?

Lấy Hà Nội làm ví dụ.

![Vùng phủ sóng bị chồng lấn](/assets/imgs_post/an4-viettel/image.png "Hình 1. Vùng phủ sóng bị chồng lấn")

 Thành phố Hà Nội là đô thị đông dân cư với địa hình nhiều tòa nhà cao tầng cũng như nhiều nhà ống tầm thấp san sát nhau cùng với đó là mật độ người dùng 4G/5G - chính là chiếc điện thoại của chúng ta rất lớn.

Các vật cản trong không gian (tòa nhà, cây cối, đặc tính địa hình nhiều thiết bị phát sóng, ...) đều ảnh hưởng đến chất lượng và phạm vi vùng phủ của từng thiết bị phát sóng.

Đây là điều mà ta không nắm được, chỉ có thể phân tích từ các pattern của dữ liệu nhằm dự đoán, phân tích.

**Điều khó khăn nhất** là khi 1 trạm phát sóng có vùng phủ yếu/quá rộng, nếu ta điều chỉnh tham số cấu hình để mở rộng vùng phủ/thu hẹp vùng phủ thì có thể gây ra chồng lấn lên các trạm lân cận/gây ra lõm sóng.

- Mở rộng vùng phủ trạm → gây chồng lấn trạm lân cận
- Thu hẹp vùng phủ trạm → gây ra vùng lõm sóng.

Việc tối ưu 1 khu vực tỉnh thành với cả trăm trạm phát sóng san sát và đồng thời tìm ra 1 bộ tham số tối ưu cho hàng trăm trạm trong khu vực để đạt tới trạng thái tối ưu nhất: Ít lõm nhất, ít chồng lấn nhất, tối đa dung lượng mạng của mỗi người dùng trong khu vực khiến cho bài toán trở thành 1 bài tối ưu khá khó nhằn.

Ngoài ra là các bài toán về việc xây dựng các mô hình AI, thuật toán phát hiện các vấn đề về vùng phủ như vùng phủ bị suy giảm, chồng lấn, ... Cũng như các mô hình khoanh vùng dựa trên các knowledge graph, phân tích nguyên nhân gốc rễ (RCA - Root cause analysis).

Khó khăn hơn nữa là đảm bảo độ chính xác cao của các thuật toán, bởi chỉ cần thuật toán cho kết quả tối ưu sai, không tốt sẽ có nguy cơ gây mất vùng phủ toàn khu vực, làm người dùng mất kết nối 4G/5G hoàn toàn.
## Vai trò của AI và các thuật toán

Xây dựng các mô hình, thuật toán tối ưu theo các mục tiêu:

- **Phát hiện bất thường:** Tự động tìm ra những khu vực có chất lượng sóng suy giảm bất thường hoặc có dấu hiệu chồng lấn.
- **Khoanh vùng vấn đề:** Xác định chính xác khu vực và những trạm phát sóng có khả năng gây ra vấn đề.
- **Phân tích nguyên nhân gốc rễ:** Không chỉ phát hiện mạng đang có vấn đề mà còn phải tìm hiểu tại sao vấn đề đó xảy ra, do trạm nào hoặc do yếu tố nào.
- **Tối ưu cấu hình:** Đề xuất những thay đổi phù hợp để cải thiện chất lượng mạng mà không làm ảnh hưởng tiêu cực đến các khu vực khác.

Khó khăn hơn nữa là đảm bảo độ chính xác cao của các thuật toán, bởi chỉ cần thuật toán đề xuất điều chỉnh sai cấu hình của hàng chục trạm phát sóng. Thay vì cải thiện chất lượng mạng, nó có thể khiến một khu vực rộng lớn bị suy giảm vùng phủ, ảnh hưởng trực tiếp đến hàng nghìn người dùng.

Vì vậy, độ chính xác, tính ổn định và khả năng kiểm soát rủi ro là những yêu cầu đặc biệt quan trọng khi đưa AI vào vận hành mạng viễn thông thực tế.

## Lời kết

Đã có nhiều thứ làm được trong năm 2026 này.

Nhưng cũng cần phải cố gắng hơn để hoàn thiện thành kết quả cuối cùng mới có thể vui mừng được. 

```
ANL4 là 1 niềm vui nho nhỏ trong năm nay.
```

_Cũng nhờ đó nhận ra còn nhiều thiếu sót, cảm ơn sếp và các anh chị em._

_Cheers!._

---

![Wombat team](/assets/imgs_post/an4-viettel/wombat-team.png "Wombat team")
