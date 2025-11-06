# ansible
Learning ansible with Kikinovak

# Installer Ansible

## Challenge n°1
- Démarrez la VM `ubuntu` depuis le répertoire `atelier-01`.
	- `[ema@localhost:atelier-01] $ vagrant up ubuntu`
- Connectez-vous à cette VM.
	- `[ema@localhost:atelier-01] $ vagrant ssh ubuntu`
	- Resultat : `vagrant@ubuntu:~$`
- Rafraîchissez les informations sur les paquets.
```bash
vagrant@ubuntu:~$ sudo apt update
Get:1 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Hit:2 http://us.archive.ubuntu.com/ubuntu jammy InRelease
Get:3 http://us.archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]
Get:4 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [2,776 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages [3,065 kB]
Get:7 http://security.ubuntu.com/ubuntu jammy-security/main Translation-en [403 kB]
Get:8 http://security.ubuntu.com/ubuntu jammy-security/restricted amd64 Packages [4,623 kB]
Get:9 http://us.archive.ubuntu.com/ubuntu jammy-updates/main Translation-en [473 kB]
Get:10 http://us.archive.ubuntu.com/ubuntu jammy-updates/restricted amd64 Packages [4,832 kB]
Get:11 http://us.archive.ubuntu.com/ubuntu jammy-updates/restricted Translation-en [898 kB]
Get:12 http://security.ubuntu.com/ubuntu jammy-security/restricted Translation-en [859 kB]
Get:13 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 Packages [1,242 kB]
Get:14 http://us.archive.ubuntu.com/ubuntu jammy-updates/universe Translation-en [307 kB]
Get:15 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 Packages [1,008 kB]
Get:16 http://security.ubuntu.com/ubuntu jammy-security/universe Translation-en [220 kB]
Fetched 21.1 MB in 10s (2,169 kB/s)
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
11 packages can be upgraded. Run 'apt list --upgradable' to see them.
```
- Recherchez le paquet ansible avec les options qui vont bien.
```
vagrant@ubuntu:~$ apt-cache search --names-only ansible
ansible - Configuration management, deployment, and task execution system
ansible-core - Configuration management, deployment, and task execution system
ansible-lint - lint tool for Ansible playbooks
ansible-mitogen - Fast connection strategy for Ansible
python-ansible-runner-doc - library that interfaces with Ansible (docs)
python-networking-ansible-doc - OpenStack virtual network service - Ansible plugin (docs)
python3-ansible-runner - library that interfaces with Ansible (Python 3.x)
python3-networking-ansible - OpenStack virtual network service - Ansible plugin (Python 3.x)
```
- Installez le paquet officiel fourni par la distribution.
    - `vagrant@ubuntu:~$ sudo apt install -y ansible`
- Vérifiez si l'installation s'est bien déroulée + Notez la version d'Ansible.

```
vagrant@ubuntu:~$ ansible --version
ansible 2.10.8
  config file = None
  configured module search path = ['/home/vagrant/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3/dist-packages/ansible
  executable location = /usr/bin/ansible
  python version = 3.10.12 (main, Aug 15 2025, 14:32:43) [GCC 11.4.0]
```
- Déconnectez-vous et supprimez la VM.
```
vagrant@ubuntu:~$ exit
logout
Connection to 127.0.0.1 closed.
[ema@localhost:atelier-01] $ vagrant destroy ubuntu
    ubuntu: Are you sure you want to destroy the 'ubuntu' VM? [y/N] y
==> ubuntu: Forcing shutdown of VM...
==> ubuntu: Destroying VM and associated drives...
```
## Challenge n°2
```
vagrant@ubuntu:~$ ansible --version
ansible [core 2.17.14]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['/home/vagrant/.ansible/plugins/modules', '/usr/share/ansible/plugins/modules']
  ansible python module location = /usr/lib/python3/dist-packages/ansible
  ansible collection location = /home/vagrant/.ansible/collections:/usr/share/ansible/collections
  executable location = /usr/bin/ansible
  python version = 3.10.12 (main, Aug 15 2025, 14:32:43) [GCC 11.4.0] (/usr/bin/python3)
  jinja version = 3.0.3
  libyaml = True
```
*Cette version est plus récente que celle du challenge précédent.*

