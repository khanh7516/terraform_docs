# Khái niệm

- infrastructure as code tool
- Giúp định nghĩa các tài nguyên cloud hoặc on-prem trong các tệp cấu hình dễ đọc.
- Có thể dụng 1 quy trình làm việc nhất quán cung cấp, quản lý toàn bộ resources
- Có thể quản lý các thành phần cấp thấp như tài nguyên tính toán, lưu trữ và mạng, cũng như các thành phần cấp cao như mục DNS và các tính năng SaaS.


# Tại sao dùng Terraform

## Quản lý bất cứ infra

- Phương pháp tiếp cận bất biến đối với cơ sở hạ tầng, giúp giảm thiểu sự phức tạp khi nâng cấp hoặc sửa đổi dịch vụ và cơ sở hạ tầng của bạn.

## Track your infrastructure

- Terraform tạo một kế hoạch và yêu cầu bạn phê duyệt trước khi sửa đổi cơ sở hạ tầng. Nó cũng theo dõi cơ sở hạ tầng thực tế của bạn trong một tệp trạng thái, đóng vai trò là nguồn dữ liệu đáng tin cậy cho môi trường của bạn. Terraform sử dụng tệp trạng thái để xác định những thay đổi cần thực hiện cho cơ sở hạ tầng sao cho phù hợp với cấu hình của bạn.

## Automate changes

- Các tệp cấu hình Terraform mang tính khai báo, nghĩa là chúng mô tả trạng thái cuối cùng của cơ sở hạ tầng. Bạn không cần phải viết hướng dẫn từng bước để tạo tài nguyên vì Terraform đã xử lý logic cơ bản. Terraform xây dựng biểu đồ tài nguyên để xác định các phụ thuộc tài nguyên và tạo hoặc sửa đổi các tài nguyên không phụ thuộc song song. Điều này cho phép Terraform cung cấp tài nguyên hiệu quả.

## Standardize configurations

- hỗ trợ các thành phần cấu hình có thể tái sử dụng được gọi là mô-đun, xác định các tập hợp cơ sở hạ tầng có thể cấu hình, giúp tiết kiệm thời gian và khuyến khích các phương pháp hay nhất.

## Collaborate

- Có thể commit lên VCS và dùng HCP Terraform để làm việc nhóm

# Use cases

## Multi-Cloud Deployment

## Application Infrastructure Deployment, Scaling, and Monitoring Tools

## Self-Service Clusters    

## Policy Compliance and Management

## PaaS Application Setup

## Software Defined Networking

