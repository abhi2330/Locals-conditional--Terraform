# 📌 Terraform Locals & Conditional Logic Example

This repository demonstrates how to use **Terraform local values** together with **conditional expressions** to create dynamic configuration within a Terraform project.  
Local values help reduce repetition, improve clarity, and allow conditional logic based on input variables. :contentReference[oaicite:0]{index=0}

---

## 🛠️ What This Project Shows

✔ Use of `locals {}` to define reusable expressions  
✔ Conditional expressions (`condition ? true_val : false_val`) to dynamically choose values :contentReference[oaicite:1]{index=1}  
✔ Example of how local values feed into resource definitions  
✔ Outputs based on local logic

This pattern is especially useful when you want Terraform to respond differently depending on variable values (e.g., environment type). :contentReference[oaicite:2]{index=2}

---

## 📁 Repository Structure

.
├── main.tf # Core resources & locals with conditional logic
├── variables.tf # Input variables for dynamic config
├── output.tf # Example outputs showing computed values
├── terraform.tfstate # Terraform state file (auto-generated)
├── .terraform.lock.hcl # Provider dependency lock file
└── README.md # This documentation

---

## 🧠 Why Locals & Conditional Logic?

### 🔹 What are Locals?
Local values assign names to expressions that can be reused within a module. They are not exposed outside the module and help avoid repeating the same code. :contentReference[oaicite:3]{index=3}

### 🔹 Why Use Conditional Expressions?
Terraform uses a **ternary syntax** (`condition ? true_val : false_val`) to select between values based on a condition — similar to `if/else` logic. :contentReference[oaicite:4]{index=4}

Together, locals and conditional expressions let you write **more flexible and cleaner Terraform configurations**.

---

## 📘 Example: Locals with Conditional Logic

Here’s a conceptual example illustrating how local values can use conditional logic:

```hcl
locals {
  is_production = var.environment == "production"
  instance_type = local.is_production ? "t3.large" : "t2.micro"
}

resource "aws_instance" "example" {
  ami           = var.ami_id
  instance_type = local.instance_type

  tags = {
    Environment = var.environment
  }
}
```
- ➡️ This config sets larger instances in production and smaller ones otherwise.
🚀 How to Use This Repo

- Install Terraform (>= 1.0)
- Set your variable values (e.g., in terraform.tfvars)

- Initialize Terraform
```
terraform init
```
Plan the execution
```
terraform plan
```
Apply the changes
```
terraform apply

```
-This lets Terraform compute locals and apply resource changes based on your inputs.
## 🚧 Notes & Best Practices

- ✔ Use locals to avoid repetition and keep code clean
- ✔ Conditional logic helps adjust behavior without duplicating resource blocks
- ✔ Keep locals close to where they are referenced for readability
- ✔ Use variables for values you expect users to change externally
## 📬 About the Author

- Shivam Pal
- Cloud & DevOps enthusiast building clean and reusable Terraform configs.
- GitHub: https://github.com/abhi2330
