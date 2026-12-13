# Альмиев Карим, 262, ИПР, ДЗ4

## Ожидаемое кол-во баллов: 6 + 1
## Ссылка на репозиторий: https://github.com/mirachock/hw_4
### README terraform в папке cloud-terraform
# Основное задание:
## 4 балла
### Фото консоли YC
![alt text](<Фото консоли YC.png>)
## 6 баллов
### Фото сети
![alt text](<Фото сети.png>)
### Фото подсети
![alt text](<Фото подсети.png>)
### Фото ВМ
![alt text](<Фото ВМ.png>)
### Фото продолжения ВМ с подсетью и группой безопастности
![alt text](<Фото продолжения ВМ с подсетью и группой безопастности.png>)
### Фото группы безопастности
![alt text](<Фото группы безопастности.png>)
### SSH-подключение
(Эти команды были в другом запуске, так как в первом я забыл про скрин ВМ, а во втором про SSH-подключение, надеюсь некритично)
```
karim@karim-81y4:~/Desktop/hw_4/cloud-terraform$ ssh -i ~/.ssh/id_rsa ubuntu@89.169.154.219
Warning: Permanently added '89.169.154.219' (ED25519) to the list of known hosts.
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-204-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Dec 13 11:42:48 UTC 2026

  System load:  0.0               Processes:             93
  Usage of /:   9.8% of 18.73GB   Users logged in:       0
  Memory usage: 8%                IPv4 address for eth0: 192.168.10.3
  Swap usage:   0%


Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


The list of available updates is more than a week old.
To check for new updates run: sudo apt update


The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.
```
### hostname
```
ubuntu@fhm6jq7bbmojtrnnqe85:~$ hostname
ip -brief address
fhm6jq7bbmojtrnnqe85
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.10.3/24 metric 100 fe80::d20d:69ff:fee8:eb5d/64
```
### Мини-отчет
Диапазон подсети: 192.168.10.0/24

Внутренний IP ВМ: 192.168.10.3

Внешний IP: 89.169.154.219

# Terraform:
Подробнее посмотреть на файл .tf можно в репозитории

## +1 (уровень 6)

