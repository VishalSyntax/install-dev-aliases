# dev-aliases

![Platform](https://img.shields.io/badge/platform-Windows-blue?logo=windows)
![Shell](https://img.shields.io/badge/shell-CMD%20%7C%20PowerShell-informational?logo=powershell)
![License](https://img.shields.io/badge/license-MIT-green)
![Aliases](https://img.shields.io/badge/aliases-28-orange)
![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen)

📖 **Documentation:** https://vishalsyntax.github.io/install-dev-aliases/

I got tired of typing `terraform apply --auto-approve` and `git log --oneline` over and over, so I built this. It's a simple one-click installer that sets up short aliases for Terraform and Git on Windows — works in both CMD and PowerShell.

---

## What's included

| Tool      | Aliases |
|-----------|---------|
| Terraform | `tf` `tfi` `tfp` `tfa` `tfd` `tfv` `tff` `tfo` `tfs` `tfws` |
| Git       | `g` `gs` `ga` `gc` `gp` `gl` `gb` `gco` `gd` `glog` `gst` `gstp` `grs` `grss` `gm` `grb` `grt` `gcl` |

Docker and kubectl aliases coming soon — contributions welcome!

---

## Installation

### CMD

```cmd
scripts\install.cmd
```

### PowerShell

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
.\scripts\install.ps1
```

Both scripts create `.cmd` wrapper files in `%USERPROFILE%\bin`, add PowerShell functions to your `$PROFILE`, and update your User `PATH` automatically.

Restart your terminal after running.

---

## Alias reference

### Terraform

| Alias  | Command |
|--------|---------|
| `tf`   | `terraform` |
| `tfi`  | `terraform init` |
| `tfp`  | `terraform plan` |
| `tfa`  | `terraform apply --auto-approve` |
| `tfd`  | `terraform destroy --auto-approve` |
| `tfv`  | `terraform validate` |
| `tff`  | `terraform fmt` |
| `tfo`  | `terraform output` |
| `tfs`  | `terraform show` |
| `tfws` | `terraform workspace` |

### Git

| Alias  | Command |
|--------|---------|
| `g`    | `git` |
| `gs`   | `git status` |
| `ga`   | `git add` |
| `gc`   | `git commit` |
| `gp`   | `git push` |
| `gl`   | `git pull` |
| `gb`   | `git branch` |
| `gco`  | `git checkout` |
| `gd`   | `git diff` |
| `glog` | `git log --oneline` |
| `gst`  | `git stash` |
| `gstp` | `git stash pop` |
| `grs`  | `git restore` |
| `grss` | `git restore --staged` |
| `gm`   | `git merge` |
| `grb`  | `git rebase` |
| `grt`  | `git remote -v` |
| `gcl`  | `git clone` |

---

## Bonus scripts

| Script | What it does |
|--------|-------------|
| `scripts\setup-terraform-cache.cmd` | Sets up a shared Terraform data directory so providers don't re-download every init |
| `scripts\setup-terraform-cache.ps1` | Same thing but for PowerShell |

---

## Project structure

```
install-dev-aliases/
├── scripts/
│   ├── install.cmd
│   ├── install.ps1
│   ├── setup-terraform-cache.cmd
│   └── setup-terraform-cache.ps1
├── docs/
│   ├── index.md
│   ├── installation.md
│   ├── aliases-reference.md
│   ├── terraform-cache.md
│   └── contributing.md
├── .github/workflows/
│   └── deploy-docs.yml
├── mkdocs.yml
├── CONTRIBUTING.md
└── README.md
```

---

## Contributing

Want to add Docker, kubectl, AWS CLI or other aliases? See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — free to use and share.