## Challenge n°3
- Lancez une VM Rocky Linux et installez Ansible en utilisant PIP et Virtualenv.
    - `[ema@localhost:atelier-01] $ vagrant up rocky`
    - `[ema@localhost:atelier-01] $ vagrant ssh rocky`
    - `[vagrant@rocky ~]$ sudo dnf install python3-pip`
    - Je n'ai pas trouvé de packet venv avec le gestionnaire dnf, je passe par pip.
    - Je créé et active un nouvel environnement virtuel :
        - `[vagrant@rocky ~]$ python3 -m venv ~/.venv/challenge_3`
        - `[vagrant@rocky ~]$ source ~/.venv/challenge_3/bin/activate`
        - `(challenge_3) [vagrant@rocky ~]$ ansible --version`
            - `ansible [core 2.15.13]`

# Authedntification

## Challenge :
*Faites le nécessaire pour réussir un ping Ansible comme ceci :*
```
$ ansible all -i target01,target02,target03 -m ping
target03 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
target02 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
target01 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

----
- Je me connecte au `Control Host` :
```
[ema@localhost:atelier-03] $ vagrant ssh control
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Thu Nov  6 08:04:03 AM UTC 2025

  System load:           0.0
  Usage of /:            17.2% of 30.34GB
  Memory usage:          32%
  Swap usage:            0%
  Processes:             142
  Users logged in:       0
  IPv4 address for eth0: 10.0.2.15
  IPv6 address for eth0: fd17:625c:f037:2:a00:27ff:fe16:ddef


This system is built by the Bento project by Chef Software
More information can be found at https://github.com/chef/bento

Use of this system is acceptance of the OS vendor EULA and License Agreements.
vagrant@control:~$
```
- Je rajoute mes `Target Hosts` à ma liste de résolution locale de nom :
`sudo nano /etc/hosts`
```
192.168.56.20   target01
192.168.56.30   target02
192.168.56.40   target03
```

- Je rajoute leurs clés publiques à la liste de mes hôtes connus
```
vagrant@control:~$ ssh-keyscan -t rsa target01 target02 target03 >> .ssh/known_hosts
# target01:22 SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.13
# target02:22 SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.13
# target03:22 SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.13
vagrant@control:~$
```

- Je crée une paire de clés sur mon `Control Host`
```
vagrant@control:~$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/vagrant/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/vagrant/.ssh/id_rsa
Your public key has been saved in /home/vagrant/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:7KP47VvHB5FVmRChYsRVUiBbeHe59XQBoULSvVVXCNU vagrant@control
The key's randomart image is:
+---[RSA 3072]----+
|       .o++==@X*X|
|        +++o+=.=E|
|         =.o* ..=|
|       .. o. . ..|
|        S   .    |
|       .   . .   |
|        o . o .  |
|     . o o . .   |
|    ..o.+.       |
+----[SHA256]-----+
vagrant@control:~$
```

- Je distribue ma clé publique à mes `Target Hosts`
*(Je n'en montre q'un ici)*
```
vagrant@control:~$ ssh-copy-id vagrant@target03
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/vagrant/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
vagrant@target03's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'vagrant@target03'"
and check to make sure that only the key(s) you wanted were added.

vagrant@control:~$
```
- Je peux désormais effectuer le ping
```
 vagrant@control:~$ ansible all -i target01,target02,target03 -m ping
target03 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
target02 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
target01 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
vagrant@control:~$
```


# Configuration de base

- Éditez `/etc/hosts` de manière à ce que les `Target Hosts` soient joignables par leur nom d'hôte simple.
  - Je me connecte à mon `Control Host` : `[ema@localhost:atelier-06] $ vagrant ssh control`
  - `sudo nano /etc/hosts` puis je modifie le fichier pour ajouter la résolution des noms de mes Target Hosts
  ```
  192.168.56.20   target01
  192.168.56.30   target02
  192.168.56.40   target03
  ```
- Configurez l'authentification par clé SSH avec les trois Target Hosts.
`vagrant@control:~$ ssh-keyscan -t rsa target01 target02 target03 >> .ssh/known_hosts`
```
vagrant@control:~$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/vagrant/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/vagrant/.ssh/id_rsa
Your public key has been saved in /home/vagrant/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:CKG4BG2RQ9TDiQBDlYvnR/v6GQsQ08+pdlhKbLcFrzI vagrant@control
The key's randomart image is:
+---[RSA 3072]----+
|B*=Bo.           |
|.o*o*.           |
|.oo+oo .         |
|.o o+oo.+        |
|. o..+o*So       |
|   .+o* +        |
|    .E.=         |
|    . =.+        |
|     .o+         |
+----[SHA256]-----+
vagrant@control:~$
```
```
vagrant@control:~$ ssh-copy-id vagrant@target03
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/vagrant/.ssh/id_rsa.pub"
The authenticity of host 'target03 (192.168.56.40)' can't be established.
ED25519 key fingerprint is SHA256:CifvuKnCFUxaTaHjJPvXJRQcfQVeROGRu5rhIY1FQYs.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
vagrant@target03's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'vagrant@target03'"
and check to make sure that only the key(s) you wanted were added.