### terraform init
```
karim@karim-81y4:~/Desktop/hw_4/cloud-terraform$ terraform init
Initializing the backend...

Initializing provider plugins...
- Reusing version 0.264.0 of yandex-cloud/yandex from the dependency lock file
- Using previously-installed yandex-cloud/yandex v0.264.0

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
```
### terraform validate
```
karim@karim-81y4:~/Desktop/hw_4/cloud-terraform$ terraform validate
Success! The configuration is valid.
```
### terraform plan
```
karim@karim-81y4:~/Desktop/hw_4/cloud-terraform$ terraform plan

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # yandex_compute_disk.boot-disk-1 will be created
  + resource "yandex_compute_disk" "boot-disk-1" {
      + block_size  = 4096
      + created_at  = (known after apply)
      + folder_id   = (known after apply)
      + id          = (known after apply)
      + image_id    = "fd80esghkdgllqnqvf9a"
      + name        = "boot-disk-1"
      + product_ids = (known after apply)
      + size        = 20
      + status      = (known after apply)
      + type        = "network-hdd"
      + zone        = "ru-central1-a"

      + disk_placement_policy (known after apply)

      + hardware_generation (known after apply)
    }

  # yandex_compute_instance.vm-1 will be created
  + resource "yandex_compute_instance" "vm-1" {
      + created_at                = (known after apply)
      + folder_id                 = (known after apply)
      + fqdn                      = (known after apply)
      + gpu_cluster_id            = (known after apply)
      + hardware_generation       = (known after apply)
      + hostname                  = (known after apply)
      + id                        = (known after apply)
      + maintenance_grace_period  = (known after apply)
      + maintenance_policy        = (known after apply)
      + metadata                  = {
          + "ssh-keys" = <<-EOT
                ubuntu:ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDOg+suUHRpmg1+esN9LaiNlAebBIVshd38WCYzBofAN karim@karim-81y4
            EOT
        }
      + name                      = "terraform1"
      + network_acceleration_type = "standard"
      + platform_id               = "standard-v3"
      + reserved_instance_pool_id = (known after apply)
      + status                    = (known after apply)
      + zone                      = (known after apply)

      + boot_disk {
          + auto_delete = true
          + device_name = (known after apply)
          + disk_id     = (known after apply)
          + mode        = (known after apply)

          + initialize_params (known after apply)
        }

      + metadata_options (known after apply)

      + network_interface {
          + index              = (known after apply)
          + ip_address         = (known after apply)
          + ipv4               = true
          + ipv6               = (known after apply)
          + ipv6_address       = (known after apply)
          + mac_address        = (known after apply)
          + nat                = true
          + nat_ip_address     = (known after apply)
          + nat_ip_version     = (known after apply)
          + security_group_ids = (known after apply)
          + subnet_id          = (known after apply)
        }

      + placement_policy (known after apply)

      + resources {
          + core_fraction = 100
          + cores         = 2
          + memory        = 2
        }

      + scheduling_policy (known after apply)
    }

  # yandex_vpc_network.network-1 will be created
  + resource "yandex_vpc_network" "network-1" {
      + created_at                = (known after apply)
      + default_security_group_id = (known after apply)
      + folder_id                 = (known after apply)
      + id                        = (known after apply)
      + labels                    = (known after apply)
      + name                      = "network1"
      + subnet_ids                = (known after apply)
    }

  # yandex_vpc_security_group.test-sg will be created
  + resource "yandex_vpc_security_group" "test-sg" {
      + created_at  = (known after apply)
      + description = "Description for security group"
      + folder_id   = (known after apply)
      + id          = (known after apply)
      + labels      = (known after apply)
      + name        = "test-security-group"
      + network_id  = (known after apply)
      + status      = (known after apply)

      + egress (known after apply)

      + ingress {
          + description       = "Rule description 1"
          + from_port         = -1
          + id                = (known after apply)
          + labels            = (known after apply)
          + port              = 22
          + protocol          = "TCP"
          + to_port           = -1
          + v4_cidr_blocks    = [
              + "89.175.13.242/32",
            ]
          + v6_cidr_blocks    = []
            # (2 unchanged attributes hidden)
        }
    }

  # yandex_vpc_subnet.subnet-1 will be created
  + resource "yandex_vpc_subnet" "subnet-1" {
      + created_at     = (known after apply)
      + folder_id      = (known after apply)
      + id             = (known after apply)
      + labels         = (known after apply)
      + name           = "subnet1"
      + network_id     = (known after apply)
      + v4_cidr_blocks = [
          + "192.168.10.0/24",
        ]
      + v6_cidr_blocks = (known after apply)
      + zone           = "ru-central1-a"
    }

Plan: 5 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + external_ip_address_vm_1 = (known after apply)
  + internal_ip_address_vm_1 = (known after apply)

─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Note: You didn't use the -out option to save this plan, so Terraform can't guarantee to take exactly these actions if you run "terraform apply" now.
```
### terraform apply
```
karim@karim-81y4:~/Desktop/hw_4/cloud-terraform$ terraform apply

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # yandex_compute_disk.boot-disk-1 will be created
  + resource "yandex_compute_disk" "boot-disk-1" {
      + block_size  = 4096
      + created_at  = (known after apply)
      + folder_id   = (known after apply)
      + id          = (known after apply)
      + image_id    = "fd80esghkdgllqnqvf9a"
      + name        = "boot-disk-1"
      + product_ids = (known after apply)
      + size        = 20
      + status      = (known after apply)
      + type        = "network-hdd"
      + zone        = "ru-central1-a"

      + disk_placement_policy (known after apply)

      + hardware_generation (known after apply)
    }

  # yandex_compute_instance.vm-1 will be created
  + resource "yandex_compute_instance" "vm-1" {
      + created_at                = (known after apply)
      + folder_id                 = (known after apply)
      + fqdn                      = (known after apply)
      + gpu_cluster_id            = (known after apply)
      + hardware_generation       = (known after apply)
      + hostname                  = (known after apply)
      + id                        = (known after apply)
      + maintenance_grace_period  = (known after apply)
      + maintenance_policy        = (known after apply)
      + metadata                  = {
          + "ssh-keys" = <<-EOT
                ubuntu:ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDOg+suUHRpmg1+esN9LaiNlAebBIVshd38WCYzBofAN karim@karim-81y4
            EOT
        }
      + name                      = "terraform1"
      + network_acceleration_type = "standard"
      + platform_id               = "standard-v3"
      + reserved_instance_pool_id = (known after apply)
      + status                    = (known after apply)
      + zone                      = (known after apply)

      + boot_disk {
          + auto_delete = true
          + device_name = (known after apply)
          + disk_id     = (known after apply)
          + mode        = (known after apply)

          + initialize_params (known after apply)
        }

      + metadata_options (known after apply)

      + network_interface {
          + index              = (known after apply)
          + ip_address         = (known after apply)
          + ipv4               = true
          + ipv6               = (known after apply)
          + ipv6_address       = (known after apply)
          + mac_address        = (known after apply)
          + nat                = true
          + nat_ip_address     = (known after apply)
          + nat_ip_version     = (known after apply)
          + security_group_ids = (known after apply)
          + subnet_id          = (known after apply)
        }

      + placement_policy (known after apply)

      + resources {
          + core_fraction = 100
          + cores         = 2
          + memory        = 2
        }

      + scheduling_policy (known after apply)
    }

  # yandex_vpc_network.network-1 will be created
  + resource "yandex_vpc_network" "network-1" {
      + created_at                = (known after apply)
      + default_security_group_id = (known after apply)
      + folder_id                 = (known after apply)
      + id                        = (known after apply)
      + labels                    = (known after apply)
      + name                      = "network1"
      + subnet_ids                = (known after apply)
    }

  # yandex_vpc_security_group.test-sg will be created
  + resource "yandex_vpc_security_group" "test-sg" {
      + created_at  = (known after apply)
      + description = "Description for security group"
      + folder_id   = (known after apply)
      + id          = (known after apply)
      + labels      = (known after apply)
      + name        = "test-security-group"
      + network_id  = (known after apply)
      + status      = (known after apply)

      + egress (known after apply)

      + ingress {
          + description       = "Rule description 1"
          + from_port         = -1
          + id                = (known after apply)
          + labels            = (known after apply)
          + port              = 22
          + protocol          = "TCP"
          + to_port           = -1
          + v4_cidr_blocks    = [
              + "89.175.13.242/32",
            ]
          + v6_cidr_blocks    = []
            # (2 unchanged attributes hidden)
        }
    }

  # yandex_vpc_subnet.subnet-1 will be created
  + resource "yandex_vpc_subnet" "subnet-1" {
      + created_at     = (known after apply)
      + folder_id      = (known after apply)
      + id             = (known after apply)
      + labels         = (known after apply)
      + name           = "subnet1"
      + network_id     = (known after apply)
      + v4_cidr_blocks = [
          + "192.168.10.0/24",
        ]
      + v6_cidr_blocks = (known after apply)
      + zone           = "ru-central1-a"
    }

Plan: 5 to add, 0 to change, 0 to destroy.

Changes to Outputs:
  + external_ip_address_vm_1 = (known after apply)
  + internal_ip_address_vm_1 = (known after apply)

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes

yandex_vpc_network.network-1: Creating...
yandex_compute_disk.boot-disk-1: Creating...
yandex_vpc_network.network-1: Creation complete after 2s [id=enp6ndhp8gadi7equ1pi]
yandex_vpc_subnet.subnet-1: Creating...
yandex_vpc_security_group.test-sg: Creating...
yandex_vpc_subnet.subnet-1: Creation complete after 0s [id=e9bf524seqd49tvu5l9n]
yandex_vpc_security_group.test-sg: Creation complete after 2s [id=enp6adhi5v50ees06ds8]
yandex_compute_disk.boot-disk-1: Still creating... [00m10s elapsed]
yandex_compute_disk.boot-disk-1: Creation complete after 10s [id=fhmq4i3204f68fofmp5e]
yandex_compute_instance.vm-1: Creating...
yandex_compute_instance.vm-1: Still creating... [00m10s elapsed]
yandex_compute_instance.vm-1: Still creating... [00m20s elapsed]
yandex_compute_instance.vm-1: Still creating... [00m30s elapsed]
yandex_compute_instance.vm-1: Creation complete after 33s [id=fhm667tlddj6m091o0p7]

Apply complete! Resources: 5 added, 0 changed, 0 destroyed.

Outputs:

external_ip_address_vm_1 = "89.169.141.124"
internal_ip_address_vm_1 = "192.168.10.11"
```
### terraform destroy
```
karim@karim-81y4:~/Desktop/hw_4/cloud-terraform$ terraform destroy
yandex_vpc_network.network-1: Refreshing state... [id=enp6ndhp8gadi7equ1pi]
yandex_compute_disk.boot-disk-1: Refreshing state... [id=fhmq4i3204f68fofmp5e]
yandex_vpc_subnet.subnet-1: Refreshing state... [id=e9bf524seqd49tvu5l9n]
yandex_vpc_security_group.test-sg: Refreshing state... [id=enp6adhi5v50ees06ds8]
yandex_compute_instance.vm-1: Refreshing state... [id=fhm667tlddj6m091o0p7]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  # yandex_compute_disk.boot-disk-1 will be destroyed
  - resource "yandex_compute_disk" "boot-disk-1" {
      - block_size  = 4096 -> null
      - created_at  = "2026-12-13T11:56:29Z" -> null
      - folder_id   = "b1gh3koisvesrlmp6lnv" -> null
      - id          = "fhmq4i3204f68fofmp5e" -> null
      - image_id    = "fd80esghkdgllqnqvf9a" -> null
      - labels      = {} -> null
      - name        = "boot-disk-1" -> null
      - product_ids = [
          - "f2ekocta0bcpugtv60dl",
        ] -> null
      - size        = 20 -> null
      - status      = "ready" -> null
      - type        = "network-hdd" -> null
      - zone        = "ru-central1-a" -> null
        # (2 unchanged attributes hidden)

      - disk_placement_policy {
            # (1 unchanged attribute hidden)
        }

      - hardware_generation {
          - legacy_features {
              - pci_topology = "PCI_TOPOLOGY_V2" -> null
            }
        }
    }

  # yandex_compute_instance.vm-1 will be destroyed
  - resource "yandex_compute_instance" "vm-1" {
      - created_at                = "2026-12-13T11:56:39Z" -> null
      - folder_id                 = "b1gh3koisvesrlmp6lnv" -> null
      - fqdn                      = "fhm667tlddj6m091o0p7.auto.internal" -> null
      - hardware_generation       = [
          - {
              - generation2_features = []
              - legacy_features      = [
                  - {
                      - pci_topology = "PCI_TOPOLOGY_V2"
                    },
                ]
            },
        ] -> null
      - id                        = "fhm667tlddj6m091o0p7" -> null
      - labels                    = {} -> null
      - metadata                  = {
          - "ssh-keys" = <<-EOT
                ubuntu:ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDOg+suUHRpmg1+esN9LaiNlAebBIVshd38WCYzBofAN karim@karim-81y4
            EOT
        } -> null
      - name                      = "terraform1" -> null
      - network_acceleration_type = "standard" -> null
      - platform_id               = "standard-v3" -> null
      - status                    = "running" -> null
      - zone                      = "ru-central1-a" -> null
        # (6 unchanged attributes hidden)

      - boot_disk {
          - auto_delete = true -> null
          - device_name = "fhmq4i3204f68fofmp5e" -> null
          - disk_id     = "fhmq4i3204f68fofmp5e" -> null
          - mode        = "READ_WRITE" -> null

          - initialize_params {
              - block_size  = 4096 -> null
              - image_id    = "fd80esghkdgllqnqvf9a" -> null
              - name        = "boot-disk-1" -> null
              - size        = 20 -> null
              - type        = "network-hdd" -> null
                # (3 unchanged attributes hidden)
            }
        }

      - metadata_options {
          - aws_v1_http_endpoint = 1 -> null
          - aws_v1_http_token    = 2 -> null
          - aws_v2_http_endpoint = 1 -> null
          - aws_v2_http_token    = 1 -> null
          - gce_http_endpoint    = 1 -> null
          - gce_http_token       = 1 -> null
        }

      - network_interface {
          - index              = 0 -> null
          - ip_address         = "192.168.10.11" -> null
          - ipv4               = true -> null
          - ipv6               = false -> null
          - mac_address        = "d0:0d:63:1f:b5:6b" -> null
          - nat                = true -> null
          - nat_ip_address     = "89.169.141.124" -> null
          - nat_ip_version     = "IPV4" -> null
          - security_group_ids = [
              - "enp6adhi5v50ees06ds8",
            ] -> null
          - subnet_id          = "e9bf524seqd49tvu5l9n" -> null
            # (1 unchanged attribute hidden)
        }

      - placement_policy {
          - host_affinity_rules       = [] -> null
          - placement_group_partition = 0 -> null
            # (1 unchanged attribute hidden)
        }

      - resources {
          - core_fraction = 100 -> null
          - cores         = 2 -> null
          - gpus          = 0 -> null
          - memory        = 2 -> null
        }

      - scheduling_policy {
          - preemptible = false -> null
        }
    }

  # yandex_vpc_network.network-1 will be destroyed
  - resource "yandex_vpc_network" "network-1" {
      - created_at                = "2026-12-13T11:56:29Z" -> null
      - default_security_group_id = "enpfrahmccev9v6f4986" -> null
      - folder_id                 = "b1gh3koisvesrlmp6lnv" -> null
      - id                        = "enp6ndhp8gadi7equ1pi" -> null
      - labels                    = {} -> null
      - name                      = "network1" -> null
      - subnet_ids                = [
          - "e9bf524seqd49tvu5l9n",
        ] -> null
        # (1 unchanged attribute hidden)
    }

  # yandex_vpc_security_group.test-sg will be destroyed
  - resource "yandex_vpc_security_group" "test-sg" {
      - created_at  = "2026-12-13T11:56:32Z" -> null
      - description = "Description for security group" -> null
      - folder_id   = "b1gh3koisvesrlmp6lnv" -> null
      - id          = "enp6adhi5v50ees06ds8" -> null
      - labels      = {} -> null
      - name        = "test-security-group" -> null
      - network_id  = "enp6ndhp8gadi7equ1pi" -> null
      - status      = "ACTIVE" -> null

      - ingress {
          - description       = "Rule description 1" -> null
          - from_port         = -1 -> null
          - id                = "enpnnn4inhrln94eoi4k" -> null
          - labels            = {} -> null
          - port              = 22 -> null
          - protocol          = "TCP" -> null
          - to_port           = -1 -> null
          - v4_cidr_blocks    = [
              - "89.175.13.242/32",
            ] -> null
          - v6_cidr_blocks    = [] -> null
            # (2 unchanged attributes hidden)
        }
    }

  # yandex_vpc_subnet.subnet-1 will be destroyed
  - resource "yandex_vpc_subnet" "subnet-1" {
      - created_at     = "2026-12-13T11:56:30Z" -> null
      - folder_id      = "b1gh3koisvesrlmp6lnv" -> null
      - id             = "e9bf524seqd49tvu5l9n" -> null
      - labels         = {} -> null
      - name           = "subnet1" -> null
      - network_id     = "enp6ndhp8gadi7equ1pi" -> null
      - v4_cidr_blocks = [
          - "192.168.10.0/24",
        ] -> null
      - v6_cidr_blocks = [] -> null
      - zone           = "ru-central1-a" -> null
        # (2 unchanged attributes hidden)
    }

Plan: 0 to add, 0 to change, 5 to destroy.

Changes to Outputs:
  - external_ip_address_vm_1 = "89.169.141.124" -> null
  - internal_ip_address_vm_1 = "192.168.10.11" -> null

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes

yandex_compute_instance.vm-1: Destroying... [id=fhm667tlddj6m091o0p7]
yandex_compute_instance.vm-1: Still destroying... [id=fhm667tlddj6m091o0p7, 00m10s elapsed]
yandex_compute_instance.vm-1: Still destroying... [id=fhm667tlddj6m091o0p7, 00m20s elapsed]
yandex_compute_instance.vm-1: Destruction complete after 26s
yandex_compute_disk.boot-disk-1: Destroying... [id=fhmq4i3204f68fofmp5e]
yandex_vpc_subnet.subnet-1: Destroying... [id=e9bf524seqd49tvu5l9n]
yandex_vpc_security_group.test-sg: Destroying... [id=enp6adhi5v50ees06ds8]
yandex_compute_disk.boot-disk-1: Destruction complete after 0s
yandex_vpc_security_group.test-sg: Destruction complete after 1s
yandex_vpc_subnet.subnet-1: Destruction complete after 6s
yandex_vpc_network.network-1: Destroying... [id=enp6ndhp8gadi7equ1pi]
yandex_vpc_network.network-1: Destruction complete after 1s

Destroy complete! Resources: 5 destroyed.
```