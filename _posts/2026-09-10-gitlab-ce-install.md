---
layout: single
title: "GitLab CE at Home Lab — Quick Note"
subtitle: ""
date: 2026-09-01 18:15:00 +0100
background: '/image/01.jpg'
tags: ['linux','gitlab']
toc: true
toc_sticky: true
categories:
  - Linux
---

{% raw %}

# GitLab CE at Home Lab — Quick Note

A simple GitLab Community Edition installation on **AlmaLinux 9**.

## 1. Install GitLab CE

Set the hostname:

````bash
hostnamectl set-hostname gitlab.home.lab
````

Install required packages:

````bash
dnf update -y
dnf install -y curl openssh-server
systemctl enable --now sshd
````

Open firewall:

````bash
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=ssh
firewall-cmd --reload
````

Add the GitLab CE repository:

````bash
curl -s https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | bash
````

Install GitLab:

````bash
EXTERNAL_URL="http://gitlab.home.lab" dnf install -y gitlab-ce
````

Check services:

````bash
gitlab-ctl status
````

GitLab configuration is stored mainly in:

````text
/etc/gitlab/gitlab.rb
````

---

## 2. Configure / Reconfigure GitLab

Edit configuration:

````bash
vi /etc/gitlab/gitlab.rb
````

For example:

````ruby
external_url 'http://gitlab.home.lab'
````

After **any configuration change**, apply it with:

````bash
gitlab-ctl reconfigure
````

Check:

````bash
gitlab-ctl status
````

### Example: Change External URL

Change:

````ruby
external_url 'http://gitlab.home.lab'
````

to:

````ruby
external_url 'https://gitlab.home.lab'
````

Then:

````bash
gitlab-ctl reconfigure
````

### Important concept

````text
/etc/gitlab/gitlab.rb
        ↓
gitlab-ctl reconfigure
        ↓
GitLab generates/applies service configuration
````

So:

> **Edit `gitlab.rb` → run `gitlab-ctl reconfigure`.**

---

## 3. Change Root Password with Rails Console

Start the GitLab Rails console:

````bash
[root@gitlab ~]# gitlab-rails console
--------------------------------------------------------------------------------
 Ruby:         ruby 3.3.12 (2026-07-16 revision 0581089df9) [x86_64-linux]
 GitLab:       19.4.1 (191678a3764) FOSS
 GitLab Shell: 14.57.3
 PostgreSQL:   17.11
------------------------------------------------------------[ booted in 38.77s ]
Loading production environment (Rails 7.2.3.1)
````

Find the root user:

````ruby
gitlab(prod)> u = User.find_by_username('root')
=> #<User id:1 @root>
````

Set the new password:

````ruby
gitlab(prod)> u.password = 'Gitlab123'
=> "Gitlab123"
gitlab(prod)> u.password_confirmation = 'Gitlab123'
=> "Gitlab123"
````

Verify the password:

````ruby
gitlab(prod)> u.save!(validate: false)
=> true
````

Reload configuration:

````ruby
gitlab(prod)> u.reload
=> #<User id:1 @root>
````

Validate new password:

````ruby
gitlab(prod)> u.valid_password?('Gitlab123')
=> true
````


Login:

````text
URL:      http://gitlab.home.lab
Username: root
Password: Gitlab123
````
---

## Useful Commands

````bash
# Status
gitlab-ctl status

# Apply configuration
gitlab-ctl reconfigure

# Restart GitLab
gitlab-ctl restart

# Start
gitlab-ctl start

# Stop
gitlab-ctl stop

# Rails console
gitlab-rails console

# Main configuration
vi /etc/gitlab/gitlab.rb
````

### Mental model

````text
GitLab package
     │
     ├── /etc/gitlab/gitlab.rb     ← configuration
     │
     ├── gitlab-ctl                ← administration
     │
     └── gitlab-rails console      ← GitLab application/database
````

{% endraw %}