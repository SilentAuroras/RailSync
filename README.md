# RailSync

Hobby project for monitoring and affecting model railroad setups
### Deployment Steps

1. Authenticate to Azure CLI
```bash
az login --tenant <TENANT_ID>
```

2. Terraform deploy
```bash
cd terraform/
terraform init
terraform apply
```

3. Build docker images
```bash
# Analyzer
docker build -f docker/analyzer.dockerfile -t analyzer .

# Website
docker build -f docker/website.dockerfile -t website .
```

4. Run tests
```bash
python -m unittest
```
