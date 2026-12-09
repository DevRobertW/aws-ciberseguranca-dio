# AWS - Cibersegurança (DIO) — Material de Estudos em Obsidian

Repositório de notas de estudo estruturadas em **Markdown compatível com Obsidian**, baseadas nas aulas do bootcamp **AWS - Cibersegurança** da **DIO (Digital Innovation One)**.

## Objetivo do Repositório
Consolidar o conteúdo das aulas em um material didático, aprofundado e interconectado por links internos (`[[Nome da Nota]]`), servindo como base de consulta rápida, revisão ativa e portfólio de estudos em **Linux, Cibersegurança e Computação em Nuvem (AWS)**.

## Organização das Pastas

A estrutura segue exatamente a trilha oficial do bootcamp na DIO:

```text
AWS - Cibersegurança/
├── README.md
├── Índice de Estudos.md
├── 01 - IA e Agentes/
├── 02 - Linux para Cibersegurança/
│   ├── 01 - Instalando o Linux/
│   ├── 02 - Acesso Remoto a Máquinas Linux/
│   ├── 03 - Manipulando Arquivos no Linux/
│   └── 04 - Gerenciando Usuários no Linux/
├── 03 - Fundamentos de Cibersegurança/
├── 04 - Segurança na AWS/
├── 05 - Pentest e Hacking Ético/
├── 06 - Exploração de Vulnerabilidades/
├── 07 - Projeto Final/
├── 08 - Revisão/
└── Glossário/
```

## Conteúdo Disponível

### Módulo 02 — Linux para Cibersegurança *(21 aulas estruturadas)*
- **Instalando o Linux:** Ubuntu Server 22.04 LTS vs. Desktop e contexto de nuvem.
- **Acesso Remoto a Máquinas Linux:** acesso via `ssh`, configuração do `sshd` (`/etc/ssh/sshd_config`), `PermitRootLogin` e auditoria com `systemctl status sshd`.
- **Manipulando Arquivos no Linux:** terminal e prompt (`$` vs. `#`), ajuda (`--help`, `man`, `help`, `ls -lha`), criação e exclusão de diretórios/arquivos (`mkdir`, `rmdir`, `rm -rf`), busca (`find`), filtros (`| more`, `*`, `?`, `[ ]`, `^`), editores (`vi`, `nano`, `cat`) e auditoria de histórico (`history`, `grep`, `HISTTIMEFORMAT`, `.bashrc`).
- **Gerenciando Usuários no Linux:** privilégios com `sudo` e `/etc/sudoers`, `root` e `su`, ciclo de vida de usuários (`useradd`, `usermod`, `userdel`, `chsh`, `passwd -e`, `/etc/passwd`), grupos (`groupadd`, `groupdel`, `gpasswd -d`, `/etc/group`), permissões (`rwx`, `chown`, `chmod` numérico e simbólico `+x`/`-x`) e automação com Shell Script em lote (`#!/bin/bash`, `openssl passwd -crypt`).

### Módulo 03 — Fundamentos de Cibersegurança *(25 aulas estruturadas)*
- **Princípios da Cibersegurança:** conceito de cibersegurança (CISA), pilares, Hacking/Ethical Hacking (*White/Black/Grey Hat*), ameaças (*Phishing*, *Ransomware*, *XSS*, *SQL Injection*, *Cryptojacking*), boas práticas (*Privilégio Mínimo*, *MFA*, *Backup*) e *Red/Blue/Purple Team*.
- **Sistemas Operacionais e Máquinas Virtuais:** fundamentos de SO (*Kernel*, *Shell*, *Drivers*), Windows, Linux (*Unix*, *Open Source*, *CVE/CVSS*) e laboratório no **VirtualBox** (Windows XP, Windows 10 e **Kali Linux**).
- **Fundamentos de Redes de Computadores:** nós, links, arquiteturas (*Cliente-Servidor* vs. *P2P*), topologias, tipos de rede (LAN/MAN/WAN/SAN/VLAN), modelos **OSI** e **TCP/IP**, portas, **IPv4/IPv6** e privacidade com **Proxy** e **VPN**.
- **Introdução à Deep Web e Anonimato:** *Surface Web* vs. *Deep/Dark Web*, **Tor Browser**, **Tails Linux**, **VPN** (Windscribe) e **Proxy**.

### Demais Módulos e Apoio
- **Módulos 01 e 03 a 07:** pastas e notas de índice preparadas para receber as próximas aulas da trilha.
- **08 - Revisão:** [Guia de Revisão - Comandos Linux Essenciais.md](08%20-%20Revis%C3%A3o/Guia%20de%20Revis%C3%A3o%20-%20Comandos%20Linux%20Essenciais.md) e [Checklist e Perguntas de Revisão.md](08%20-%20Revis%C3%A3o/Checklist%20e%20Perguntas%20de%20Revis%C3%A3o.md).
- **Glossário:** [Glossário Técnico.md](Gloss%C3%A1rio/Gloss%C3%A1rio%20T%C3%A9cnico.md).

## Ferramentas Utilizadas
- **Obsidian** (Markdown e grafo de links internos `[[...]]`)
- **Ubuntu Server 22.04 LTS** / **VirtualBox**
- **SSH / PuTTY** e **Bash / Shell Script**
- **Git / GitHub** para versionamento

> [!NOTE]
> Este repositório contém apenas notas de estudo autorais em Markdown. Vídeos originais das aulas e arquivos brutos de transcrição não são versionados.