```
- Installez Ansible.
  - Je vérifie que ansible n'est pas installé et l'OS de mon `Control Host`
```
vagrant@control:~$ type ansible
-bash: type: ansible: not found
```
```
vagrant@control:~$ cat /etc/os-release
PRETTY_NAME="Ubuntu 22.04.5 LTS"
NAME="Ubuntu"
VERSION_ID="22.04"
VERSION="22.04.5 LTS (Jammy Jellyfish)"
VERSION_CODENAME=jammy
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=jammy
```
  - Je mets à jour ma liste de paquets puis j'installe ansible
    - `sudo apt update`
    - `sudo apt install -y ansible`
```
vagrant@control:~$ type ansible
ansible is /usr/bin/ansible
```

- Envoyez un premier ping sans configuration : *Le ping échoue*
- Créez un fichier vide ansible.cfg dans ce répertoire.
- Vérifiez si ce fichier est bien pris en compte par Ansible.
```
vagrant@control:~/ansible/base_conf$ ansible --version | head -n 2
ansible [core 2.17.14]
  config file = /home/vagrant/ansible/base_conf/ansible.cfg
```

- Spécifiez un inventaire nommé `hosts`.
```
vagrant@control:~/ansible/base_conf$ cat hosts
[testing]
target01
target02
target03

[testing:vars]
ansible_python_interpreter=/usr/bin/python3
ansible_user=vagrant
```

*J'ai installé et configuré `direnv` pour obtenir le chemin à partir de `base_conf` et ses enfants*
```
vagrant@control:~/ansible/base_conf$ ls -la
total 28
drwxrwxr-x 4 vagrant vagrant 4096 Nov  6 10:40 .
drwxrwxr-x 3 vagrant vagrant 4096 Nov  6 10:17 ..
-rw-rw-r-- 1 vagrant vagrant   62 Nov  6 10:38 ansible.cfg
-rw-rw-r-- 1 vagrant vagrant   49 Nov  6 10:35 .envrc
-rw-rw-r-- 1 vagrant vagrant  118 Nov  6 10:40 inventory
drwxrwxr-x 2 vagrant vagrant 4096 Nov  6 10:39 logs
drwxrwxr-x 2 vagrant vagrant 4096 Nov  6 10:36 playbooks
vagrant@control:~/ansible/base_conf$ ansible --version | head -n 2
ansible [core 2.17.14]
  config file = /home/vagrant/ansible/base_conf/ansible.cfg

```
- Activez la journalisation dans ~/journal/ansible.log.
```
vagrant@control:~/ansible/base_conf$ mkdir journal
vagrant@control:~/ansible/base_conf$ touch journal/ansible.log
vagrant@control:~/ansible/base_conf$ nano ansible.cfg
```
*Je modifie ma config :*
```
[defaults]
inventory = ./hosts
log_path = ./journal/ansible.log
```
- Testez la journalisation

*Je ping*
```
vagrant@control:~/ansible/base_conf$ ansible all -m ping
target02 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
target01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
target03 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```
*Je vérifie dans mon fichier de log*
```
vagrant@control:~/ansible/base_conf$ cat journal/ansible.log
2025-11-06 10:54:21,007 p=5208 u=vagrant n=ansible | target02 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
2025-11-06 10:54:21,118 p=5208 u=vagrant n=ansible | target01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
2025-11-06 10:54:21,366 p=5208 u=vagrant n=ansible | target03 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

- Créez un groupe `[testlab]` avec vos trois Target Hosts.
- Définissez explicitement l'utilisateur vagrant pour la connexion à vos cibles.

`vagrant@control:~/ansible/base_conf$ nano hosts
`
```
[testlab]
target01
target02
target03

[testlab:vars]
ansible_python_interpreter=/usr/bin/python3
ansible_user=vagrant
```



