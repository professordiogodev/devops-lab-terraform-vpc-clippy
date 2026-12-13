<p align="center"><img src="assets/banner.svg" alt="Terraform: Clippy Staging, Rebuilt from Zero" width="100%"></p>

| | |
|-|-|
| **Time** | 90-105 min |
| **Cost** | a few cents (destroy it when you finish) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2, Terraform 1.10 or newer, git and a terminal, and curl |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** Clippy's staging server was built by clicking in the console, and nobody can rebuild it. You write it as Terraform code (a network, a firewall and a server), then delete everything and rebuild it with one command.

| You start with | You finish with |
|----------------|-----------------|
| a `terraform/` folder with the provider and a list of `TODO`s | a VPC, two subnets, a firewall and a server running Clippy, destroyed and rebuilt identically, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=750fc963" width="300" alt="A network destroyed and rebuilt identically from code"></p>

The staging server is gone, and the person who built it by hand is on holiday. Nobody knows which subnet, rules, image or commands were used, so the team cannot test releases. Your fire drill: write it as code, so anyone can delete everything and get it back.

> [!IMPORTANT]
> **Your mission**
> - Write the network: a VPC, an internet gateway and **two public subnets in two availability zones** (without copy-pasting a block)
> - Write the server and its firewall: HTTP for everyone, SSH for **one address** only
> - Boot Clippy on it through user data and open it in a browser
> - Destroy it and rebuild it, then prove it and tear it down

**Time:** 90-105 min | **Cost:** free tier, a few cents | **You need:** an AWS administrator user, the AWS CLI v2, Terraform 1.10 or newer, git, curl and a terminal. Everything uses `us-east-1`.

> [!NOTE]
> **Note** You share one AWS account with your whole class, so every resource this lab creates carries a `student` tag with your **handle**: your IAM user name in lowercase (`.lab/handle.sh` prints it). The provided `data "external"` block in `terraform/main.tf` adds the tag for you, so leave it alone. The checks and the teardown proof only look at resources with your handle, and never touch your classmates'.


<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **resource / data source** | a resource is something Terraform creates; a data source only *reads* something that exists (for example the list of availability zones) |
| **variable / output** | an input you can change without editing the code / a value Terraform prints at the end |
| **VPC, subnet, internet gateway** | your private network, a slice of it, and its door to the internet |
| **security group** | the firewall of a server |
| **user data** | a script the server runs once, as root, the first time it boots |
| **`count`** | makes several copies of a resource from one block |
| **`terraform plan` / `apply` / `destroy`** | show what would change / do it / remove everything |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Look before you write

1. **Fork** this repository and clone it.

Before you start, check your tools (the Day 4 lesson shows how to install Terraform):

```bash
terraform version   # 1.10 or newer
aws sts get-caller-identity
```

If `terraform` is not found, the lab's check scripts will stop with "Terraform is not installed". Install it first.

2. Open `terraform/`: `main.tf` has the provider and a list of `TODO`s, `variables.tf` and `outputs.tf` are mostly empty, and `userdata.sh.tftpl` is provided complete.
3. Read `userdata.sh.tftpl`. It is a shell script that the server runs **once, as root, the first time it boots**. What does it install? How does it start Clippy? Which line asks the instance for its own public IP, and why does it first ask for a token (this is IMDSv2)?
4. Get your public IP; you will need it:

```bash
curl -s https://checkip.amazonaws.com
```

> [!NOTE]
> **Think** If the server runs `apt-get install` at boot, it needs internet access *from inside the VPC*. Which resource of your network gives it that, and what happens at boot if it is missing?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - The network

<p align="center"><img src="assets/gifs/recon.gif?v=6ccb70cb" width="640" alt="Terminal recording: verify.sh on the starter passing the repository checks and failing because no VPC exists yet"></p>

Open the file with `nano terraform/main.tf` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes). The VPC and the internet gateway are already written in `main.tf` as an example: read them first, they show what every resource block looks like and how one refers to another (`aws_vpc.main.id`). Then do TODO 1 and 2: the list of availability zones, and **two** public subnets in **two different availability zones**.

Rules:

- **One** `aws_subnet` block, not two. Use `count` (or `for_each`).
- Use the `cidrsubnet()` function to carve each `/24` out of the VPC range. Try it first in `terraform console`:

```bash
cd terraform
terraform init
terraform console
> cidrsubnet("10.20.0.0/16", 8, 0)
> cidrsubnet("10.20.0.0/16", 8, 1)
```

- One route table with `0.0.0.0/0` to the internet gateway, associated with **both** subnets.

<details>
<summary>Stuck? The network, with gaps</summary>

Put this in `main.tf`, under the example, and fill in every `___`.

```hcl
data "aws_availability_zones" "available" {
  state = "___"
}

resource "aws_subnet" "public" {
  count                   = ___                      # how many subnets
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, ___)
  availability_zone       = data.aws_availability_zones.available.names[___]
  map_public_ip_on_launch = ___
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "___"
    gateway_id = ___
  }
}

resource "aws_route_table_association" "public" {
  count          = ___
  subnet_id      = aws_subnet.public[___].id
  route_table_id = ___
}
```

`count.index` is the number of the current copy: 0 for the first, 1 for the second.

</details>

Run `terraform plan` and read it. Count the resources before you apply.

