# define env vars
```
$env:TF_VAR_default_password="Loc@lPassw0rd"
```

# init
```
terraform -chdir=src init -backend-config=storage_account_name=saterraformaprilchien -backend-config=container_name=lab-tfstate -backend-config=key=lab -backend-config=resource_group_name=RG-Terraform -backend-config=subscription_id=88ef0fcb-d806-4b77-a28f-c199c8f6c35f -backend-config=tenant_id=ad46683f-d0ff-42c7-a2d0-1fdcba869d0a
```

# plan
```
terraform -chdir=src plan -var-file="../environments/lab/terraform.tfvars"
```

# apply
```
$env:TF_VAR_default_password="Loc@lPassw0rd"
terraform -chdir=src apply -var-file="../environments/lab/terraform.tfvars"
```

# destroy
```
terraform -chdir=src destroy -var-file="../environments/lab/terraform.tfvars"
```