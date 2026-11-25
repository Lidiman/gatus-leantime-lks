# LKS Deployment Automation & CI/CD (ECS & Gatus/Leantime)

Repository ini adalah starter template ("kosongan") untuk latihan deployment **Leantime** dan **Gatus** ke AWS ECS Fargate menggunakan GitHub Actions CI/CD.

## Struktur Direktori
- `leantime/task-definition.json`: Task definition untuk Leantime app (ECS Fargate + EFS Volumes + SSM Parameter Store secrets).
- `gatus/Dockerfile`: Dockerfile Gatus monitoring image.
- `gatus/config.yml`: Konfigurasi monitoring Gatus (endpoints Leantime & Gatus, alerting GitHub Issues).
- `gatus/task-definition.json`: Task definition untuk Gatus app (ECS Fargate).
- `.github/workflows/lks-deployment-pipeline.yml`: CI/CD pipeline GitHub Actions untuk deploy kedua aplikasi.

## Panduan Latihan & Checklist
1. **GitHub Secrets**:
   - `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` (dari AWS Academy Lab)
   - `ALB_ENDPOINT` (DNS name dari Application Load Balancer)
   - `TOKEN` (Fine-grained GitHub Personal Access Token dengan izin Issues read/write)
2. **SSM Parameter Store**:
   - `/lks/db/host`, `/lks/db/port`, `/lks/db/name`, `/lks/db/username`, `/lks/db/password`
3. **Task Definition Configuration**:
   - Ganti `<AWS_ACCOUNT_ID>` dengan ID akun AWS kamu di `leantime/task-definition.json` dan `gatus/task-definition.json`.
   - Ganti `<EFS_FILE_SYSTEM_ID>` dan Access Point IDs (`<ACCESS_POINT_ID_PUBLIC_FILES>`, dll) pada volume EFS di `leantime/task-definition.json`.
4. **Gatus Config**:
   - Ganti `<GITHUB_USERNAME>/<REPO_NAME>` di `gatus/config.yml`.

> [!NOTE]
> Solusi lengkap / commit sebelumnya tersimpan aman di branch `backup-solution`.
