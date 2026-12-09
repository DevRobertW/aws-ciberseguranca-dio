# Glossário Técnico

Tags: #glossario #linux #ciberseguranca #dio

Definições dos termos técnicos utilizados ao longo das aulas do bootcamp.

## A – C
- **Ambiente de produção:** Ambiente real em operação atendendo usuários ou serviços, onde práticas rígidas de segurança (senhas fortes, bloqueio de `root` remoto) são obrigatórias.
- **`/bin/bash`:** Caminho do interpretador de comandos Bash, padrão interativo para usuários no Ubuntu.
- **`cat`:** Comando utilizado para exibir o conteúdo de arquivos de texto diretamente no terminal.
- **`chmod` / `chmod +x` / `chmod -x`:** (*Change Mode*) Comando que altera permissões de acesso usando valores numéricos (`4`=leitura, `2`=gravação, `1`=execução) ou símbolos (`+x` adiciona execução, `-x` remove execução).
- **`chown`:** (*Change Owner*) Comando que altera o usuário proprietário e/ou o grupo de um arquivo ou diretório (ex.: `chown usuario:grupo alvo`).
- **Blocos de permissão (Dono / Grupo / Outros):** Os três grupos de 3 caracteres (`rwx`) exibidos no `ls -l` que definem permissões para o proprietário, o grupo e os demais usuários.
- **`chsh`:** (*Change Shell*) Comando que altera o shell de login de um usuário já existente.
- **Curingas (`*`, `?`, `[ ]`, `^`):** Caracteres especiais usados em filtros: `*` representa qualquer sequência de caracteres; `?` representa exatamente um caractere; `[ ]` define intervalos/listas; `^` dentro de colchetes nega os itens.

## D – G
- **Diretório:** Estrutura lógica equivalente a uma pasta no sistema de arquivos Linux.
- **Diretório Home (`~` ou `/home/usuario`):** Pasta pessoal de cada usuário onde ele possui permissão de escrita.
- **Diretório Raiz (`/`):** O nível inicial mais alto da árvore de diretórios do Linux.
- **Distribuição Linux (Distro):** Sistema operacional construído sobre o kernel Linux com ferramentas e pacotes próprios (neste curso, o Ubuntu).
- **`/etc/group`:** Arquivo de texto que armazena os grupos do sistema e seus respectivos membros.
- **`/etc/passwd`:** Arquivo de texto que registra as contas de usuários do sistema (login, UID, GID, comentário, diretório home e shell).
- **`/etc/ssh/sshd_config`:** Arquivo principal de configuração do servidor OpenSSH (`sshd`).
- **`/etc/sudoers`:** Arquivo de configuração que define quais usuários e grupos podem executar comandos via `sudo`.
- **`find`:** Comando para buscar arquivos e diretórios recursivamente na árvore de diretórios (ex.: `find -name "arq*"`).
- **GID:** (*Group ID*) Identificador numérico único de um grupo no Linux.
- **`gpasswd -d`:** Comando utilizado para remover um usuário específico de um grupo sem afetar os demais grupos dele.
- **`grep`:** Comando para filtrar linhas de texto que correspondam a um padrão (muito usado com `|` após `history` ou `cat`).
- **`groupadd` / `groupdel`:** Comandos para criar e excluir grupos no sistema.
- **Grupo pessoal:** Grupo criado automaticamente com o mesmo nome do usuário durante o `useradd`.

## H – N
- **`history`:** Comando interno do Bash que lista e gerencia os últimos comandos executados pelo usuário (gravados em `~/.bash_history`).
- **ISO:** Arquivo de imagem de disco utilizado para instalar um sistema operacional (como em máquinas virtuais no VirtualBox).
- **Kernel:** Núcleo do sistema operacional responsável pela comunicação direta com o hardware.
- **Link simbólico (`l`):** Tipo de arquivo exibido com `l` no `ls -l` que aponta/redireciona para outro arquivo ou diretório.
- **`mkdir`:** (*Make Directory*) Comando para criar novos diretórios.
- **`more`:** Utilitário de paginação usado com pipe (`ls | more`) para ler saídas longas gradualmente no terminal.
- **`nano`:** Editor de texto em terminal com atalhos visíveis no rodapé (`Ctrl+O` para salvar, `Ctrl+X` para sair).

## O – R
- **Notação numérica (octal):** Soma dos pesos `4` (`r`), `2` (`w`) e `1` (`x`) para cada bloco (Dono, Grupo, Outros) no `chmod` (ex.: `750`, `744`).
- **`openssl passwd -crypt`:** Comando utilizado na aula para gerar o hash criptografado de uma senha ao usar `useradd -p`.
- **Permissão `777`:** Concede leitura, gravação e execução irrestritas para dono, grupo e outros.
- **Permissão de execução (`x`) / `rwx`:** Conjunto de leitura (`r`), gravação (`w`) e execução/abertura de diretório (`x`).
- **`passwd`:** Comando para definir ou alterar senhas de usuários; com `-e`, força a troca de senha no próximo login.
- **`PermitRootLogin`:** Diretiva do `/etc/ssh/sshd_config` que controla se o usuário `root` pode se conectar via SSH.
- **Pipe (`|`):** Operador que conecta a saída padrão de um comando à entrada de outro comando.
- **Prompt:** Linha do terminal que exibe usuário, máquina, diretório atual e símbolo de privilégio (`$` ou `#`).
- **PuTTY:** Cliente SSH gráfico popular no Windows para acessar servidores Linux remotamente.
- **`rm` / `rmdir`:** `rmdir` remove apenas diretórios vazios; `rm` remove arquivos e, com `-rf`, remove diretórios e todo seu conteúdo recursivamente.
- **Root:** Superusuário com controle total sobre o sistema operacional (identificado por `#` no prompt).

## S – Z
- **Shebang (`#!/bin/bash`):** Primeira linha de um Shell Script que indica qual interpretador executará o arquivo.
- **Shell:** Programa que interpreta os comandos do terminal e faz a intermediação com o kernel.
- **Shell Script:** Arquivo `.sh` com sequência automatizada de comandos Linux.
- **SSH (`ssh` / `sshd`):** (*Secure Shell*) Protocolo e serviço (`sshd`) de acesso remoto criptografado via linha de comando.
- **`su`:** (*Substitute User*) Comando para alternar para o usuário `root` ou para outro usuário no terminal.
- **`sudo`:** (*Superuser Do*) Comando que permite a usuários autorizados executar ações administrativas com sua própria senha.
- **`systemctl`:** Utilitário para consultar status/logs (`status`) e controlar serviços do sistema (`restart`).
- **Terminal:** Interface de linha de comando utilizada para interagir com o sistema operacional.
- **Ubuntu Desktop / Server:** Edições do Ubuntu: Desktop possui interface gráfica (GNOME) para usuário final; Server foca linha de comando e serviços/nuvem.
- **UID:** (*User ID*) Identificador numérico único de cada usuário (usuários comuns iniciam em `1000` no Ubuntu).
- **`useradd` / `userdel` / `usermod`:** Comandos para criar, excluir e modificar contas de usuários no Linux.
- **Variável de ambiente:** Parâmetro global/de sessão do sistema ou shell (ex.: `HISTTIMEFORMAT`), configurado com `export`.
- **`vi`:** Editor de texto tradicional do Linux com modo de navegação (`Esc`), modo de inserção (`i`) e comandos (`:wq`).
- **VirtualBox:** Software de virtualização usado para criar e executar máquinas virtuais localmente.
