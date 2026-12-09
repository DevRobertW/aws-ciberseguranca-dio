# Checklist e Perguntas de Revisão

Tags: #linux #ciberseguranca #revisao #checklist #dio

Use este checklist para autoavaliação periódica antes de avançar para os módulos de nuvem e segurança avançada.

## Checklist de Domínio Prático
- [ ] Sei diferenciar **Ubuntu Server** de **Ubuntu Desktop** e explicar por que servidores na nuvem (como AWS) usam Server ([[Instalando o Linux]]).
- [ ] Sei ler todos os campos do prompt `usuario@maquina:~$` e diferenciar `$` de `#` ([[Terminal Linux - Apresentação]]).
- [ ] Consigo consultar ajuda com `--help`, `man` e `help`, além de interpretar `ls -lha` ([[Obtendo Ajuda no Linux]]).
- [ ] Sei criar e remover arquivos e diretórios com segurança, incluindo nomes com espaços e filtros `*`, `?`, `[ ]` e `^` ([[Criando Diretórios]], [[Excluindo Arquivos e Diretórios]], [[Filtrando a Exibição de Arquivos]]).
- [ ] Sei localizar arquivos em toda a árvore de diretórios com `find -name` ([[Localizando Arquivos]]).
- [ ] Consigo visualizar arquivos com `cat` e editar configurações tanto no `nano` quanto no `vi` ([[Trabalhando com Arquivos de Texto]]).
- [ ] Sei auditar, filtrar e configurar data/hora no `history` ([[Histórico de Comandos]]).
- [ ] Entendo como funcionam `sudo`, `/etc/sudoers`, `su` e os riscos de permanecer logado como `root` ([[Executando Tarefas Administrativas como Root]], [[Logando como Usuário Root]]).
- [ ] Sei criar, editar, expirar e excluir usuários e grupos (`useradd`, `usermod`, `userdel`, `passwd -e`, `groupadd`, `gpasswd -d`) ([[Criando e Excluindo Usuários]], [[Editando Informações do Usuário]], [[Criando Novos Grupos]], [[Adicionando Usuários a Grupos]]).
- [ ] Consigo acessar servidores via `ssh`, inspecionar logs em `systemctl status sshd` e gerenciar `/etc/ssh/sshd_config` ([[Acesso Remoto via Linux (SSH)]], [[Liberando Acesso Remoto do Usuário Root]]).
- [ ] Sei ler blocos de permissão `rwx` (dono, grupo, outros), alterar posse com `chown` e configurar permissões com `chmod` numérico (`750`, `744`, `777`) e simbólico (`+x`/`-x`) ([[Conhecendo o Sistema de Permissões]], [[Alterando Permissões de Diretórios e Arquivos]], [[Entendendo Permissões de Execução para Scripts]]).
- [ ] Consigo escrever um Shell Script com `#!/bin/bash`, senha criptografada via `openssl` e executar com `chmod +x` ([[Shell Script - Criando Usuários em Lote]]).
- [ ] Sei diferenciar *Hacker* vs. *Cracker*, *White/Black/Grey Hat* e *Red/Blue/Purple Team* ([[O que é Hacking]], [[Blue Team vs Red Team]]).
- [ ] Reconheço as principais ameaças (*Phishing*, *Ransomware*, *XSS*, *SQL Injection*, *Cryptojacking*) e boas práticas (*Privilégio Mínimo*, *MFA*, *Backup*) ([[Principais Tipos de Ameaças]], [[Boas Práticas em Cibersegurança]]).
- [ ] Entendo os modelos **OSI (7 camadas)** e **TCP/IP (4 camadas)**, portas comuns e estrutura de **IPv4/IPv6** ([[Protocolos de Redes de Computadores]], [[Endereços de IP]]).
- [ ] Sei diferenciar **VPN**, **Proxy** e **Rede Tor**, além de configurar VMs no **VirtualBox** com **Kali Linux** e **Tails Linux** ([[Privacidade com Proxy e VPN]], [[Instalando o Kali Linux no VirtualBox]], [[Instalando o Tails Linux no VirtualBox]]).

## Simulado Rápido de Revisão (Sem Consultar)
1. Qual é a diferença entre `usermod -G GRP_VEN mariana` e `gpasswd -d mariana sudo`?
2. Por que `useradd -p Senha123 usuario` não funciona para login e como resolver?
3. O que acontece se um usuário for adicionado ao grupo `sudo` enquanto já está conectado via SSH?
4. Como configurar o `history` para exibir data e hora de cada comando executado?
5. Por que o acesso SSH direto como `root` vem bloqueado por padrão no Ubuntu e onde essa regra é configurada?

> [!TIP] Gabarito rápido
> Consulte as notas linkadas no checklist acima ou o [[Guia de Revisão - Comandos Linux Essenciais]] para validar suas respostas.