- Envoyez un ping Ansible vers le groupe de machines `[all]`.
`ansible all -m ping`

- Définissez l'élévation des droits pour l'utilisateur `vagrant` sur les Target Hosts.

*Je rajoute `ansible_become=yes` dans mon fichier de `hosts`*

- Affichez la première ligne du fichier `/etc/shadow` sur tous les Target Hosts.
```
vagrant@control:~/ansible/base_conf$ ansible all -a "head -n 1 /etc/shadow"
target02 | CHANGED | rc=0 >>
root:!:20384:0:99999:7:::
target01 | CHANGED | rc=0 >>
root:$6$RhLTeLPrOa8atE7M$XlElJCnmheVLp2p9Gybrs7Zr2.X4dKjV5h5WUzPCe.dO016Hf18hUFaal5rw3WFFhtWnLFk55HV01tamofh1G.::0:99999:7:::
target03 | CHANGED | rc=0 >>
root:*:19977:0:99999:7:::
```

- Quittez le Control Host et supprimez toutes les VM de l'atelier.
```
vagrant@control:~/ansible/base_conf$ exit
logout
Connection to 127.0.0.1 closed.
[ema@localhost:atelier-06] $ vagrant destroy -f
==> target03: Forcing shutdown of VM...
==> target03: Destroying VM and associated drives...
==> target02: Forcing shutdown of VM...
==> target02: Destroying VM and associated drives...
==> target01: Forcing shutdown of VM...
==> target01: Destroying VM and associated drives...
==> control: Forcing shutdown of VM...
==> control: Destroying VM and associated drives...
```


# Ansible et l'indempotence




- Installez successivement les paquets tree, git et nmap sur toutes les cibles.

*Je me déplace déjà sur le dir qui prend en compte mon ansible.cfg*
```
[vagrant@ansible ~]$ cd ansible/projets/ema/
```

