# Hướng Dẫn Triển Khai CI/CD với CodeFresh

## Các Bước Setup

### 1. Tạo Tài Khoản CodeFresh
- Đăng ký tại [codefresh.io](https://codefresh.io)
- Kết nối GitHub/GitLab repository của bạn

### 2. Kết Nối Docker Registry
CodeFresh hỗ trợ nhiều docker registry:
- **Docker Hub**
- **Azure Container Registry**
- **Amazon ECR**
- **Google Container Registry**
- Hoặc registry riêng của bạn

#### Để kết nối Docker Hub:
1. Vào Settings → Integrations → Docker Registries
2. Chọn "Add Registry" → "Docker Hub"
3. Nhập Docker Hub username và access token
4. Click "Save Integration"

### 3. Thiết Lập Project trong CodeFresh
1. Vào Projects → Create Project
2. Chọn repository của bạn
3. Chọn "Use Codefresh.yaml" (file config đã tạo sẵn)
4. Hoặc để CodeFresh tự tạo pipeline mặc định

### 4. Cấu Hình Biến Môi Trường (nếu cần)
1. Vào Project Settings → Variables
2. Thêm các biến cần thiết:
   - `DOCKER_USERNAME`
   - `DOCKER_PASSWORD`
   - Các biến khác theo yêu cầu

### 5. Kích Hoạt Pipeline
- Mỗi khi push code đến repository, CodeFresh sẽ tự động:
  1. Build Docker image
  2. Chạy tests
  3. Push image đến registry (chỉ khi merge vào main/master)

## Cấu Trúc Pipeline (codefresh.yml)

```
build → test → push
```

### Các Stages:
- **build**: Build Docker image từ Dockerfile
- **test**: Chạy pytest với coverage report
- **push**: Push image lên Docker registry

## Biến Môi Trường Sẵn Có trong CodeFresh
- `${{CF_BRANCH}}`: Branch hiện tại
- `${{CF_SHORT_SHA}}`: Git commit short hash
- `${{CF_COMMIT}}`: Full commit hash
- `${{CF_PULL_REQUEST_NUMBER}}`: PR number (nếu là PR)

## Cách Chỉnh Sửa codefresh.yml

### Thay Đổi Registry
Trong `push_to_registry` step, thay `dockerhub` bằng tên registry của bạn:
```yaml
push_to_registry:
  registry: your-registry-name
```

### Thêm Environment Variables
```yaml
env:
  - name: MY_VAR
    value: my_value
```

### Thêm Notifications (Slack, Email, etc.)
Thêm vào cuối file:
```yaml
on_success:
  - slack:
      webhook_url: ${{SLACK_WEBHOOK}}
on_failure:
  - slack:
      webhook_url: ${{SLACK_WEBHOOK}}
```

## Troubleshooting

### Pipeline Build Fails
1. Kiểm tra logs trong CodeFresh Dashboard
2. Đảm bảo Dockerfile chính xác
3. Kiểm tra Docker Hub credentials

### Tests Không Chạy
1. Đảm bảo pytest được install trong requirements.txt
2. Kiểm tra structure của tests/ folder
3. Xem logs của test step

### Image Không Push Lên Registry
1. Kiểm tra credentials của registry
2. Đảm bảo branch là main/master
3. Kiểm tra registry name trong codefresh.yml

## Lệnh Hữu Ích

### Chạy Pipeline Thủ Công
1. Vào Builds
2. Click "Run" trên branch bạn muốn
3. Click "RUN PIPELINE"

### Xem Pipeline Status
- CodeFresh Dashboard → Builds
- Xem commit history với pipeline status

### Xem Logs Chi Tiết
1. Click vào build
2. Chọn step muốn xem
3. Xem logs chi tiết

## Best Practices

1. **Code Quality**: Thêm linting tools (flake8, black)
2. **Security**: Scan image cho vulnerabilities
3. **Notifications**: Cấu hình alerts cho failed builds
4. **Tagging**: Sử dụng semantic versioning cho releases
5. **Documentation**: Cập nhật README khi thay đổi pipeline

## Resources

- [CodeFresh Documentation](https://codefresh.io/docs/)
- [Codefresh YAML Reference](https://codefresh.io/docs/docs/codefresh-yaml/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
