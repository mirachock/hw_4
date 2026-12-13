Не забудьте запустить в терминале в этой папке:
```
export YC_TOKEN=$(yc iam create-token)
export YC_CLOUD_ID=$(yc config get cloud-id)
export YC_FOLDER_ID=$(yc config get folder-id)
```

Для запуска:
```
terraform init
terraform validate
terraform plan
terraform apply
```

Для отмены:
```
terraform destroy
```

(В обоих случаях надо подтверждение от пользователя - написать "yes" в терминале в нужный момент)

При возникновении ошибок можно обратиться к https://yandex.cloud/ru/docs/terraform/quickstart (там есть вся необходимая информация по установке terraform, yandex cloud cli и друг.)