*puis:*
```
[vagrant@ansible ema]$ ansible all -m package -a "name=tree"
rocky | SUCCESS => {
    "changed": false,
    "msg": "Nothing to do",
    "rc": 0,
    "results": []
}
debian | CHANGED => {
    "cache_update_time": 1761245363,
    "cache_updated": false,
    "changed": true,
    "stderr": "",
    "stderr_lines": [],
    "stdout": "Reading package lists...\nBuilding dependency tree...\nReading state information...\nThe following NEW packages will be installed:\n  tree\n0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.\nNeed to get 52.5 kB of archives.\nAfter this operation, 116 kB of additional disk space will be used.\nGet:1 http://httpredir.debian.org/debian bookworm/main amd64 tree amd64 2.1.0-1 [52.5 kB]\nFetched 52.5 kB in 5s (10.2 kB/s)\nSelecting previously unselected package tree.\r\n(Reading database ... \r(Reading database ... 5%\r(Reading database ... 10%\r(Reading database ... 15%\r(Reading database ... 20%\r(Reading database ... 25%\r(Reading database ... 30%\r(Reading database ... 35%\r(Reading database ... 40%\r(Reading database ... 45%\r(Reading database ... 50%\r(Reading database ... 55%\r(Reading database ... 60%\r(Reading database ... 65%\r(Reading database ... 70%\r(Reading database ... 75%\r(Reading database ... 80%\r(Reading database ... 85%\r(Reading database ... 90%\r(Reading database ... 95%\r(Reading database ... 100%\r(Reading database ... 34138 files and directories currently installed.)\r\nPreparing to unpack .../tree_2.1.0-1_amd64.deb ...\r\nUnpacking tree (2.1.0-1) ...\r\nSetting up tree (2.1.0-1) ...\r\nProcessing triggers for man-db (2.11.2-2) ...\r\n",
    "stdout_lines": [
        "Reading package lists...",
        "Building dependency tree...",
        "Reading state information...",
        "The following NEW packages will be installed:",
        "  tree",
        "0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.",
        "Need to get 52.5 kB of archives.",
        "After this operation, 116 kB of additional disk space will be used.",
        "Get:1 http://httpredir.debian.org/debian bookworm/main amd64 tree amd64 2.1.0-1 [52.5 kB]",
        "Fetched 52.5 kB in 5s (10.2 kB/s)",
        "Selecting previously unselected package tree.",
        "(Reading database ... ",
        "(Reading database ... 5%",
        "(Reading database ... 10%",
        "(Reading database ... 15%",
        "(Reading database ... 20%",
        "(Reading database ... 25%",
        "(Reading database ... 30%",
        "(Reading database ... 35%",
        "(Reading database ... 40%",
        "(Reading database ... 45%",
        "(Reading database ... 50%",
        "(Reading database ... 55%",
        "(Reading database ... 60%",
        "(Reading database ... 65%",
        "(Reading database ... 70%",
        "(Reading database ... 75%",
        "(Reading database ... 80%",
        "(Reading database ... 85%",
        "(Reading database ... 90%",
        "(Reading database ... 95%",
        "(Reading database ... 100%",
        "(Reading database ... 34138 files and directories currently installed.)",
        "Preparing to unpack .../tree_2.1.0-1_amd64.deb ...",
        "Unpacking tree (2.1.0-1) ...",
        "Setting up tree (2.1.0-1) ...",
        "Processing triggers for man-db (2.11.2-2) ..."
    ]
}
suse | CHANGED => {
    "changed": true,
    "cmd": [
        "/usr/bin/zypper",
        "--quiet",
        "--non-interactive",
        "--xmlout",
        "install",
        "--type",
        "package",
        "--auto-agree-with-licenses",
        "--no-recommends",
        "--",
        "+tree"
    ],
    "name": [
        "tree"
    ],
    "rc": 0,
    "state": "present",
    "stderr": "",
    "stderr_lines": [],
    "stdout": "<?xml version='1.0'?>\n<stream>\n<install-summary download-size=\"56772\" space-usage-diff=\"116508\" space-usage-installed=\"116508\" space-usage-removed=\"0\" packages-to-change=\"1\" need-restart=\"0\" need-reboot=\"0\">\n<to-install>\n<solvable type=\"package\" name=\"tree\" edition=\"1.7.0-150000.3.2.1\" arch=\"x86_64\" repository=\"repo-sle-update\" summary=\"File listing as a tree\">\n<description>Tree is a recursive directory listing command that produces a depth\nindented listing of files, which is colorized ala dircolors if the\nLS_COLORS environment variable is set and output is to tty.</description></solvable>\n</to-install>\n</install-summary>\n<prompt id=\"0\">\n<text>Backend:  classic_rpmtrans\nContinue?</text>\n<option default=\"1\" value=\"y\" desc=\"Yes, accept the summary and proceed with installation/removal of packages.\"/>\n<option value=\"n\" desc=\"No, cancel the operation.\"/>\n<option value=\"v\" desc=\"Toggle display of package versions.\"/>\n<option value=\"a\" desc=\"Toggle display of package architectures.\"/>\n<option value=\"r\" desc=\"Toggle display of repositories from which the packages will be installed.\"/>\n<option value=\"m\" desc=\"Toggle display of package vendor names.\"/>\n<option value=\"d\" desc=\"Toggle between showing all details and as few details as possible.\"/>\n<option value=\"g\" desc=\"View the summary in pager.\"/>\n</prompt>\n<download url=\"http://fr2.rpmfind.net/linux/opensuse/update/leap/15.6/sle/x86_64/tree-1.7.0-150000.3.2.1.x86_64.rpm\" percent=\"-1\" rate=\"-1\"/>\n<download url=\"http://fr2.rpmfind.net/linux/opensuse/update/leap/15.6/sle/x86_64/tree-1.7.0-150000.3.2.1.x86_64.rpm\" percent=\"0\" rate=\"0\"/>\n<download url=\"http://fr2.rpmfind.net/linux/opensuse/update/leap/15.6/sle/x86_64/tree-1.7.0-150000.3.2.1.x86_64.rpm\" percent=\"76\" rate=\"43180\"/>\n<download url=\"http://fr2.rpmfind.net/linux/opensuse/update/leap/15.6/sle/x86_64/tree-1.7.0-150000.3.2.1.x86_64.rpm\" rate=\"43180\" done=\"1\"/>\n</stream>\n",
    "stdout_lines": [
        "<?xml version='1.0'?>",
        "<stream>",
        "<install-summary download-size=\"56772\" space-usage-diff=\"116508\" space-usage-installed=\"116508\" space-usage-removed=\"0\" packages-to-change=\"1\" need-restart=\"0\" need-reboot=\"0\">",
        "<to-install>",
        "<solvable type=\"package\" name=\"tree\" edition=\"1.7.0-150000.3.2.1\" arch=\"x86_64\" repository=\"repo-sle-update\" summary=\"File listing as a tree\">",
        "<description>Tree is a recursive directory listing command that produces a depth",
        "indented listing of files, which is colorized ala dircolors if the",
        "LS_COLORS environment variable is set and output is to tty.</description></solvable>",
        "</to-install>",
        "</install-summary>",
        "<prompt id=\"0\">",
        "<text>Backend:  classic_rpmtrans",
        "Continue?</text>",
        "<option default=\"1\" value=\"y\" desc=\"Yes, accept the summary and proceed with installation/removal of packages.\"/>",
        "<option value=\"n\" desc=\"No, cancel the operation.\"/>",
        "<option value=\"v\" desc=\"Toggle display of package versions.\"/>",
        "<option value=\"a\" desc=\"Toggle display of package architectures.\"/>",
        "<option value=\"r\" desc=\"Toggle display of repositories from which the packages will be installed.\"/>",
        "<option value=\"m\" desc=\"Toggle display of package vendor names.\"/>",
        "<option value=\"d\" desc=\"Toggle between showing all details and as few details as possible.\"/>",
        "<option value=\"g\" desc=\"View the summary in pager.\"/>",
        "</prompt>",
        "<download url=\"http://fr2.rpmfind.net/linux/opensuse/update/leap/15.6/sle/x86_64/tree-1.7.0-150000.3.2.1.x86_64.rpm\" percent=\"-1\" rate=\"-1\"/>",
        "<download url=\"http://fr2.rpmfind.net/linux/opensuse/update/leap/15.6/sle/x86_64/tree-1.7.0-150000.3.2.1.x86_64.rpm\" percent=\"0\" rate=\"0\"/>",
        "<download url=\"http://fr2.rpmfind.net/linux/opensuse/update/leap/15.6/sle/x86_64/tree-1.7.0-150000.3.2.1.x86_64.rpm\" percent=\"76\" rate=\"43180\"/>",
        "<download url=\"http://fr2.rpmfind.net/linux/opensuse/update/leap/15.6/sle/x86_64/tree-1.7.0-150000.3.2.1.x86_64.rpm\" rate=\"43180\" done=\"1\"/>",
        "</stream>"
    ],
    "update_cache": false
}
```
*On peut voir que la `rocky linux` contenait déjà le package `tree`, je teste la commande:*
```
[vagrant@ansible ema]$ ansible all -m shell -a 'tree ~ executable=/bin/bash'
debian | CHANGED | rc=0 >>
/root

0 directories, 0 files
rocky | CHANGED | rc=0 >>
/root

0 directories, 0 files
suse | CHANGED | rc=0 >>
/root
├── bin
└── inst-sys

2 directories, 0 files
```
**Je n'ai pas installé git à cause du problème soulevé en cours.**


