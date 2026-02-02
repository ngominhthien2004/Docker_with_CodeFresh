# CodeFresh CI/CD Configuration Guide

## Project Structure

```
.
├── .codefresh/
│   └── pipeline.yml          # Main pipeline config
├── codefresh.yml            # Default pipeline
├── codefresh-advanced.yml   # Advanced pipeline with scanning
├── Dockerfile               # Docker image definition
├── requirements.txt         # Python dependencies
├── src/                     # Application source code
│   ├── app.py              # FastAPI application
│   ├── train_model.py      # Model training
│   └── __init__.py
├── tests/                   # Test suite
│   ├── test_app.py
│   ├── test_model.py
│   └── __init__.py
└── CODEFRESH_SETUP.md       # Setup instructions
```

## Quick Start

### 1. Push Repository to GitHub/GitLab
```bash
git remote add origin https://github.com/your-username/your-repo.git
git branch -M main
git push -u origin main
```

### 2. Connect to CodeFresh
1. Vào https://codefresh.io
2. Chọn "Create Project"
3. Kết nối Git provider
4. Chọn repository
5. Chọn "Use Codefresh.yaml"

### 3. Setup Docker Registry Integration
1. Settings → Integrations → Docker Registries
2. Add Docker Hub credentials
3. Save Integration

### 4. Configure Variables (Optional)
Project Settings → Variables
- `SLACK_WEBHOOK_URL`: For notifications
- `SONARQUBE_URL`: For code quality
- `DOCKER_USERNAME`: Docker registry username
- `DOCKER_PASSWORD`: Docker registry password

## Available Pipelines

### Standard Pipeline (codefresh.yml)
**Phù hợp cho**: Development team bình thường
- Build Docker image
- Run tests
- Push to registry

**Chạy trên**: Tất cả branches

### Advanced Pipeline (codefresh-advanced.yml)
**Phù hợp cho**: Production environments
- Build Docker image
- Run unit tests với coverage
- Security scanning (Trivy)
- Code quality analysis (SonarQube optional)
- Push to registry
- Slack notifications

**Chạy trên**: main/master branches

### Custom Pipeline (.codefresh/pipeline.yml)
**Phù hợp cho**: Các project cần custom configuration
- Tương tự standard pipeline nhưng flexible

## How to Use

### Use Standard Pipeline
Đặt tên file là `codefresh.yml` hoặc`.codefresh/pipeline.yml`

### Use Advanced Pipeline
1. Rename `codefresh-advanced.yml` to `codefresh.yml`
2. Update variables:
   - `DOCKER_REPO`: Your Docker username
   - `SLACK_WEBHOOK_URL`: Optional
   - `SONARQUBE_URL`: Optional

### Custom Configuration
Chỉnh sửa `.codefresh/pipeline.yml` theo nhu cầu

## Key Features

✓ **Automated Builds**: Tự động build khi push code
✓ **Automated Testing**: Run tests trước khi push
✓ **Security Scanning**: Check vulnerabilities trong images
✓ **Code Quality**: Integration với SonarQube
✓ **Notifications**: Alerts via Slack
✓ **Registry Integration**: Push to Docker Hub, ECR, ACR, etc.
✓ **Branch Filtering**: Deploy chỉ từ main/master
✓ **Coverage Reports**: Generate coverage reports

## Environment Variables

### Predefined by CodeFresh
- `${{CF_BRANCH}}`: Git branch
- `${{CF_SHORT_SHA}}`: Commit short hash
- `${{CF_COMMIT}}`: Full commit SHA
- `${{CF_REPO_NAME}}`: Repository name
- `${{CF_REPO_OWNER}}`: Repository owner
- `${{CF_BUILD_ID}}`: Build ID

### Custom Variables
Set trong Project Settings → Variables

## Troubleshooting

### "Registry login failed"
- ✓ Kiểm tra Docker Hub credentials
- ✓ Verify registry name trong pipeline
- ✓ Kiểm tra token expiration

### "Build failed: Container exited"
- ✓ Kiểm tra Dockerfile syntax
- ✓ Test locally: `docker build -t test .`
- ✓ Xem logs trong CodeFresh

### "Tests not running"
- ✓ Verify pytest installed trong requirements.txt
- ✓ Kiểm tra tests/ folder structure
- ✓ Run locally: `pytest tests/ -v`

### "Image not pushing"
- ✓ Kiểm tra branch (chỉ main/master)
- ✓ Verify registry credentials
- ✓ Xem deployment logs

## Advanced Usage

### Add Email Notifications
```yaml
on_failure:
  - email:
      to: team@example.com
      subject: "Pipeline Failed: ${{CF_REPO_NAME}}"
```

### Add Manual Approval Step
```yaml
approve_deployment:
  type: approval
  stage: deploy
  title: "Approve deployment to production?"
```

### Conditional Execution
```yaml
deploy_prod:
  when:
    condition:
      all:
        - "CF_BRANCH == 'main'"
        - "CF_COMMIT_MESSAGE CONTAINS 'release'"
```

### Multi-Registry Deployment
```yaml
push_gcr:
  type: push
  image_tag: ${{IMAGE_TAG}}
  registry: gcr

push_ecr:
  type: push
  image_tag: ${{IMAGE_TAG}}
  registry: ecr
```

## Best Practices

1. **Always version images**: Use meaningful tags
2. **Run security scans**: Check images trước deploy
3. **Test before push**: Ensure tests pass
4. **Use environment variables**: Don't hardcode secrets
5. **Implement notifications**: Know when things fail
6. **Monitor build times**: Optimize slow builds
7. **Archive artifacts**: Save test reports
8. **Use stages**: Organize pipeline logically

## Next Steps

1. ✓ Commit tất cả files to Git
2. ✓ Push to GitHub/GitLab
3. ✓ Login to CodeFresh
4. ✓ Create project and connect repository
5. ✓ Run first build
6. ✓ Monitor and troubleshoot
7. ✓ Add notifications
8. ✓ Deploy to production

## Useful Links

- [CodeFresh YAML Reference](https://codefresh.io/docs/docs/codefresh-yaml/)
- [Docker Build Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [FastAPI Deployment](https://fastapi.tiangolo.com/deployment/concepts/)
- [SonarQube Integration](https://docs.sonarqube.org/)
- [Trivy Security Scanner](https://github.com/aquasecurity/trivy)