> [!NOTE]
> **Think** Why two availability zones if only one server will run? What does a second zone cost you today and what does it let you do tomorrow?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - The firewall and the variable that has no default

Do TODO 5 first (`variables.tf`): the variable `my_ip_cidr`, **with no default** and with a `validation` block that rejects anything that is not a valid CIDR (`can(cidrhost(var.my_ip_cidr, 0))` is the usual trick). Try to run `terraform plan` without giving it a value: Terraform will ask you.

Pass it without writing it in a committed file:

```bash
export TF_VAR_my_ip_cidr="$(curl -s https://checkip.amazonaws.com)/32"
```

Then TODO 3: the security group with the three rules (HTTP from everywhere, SSH from `var.my_ip_cidr` only, all traffic out).

<details>
<summary>Stuck? The variable and the firewall, with gaps</summary>

In `variables.tf`:

```hcl
variable "my_ip_cidr" {
  type = string
  validation {
    condition     = can(cidrhost(___, 0))
    error_message = "my_ip_cidr must be a CIDR such as 203.0.113.7/32."
  }
}
```

In `main.tf`:

```hcl
resource "aws_security_group" "clippy" {
  name        = "clippy-staging"
  description = "Clippy staging server"
  vpc_id      = ___
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.clippy.id
  cidr_ipv4         = "___"
  ip_protocol       = "tcp"
  from_port         = ___
  to_port           = ___
}

resource "aws_vpc_security_group_ingress_rule" "ssh" {
  security_group_id = aws_security_group.clippy.id
  cidr_ipv4         = ___
  ip_protocol       = "tcp"
  from_port         = ___
  to_port           = ___
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.clippy.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"        # every protocol
}
```

</details>

> [!NOTE]
> **Think** Why must `my_ip_cidr` have no default? What would a default of `0.0.0.0/0` mean for everybody who forgets to set it? And what happens to your SSH access the day your internet provider changes your address?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - The server

TODO 4: the `aws_instance`. Read the TODO list carefully: size, image, subnet, IMDSv2, `templatefile()`, the name tag, and `depends_on` for the route table association. Add the outputs (TODO 6).

<details>
<summary>Stuck? The server and the outputs, with gaps</summary>

In `main.tf`:

```hcl
resource "aws_instance" "clippy" {
  ami                    = data.aws_ssm_parameter.ubuntu.value
  instance_type          = "___"
  subnet_id              = aws_subnet.public[___].id
  vpc_security_group_ids = [___]
  user_data              = templatefile("${path.module}/userdata.sh.tftpl", { clippy_ref = "___" })

  metadata_options {
    http_tokens = "___"           # this is what turns IMDSv2 on
  }

  tags       = { Name = "___" }
  depends_on = [___]              # the route to the internet must exist first
}
```

In `outputs.tf`:

```hcl
output "url" {
  value = "http://${___}/"
}

output "subnet_ids" {
  value = aws_subnet.public[*].id
}
```

</details>

```bash
terraform fmt
terraform plan
terraform apply
```

Open the `url` output in your browser. It may take a minute or two: the server is still installing when Terraform says it is done. Terraform manages the *machine*, not what finishes running inside it.

```bash
curl -s -X POST "$(terraform output -raw url)shorten" -H 'Content-Type: application/json' -d '{"url":"https://ironhack.com"}'
```

> [!NOTE]
> **Think** Terraform said "Apply complete" and the page still did not load. Where do you look to find out whether the user data finished? (Hint: `/var/log/cloud-init-output.log`, and how would you read it without SSH keys?)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Destroy it. Build it again.

```bash
terraform destroy
terraform apply
```

Compare the two applies. Is the public IP the same? Is the URL you sent to your colleagues still valid? Why?

> [!NOTE]
> **Think** Everything else came back identical, but the address changed. Which AWS resource gives you an address that survives a rebuild, and what does it cost when it is *not* attached to a server?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=e359a429" width="640" alt="Terminal recording: verify.sh checking the live app and the Terraform state, ending with ALL CHECKS PASSED 22 of 22"></p>

```bash
./verify.sh
```

It checks your code, reads the **real resources** (two zones, routes, firewall, IMDSv2, no NAT Gateway) and uses the app. It also runs `terraform plan` and requires "no changes". Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** `Error: No valid credential sources`: `aws sts get-caller-identity` first. `healthz` never answers: the instance is not in a subnet routed to the internet gateway, or the user data failed (read `/var/log/cloud-init-output.log` through the EC2 console "Get system log"). `Unsupported argument` on `aws_vpc_security_group_ingress_rule`: you wrote the old inline rules; this lab uses the separate rule resources.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=97c8ac99" width="640" alt="Terminal recording: teardown.sh destroying 12 resources, then verify-teardown.sh ending with TEARDOWN VERIFIED 5 of 5"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh` (it runs `terraform destroy`). Everything is named after the lab tag.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `terraform/` with your `.tf` files (the provided `userdata.sh.tftpl` stays as it is)

**Questions to answer**

1. Paste `terraform output` and the response of `curl <url>/healthz`. Which resources did Terraform create and in which order? How did it know the order?
2. Run `terraform destroy` then `terraform apply` again and paste the end of both. Is the new public IP the same? What does that tell you about Elastic IPs and about what you hand to customers?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