- Désinstallez successivement ces trois paquets en utilisant le paramètre supplémentaire state=absent.
```
[vagrant@ansible ema]$ ansible all -m package -a "name=tree state=absent"
suse | CHANGED => {
    "changed": true,
    "cmd": [
        "/usr/bin/zypper",
        "--quiet",
        "--non-interactive",
        "--xmlout",
        "remove",
        "--type",
        "package",
        "tree"
    ],
    "name": [
        "tree"
    ],
    "rc": 0,
    "state": "absent",
    "stderr": "",
    "stderr_lines": [],
    "stdout": "<?xml version='1.0'?>\n<stream>\n<install-summary download-size=\"0\" space-usage-diff=\"-116508\" space-usage-installed=\"0\" space-usage-removed=\"116508\" packages-to-change=\"1\" need-restart=\"0\" need-reboot=\"0\">\n<to-remove>\n<solvable type=\"package\" name=\"tree\" edition=\"1.7.0-150000.3.2.1\" arch=\"x86_64\" repository=\"@System\" summary=\"File listing as a tree\">\n<description>Tree is a recursive directory listing command that produces a depth\nindented listing of files, which is colorized ala dircolors if the\nLS_COLORS environment variable is set and output is to tty.</description></solvable>\n</to-remove>\n</install-summary>\n<prompt id=\"0\">\n<text>Backend:  classic_rpmtrans\nContinue?</text>\n<option default=\"1\" value=\"y\" desc=\"Yes, accept the summary and proceed with installation/removal of packages.\"/>\n<option value=\"n\" desc=\"No, cancel the operation.\"/>\n<option value=\"v\" desc=\"Toggle display of package versions.\"/>\n<option value=\"a\" desc=\"Toggle display of package architectures.\"/>\n<option value=\"r\" desc=\"Toggle display of repositories from which the packages will be installed.\"/>\n<option value=\"m\" desc=\"Toggle display of package vendor names.\"/>\n<option value=\"d\" desc=\"Toggle between showing all details and as few details as possible.\"/>\n<option value=\"g\" desc=\"View the summary in pager.\"/>\n</prompt>\n</stream>\n",
    "stdout_lines": [
        "<?xml version='1.0'?>",
        "<stream>",
        "<install-summary download-size=\"0\" space-usage-diff=\"-116508\" space-usage-installed=\"0\" space-usage-removed=\"116508\" packages-to-change=\"1\" need-restart=\"0\" need-reboot=\"0\">",
        "<to-remove>",
        "<solvable type=\"package\" name=\"tree\" edition=\"1.7.0-150000.3.2.1\" arch=\"x86_64\" repository=\"@System\" summary=\"File listing as a tree\">",
        "<description>Tree is a recursive directory listing command that produces a depth",
        "indented listing of files, which is colorized ala dircolors if the",
        "LS_COLORS environment variable is set and output is to tty.</description></solvable>",
        "</to-remove>",
        "</install-summary>",
        "<prompt id=\"0\">",
        "<text>Backend:  classic_rpmtrans",
        "Continue?</text>",
        "<option default=\"1\" value=\"y\" desc=\"Yes, accept the summary and proceed with installation/removal of packages.\"/>",
        "<option value=\"n\" desc=\"No, cancel the operation.\"/>",
        "<option value=\"v\" desc=\"Toggle display of package versions.\"/>",
        "<option value=\"a\" desc=\"Toggle display of package architectures.\"/>",
        "<option value=\"r\" desc=\"Toggle display of repositories from which the packages will be installed.\"/>",
        "<option value=\"m\" desc=\"Toggle display of package vendor names.\"/>",
        "<option value=\"d\" desc=\"Toggle between showing all details and as few details as possible.\"/>",
        "<option value=\"g\" desc=\"View the summary in pager.\"/>",
        "</prompt>",
        "</stream>"
    ],
    "update_cache": false
}
rocky | CHANGED => {
    "changed": true,
    "msg": "",
    "rc": 0,
    "results": [
        "Removed: tree-1.8.0-10.el9.x86_64"
    ]
}
debian | CHANGED => {
    "changed": true,
    "stderr": "",
    "stderr_lines": [],
    "stdout": "Reading package lists...\nBuilding dependency tree...\nReading state information...\nThe following packages will be REMOVED:\n  tree\n0 upgraded, 0 newly installed, 1 to remove and 0 not upgraded.\nAfter this operation, 116 kB disk space will be freed.\n(Reading database ... \r(Reading database ... 5%\r(Reading database ... 10%\r(Reading database ... 15%\r(Reading database ... 20%\r(Reading database ... 25%\r(Reading database ... 30%\r(Reading database ... 35%\r(Reading database ... 40%\r(Reading database ... 45%\r(Reading database ... 50%\r(Reading database ... 55%\r(Reading database ... 60%\r(Reading database ... 65%\r(Reading database ... 70%\r(Reading database ... 75%\r(Reading database ... 80%\r(Reading database ... 85%\r(Reading database ... 90%\r(Reading database ... 95%\r(Reading database ... 100%\r(Reading database ... 34146 files and directories currently installed.)\r\nRemoving tree (2.1.0-1) ...\r\nProcessing triggers for man-db (2.11.2-2) ...\r\n",
    "stdout_lines": [
        "Reading package lists...",
        "Building dependency tree...",
        "Reading state information...",
        "The following packages will be REMOVED:",
        "  tree",
        "0 upgraded, 0 newly installed, 1 to remove and 0 not upgraded.",
        "After this operation, 116 kB disk space will be freed.",
        "(Reading database ... ",
        "(Reading database ... 5%",
        "(Reading database ... 10%",
        "(Reading database ... 15%",
        "(Reading database ... 20%",
        "(Reading database ... 25%",
        "(Reading database ... 30%",
        "(Reading database ... 35%",
        "(Reading database ... 40%",
        "(Reading database ... 45%",
        "(Reading database ... 50%",
        "(Reading database ... 55%",
        "(Reading database ... 60%",
        "(Reading database ... 65%",
        "(Reading database ... 70%",
        "(Reading database ... 75%",
        "(Reading database ... 80%",
        "(Reading database ... 85%",
        "(Reading database ... 90%",
        "(Reading database ... 95%",
        "(Reading database ... 100%",
        "(Reading database ... 34146 files and directories currently installed.)",
        "Removing tree (2.1.0-1) ...",
        "Processing triggers for man-db (2.11.2-2) ..."
    ]
}
```

