# Lab 7 - Carson Chiu


---

## SSH / API Key Management

### Create New Keys

> ssh-keygen — Generates a new SSH keychain pair

```bash
ssh-keygen -t ed25519 -f ~/.ssh/aws
```

---

## Scripts

### Import Keys


```bash
chmod +x import_lab_key
./import_lab_key ~/.ssh/aws.pub
```

### Delete Keys


```bash
chmod +x delete_lab_key
./delete_lab_key
```

---

## Terraform

### Initialize the working directory and download required providers.

```bash
terraform init
```

### Format configuration files to a canonical style.

```bash
terraform fmt
```

### Validate the configuration files for syntax and internal consistency.

```bash
terraform validate
```

### Preview the changes Terraform will make to your infrastructure.

```bash
terraform plan
```

### Apply the planned changes to your infrastructure.

```bash
terraform apply
```

---

## Ansible

### Check the playbook for syntax errors without executing any tasks.

```bash
ansible-playbook playbook.yml --syntax-check
```

### Run the Ansible playbook.

```bash
ansible-playbook playbook.yml
```

---

## Screenshot of running website

![html](/screenshot/Screenshot%202026-02-17%20122227.png)