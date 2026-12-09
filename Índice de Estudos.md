# Índice de Estudos — AWS e Cibersegurança (DIO)

Tags: #indice #bootcamp #dio #linux #aws #ciberseguranca

Bem-vindo ao seu cofre de estudos estruturado exatamente conforme a trilha oficial do bootcamp **AWS - Cibersegurança (DIO)**.

---

## Módulo 01 — Potencializando Sua Jornada com Inteligência Artificial e Agentes *(6 atividades)*
- [[Módulo 01 - IA e Agentes (Aguardando Aulas)]]

---

## Módulo 02 — Linux para Cibersegurança: Terminal, Usuários, Permissões e Acesso Remoto *(5 cursos)*

### Curso 1: Introdução ao Sistema Operacional Linux
- *(Sem arquivos de transcrição nesta pasta — módulo introdutório teórico)*

### Curso 2: Instalando o Linux
1. [[Instalando o Linux]] — Escolha do Ubuntu Server 22.04 LTS, Desktop vs. Server e contexto de nuvem.

### Curso 3: Acesso Remoto a Máquinas Linux
1. [[Acesso Remoto via Linux (SSH)]] — Conexão remota nativa de Linux para Linux com `ssh usuario@ip`.
2. [[Liberando Acesso Remoto do Usuário Root]] — `sshd`, `/etc/ssh/sshd_config` (`PermitRootLogin`), `systemctl status/restart sshd` e logs.

### Curso 4: Manipulando Arquivos no Linux
1. [[Terminal Linux - Apresentação]] — Prompt (`$` vs. `#`), Shell, case-sensitivity e comandos iniciais (`ip a`, `date`, `clear`).
2. [[Obtendo Ajuda no Linux]] — `--help`, `man`, `help`, `ls -lha`, `ls -R` e documentação oficial.
3. [[Criando Diretórios]] — `mkdir`, `cd`, `pwd`, caminhos absolutos/relativos e permissões em `/` vs. `~`.
4. [[Excluindo Arquivos e Diretórios]] — Nomes com espaços, `rmdir`, `rm`, `rm -rf` e curinga `*`.
5. [[Localizando Arquivos]] — Listagem por caminho e busca recursiva com `find -name`.
6. [[Filtrando a Exibição de Arquivos]] — Pipe (`| more`), `Tab`, curingas `*`, `?`, `[ ]` e negação `^`.
7. [[Trabalhando com Arquivos de Texto]] — `cat`, `vi` (`i`, `Esc`, `:wq`) e `nano` (`Ctrl+O`, `Ctrl+X`).
8. [[Histórico de Comandos]] — `history`, `grep`, `HISTTIMEFORMAT`, `.bashrc` e `.bash_history`.

### Curso 5: Gerenciando Usuários no Linux
1. [[Executando Tarefas Administrativas como Root]] — `sudo`, grupos `adm`/`sudo` e `/etc/sudoers`.
2. [[Logando como Usuário Root]] — `sudo passwd root`, `su`, boas práticas e bloqueio padrão remoto do `root`.
3. [[Criando e Excluindo Usuários]] — `useradd` (`-m`, `-c`, `-s`), `chsh`, `passwd` e `userdel -r`.
4. [[Editando Informações do Usuário]] — Expiração de conta (`-e`), `usermod`, `passwd -e` e análise de `/etc/passwd`.
5. [[Criando Novos Grupos]] — `groupadd`, `groupdel`, `usermod -G` e remoção pontual com `gpasswd -d`.
6. [[Adicionando Usuários a Grupos]] — Concessão de privilégios `adm` e `sudo` e atualização de sessão.
7. [[Conhecendo o Sistema de Permissões]] — Leitura de `rwx` (dono, grupo, outros) e alteração de posse com `chown`.
8. [[Alterando Permissões de Diretórios e Arquivos]] — Permissões numéricas (`4`, `2`, `1`) com `chmod` (`750`, `775`, `777`).
9. [[Entendendo Permissões de Execução para Scripts]] — Permissões padrão `644` vs. execução `744`, `chmod +x` e `chmod -x`.
10. [[Shell Script - Criando Usuários em Lote]] — Automação `.sh` com `#!/bin/bash`, `openssl passwd -crypt`, `passwd -e` e `chmod +x`.

---

## Módulo 03 — Fundamentos de Cibersegurança: Ameaças, Redes, Kali Linux e Anonimato *(4 cursos / 25 aulas)*

### Curso 1: Princípios da Cibersegurança
1. [[Introdução - Princípios da Cibersegurança]]
2. [[Cibersegurança - O que é]]
3. [[O que é Hacking]]
4. [[Principais Tipos de Ameaças]]
5. [[Boas Práticas em Cibersegurança]]
6. [[Blue Team vs Red Team]]

### Curso 2: Conceitos e Práticas de Sistemas Operacionais e Máquinas Virtuais
1. [[Introdução - Sistemas Operacionais e VMs]]
2. [[Conceitos Base sobre Sistemas Operacionais]]
3. [[Windows]]
4. [[SOs Baseados em Linux]]
5. [[Instalando o VirtualBox]]
6. [[Instalando o Windows XP no VirtualBox]]
7. [[Instalando o Windows 10 no VirtualBox]]
8. [[Instalando o Kali Linux no VirtualBox]]

### Curso 3: Fundamentos de Redes de Computadores
1. [[Introdução - Fundamentos de Redes]]
2. [[Conceitos de Redes de Computadores]]
3. [[Protocolos de Redes de Computadores]]
4. [[Endereços de IP]]
5. [[Privacidade com Proxy e VPN]]

### Curso 4: Introdução à Deep Web e Anonimato
1. [[Introdução - Deep Web e Anonimato]]
2. [[Dark Web ou Deep Web - O que é]]
3. [[Navegando na Deep Web com Tor Browser]]
4. [[Instalando o Tails Linux no VirtualBox]]
5. [[Navegação Anônima com VPN]]
6. [[Navegação Anônima com Proxy]]

---

## Módulo 04 — Segurança na AWS: IAM, GuardDuty, KMS e Responsabilidade Compartilhada *(5 atividades)*
- [[Módulo 04 - Segurança na AWS (Aguardando Aulas)]]

---

## Módulo 05 — Pentest e Hacking Ético: OSINT, Nmap, Engenharia Social e Força Bruta *(6 atividades)*
- [[Módulo 05 - Pentest e Hacking Ético (Aguardando Aulas)]]

---

## Módulo 06 — Exploração de Vulnerabilidades: Metasploit, Man in the Middle e Malware *(4 atividades)*
- [[Módulo 06 - Exploração de Vulnerabilidades (Aguardando Aulas)]]

---

## Módulo 07 — Projeto Final: Agente de IA que Encontra e Corrige Vulnerabilidades *(1 atividade)*
- [[Módulo 07 - Projeto Final (Aguardando Aulas)]]

---

## 08 - Revisão e Glossário
- [[Guia de Revisão - Comandos Linux Essenciais]] — Tabela consolidada de comandos, atalhos e arquivos de sistema.
- [[Checklist e Perguntas de Revisão]] — Lista de verificação de domínio prático e simulado rápido.
- [[Glossário Técnico]] — Definições de todos os termos técnicos abordados nas aulas.