*On peut vérifier que cela a bien été désinstallé:*
```
[vagrant@ansible ema]$ ansible all -m shell -a 'tree ~ executable=/bin/bash'
debian | FAILED | rc=127 >>
/bin/bash: line 1: tree: command not foundnon-zero return code
rocky | FAILED | rc=127 >>
/bin/bash: line 1: tree: command not foundnon-zero return code
suse | FAILED | rc=127 >>
/bin/bash: tree: command not foundnon-zero return code
```


- Copiez le fichier /etc/fstab du Control Host vers tous les Target Hosts sous forme d'un fichier /tmp/test3.txt.
```
[vagrant@ansible ema]$ ansible all -m copy -a "src=/etc/fstab dest=/tmp/test3.txt"
debian | CHANGED => {
    "changed": true,
    "checksum": "0fe1d6fcaf1695fb3ef9d8a42d45d04e5e0c11c2",
    "dest": "/tmp/test3.txt",
    "gid": 0,
    "group": "root",
    "md5sum": "31623c38118cbe8247061a6bd3f239a4",
    "mode": "0644",
    "owner": "root",
    "size": 679,
    "src": "/home/vagrant/.ansible/tmp/ansible-tmp-1762428965.0954103-6447-156374879397110/source",
    "state": "file",
    "uid": 0
}
rocky | CHANGED => {
    "changed": true,
    "checksum": "0fe1d6fcaf1695fb3ef9d8a42d45d04e5e0c11c2",
    "dest": "/tmp/test3.txt",
    "gid": 0,
    "group": "root",
    "md5sum": "31623c38118cbe8247061a6bd3f239a4",
    "mode": "0644",
    "owner": "root",
    "secontext": "unconfined_u:object_r:user_home_t:s0",
    "size": 679,
    "src": "/home/vagrant/.ansible/tmp/ansible-tmp-1762428965.1048741-6446-274779315363465/source",
    "state": "file",
    "uid": 0
}
suse | CHANGED => {
    "changed": true,
    "checksum": "0fe1d6fcaf1695fb3ef9d8a42d45d04e5e0c11c2",
    "dest": "/tmp/test3.txt",
    "gid": 0,
    "group": "root",
    "md5sum": "31623c38118cbe8247061a6bd3f239a4",
    "mode": "0644",
    "owner": "root",
    "size": 679,
    "src": "/home/vagrant/.ansible/tmp/ansible-tmp-1762428965.1269746-6448-163336668950509/source",
    "state": "file",
    "uid": 0
}
```


