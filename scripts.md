### terraform init

- Mục đích: Khởi tạo thư mục làm việc Terraform.

- Nó sẽ làm những việc sau:

- Tải provider plugins (ví dụ: AWS, GCP, Azure, Kubernetes, v.v.) từ Terraform Registry hoặc local.

- Thiết lập backend để lưu trữ state (nếu có cấu hình remote state như S3, GCS, v.v.).

- Chuẩn bị module (nếu có dùng module "..." { ... }).

- chỉ cần chạy terraform init một lần khi mới tạo project hoặc khi thay đổi provider/backend/module.

### terraform plan

- Mục đích: Xem trước Terraform sẽ làm gì (add, change, destroy).

- Nó so sánh:

File cấu hình (.tf)

Với Terraform state (trạng thái hiện tại của hạ tầng)

Và thực tế hạ tầng (truy vấn từ provider).

Output sẽ cho thấy kế hoạch hành động (execution plan).

- "+" : tạo mới

- "~" : thay đổi

- "-" : xoá

### terraform apply

Mục đích: Thực sự thực thi kế hoạch mà Terraform đã tính toán

- Cần phải confirm

không muốn confirm: `terraform apply -auto-approve`