- Supprimez le fichier /tmp/test3.txt sur les Target Hosts en utilisant le module file avec le paramètre state=absent.

*Je supprime le fichier avec `state=absent` et j'enlève le `src=`*
```
[vagrant@ansible ema]$ ansible all -m file -a "dest=/tmp/test3.txt state=absent"
debian | CHANGED => {
    "changed": true,
    "path": "/tmp/test3.txt",
    "state": "absent"
}
rocky | CHANGED => {
    "changed": true,
    "path": "/tmp/test3.txt",
    "state": "absent"
}
suse | SUCCESS => {
    "changed": false,
    "path": "/tmp/test3.txt",
    "state": "absent"
}
```



- Enfin, affichez l'espace utilisé par la partition principale sur tous les Target Hosts. Que remarquez-vous ?
```
[vagrant@ansible ema]$ ansible all -m command -a "df -h /"
debian | CHANGED | rc=0 >>
Filesystem                       Size  Used Avail Use% Mounted on
/dev/mapper/debian--12--vg-root   62G  1.7G   57G   3% /
rocky | CHANGED | rc=0 >>
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        61G  2.0G   59G   4% /
suse | CHANGED | rc=0 >>
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda3        64G  2.3G   58G   4% /
```
*La commande n'est pas idempotente, le statut est toujours `CHANGED`*
