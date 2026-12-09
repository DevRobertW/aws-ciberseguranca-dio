# Guia de Revisão - Comandos Linux Essenciais

Tags: #linux #revisao #cheatsheet #comandos #dio

Guia rápido consolidando todos os comandos, arquivos de sistema e atalhos ensinados nas aulas até o momento.

## 1. Navegação, Diretórios e Arquivos
| Comando | Função | Aula de Referência |
|---|---|---|
| `pwd` | Exibe o caminho completo do diretório atual | [[Criando Diretórios]] |
| `ls` / `ls -lha` | Lista arquivos (`-l` lista longa, `-h` tamanho legível, `-a` ocultos) | [[Obtendo Ajuda no Linux]] |
| `ls -R /caminho` | Lista diretórios e subdiretórios recursivamente | [[Obtendo Ajuda no Linux]] |
| `ls \| more` | Pagina a listagem quando não há barra de rolagem | [[Filtrando a Exibição de Arquivos]] |
| `cd <dir>` / `cd ..` / `cd ~` / `cd /` | Navega para diretório, pai, home ou raiz | [[Criando Diretórios]] |
| `mkdir <dir>` / `mkdir 'nome com espaco'` | Cria diretórios | [[Criando Diretórios]], [[Excluindo Arquivos e Diretórios]] |
| `rmdir <dir>` | Remove apenas diretórios vazios | [[Excluindo Arquivos e Diretórios]] |
| `touch <arquivo>` | Cria arquivo vazio | [[Criando Diretórios]], [[Filtrando a Exibição de Arquivos]] |
| `rm <arq>` / `rm -rf <dir>` | Remove arquivos ou diretórios com conteúdo recursivamente | [[Excluindo Arquivos e Diretórios]] |
| `find -name "padrao*"` | Busca arquivos recursivamente pelo nome | [[Localizando Arquivos]] |

## 2. Ajuda, Texto e Histórico
| Comando / Atalho | Função | Aula de Referência |
|---|---|---|
| `<cmd> --help` / `man <cmd>` / `help <cmd>` | Consulta ajuda e manuais do sistema | [[Obtendo Ajuda no Linux]] |
| `cat <arquivo>` | Exibe conteúdo de arquivo de texto no terminal | [[Trabalhando com Arquivos de Texto]] |
| `nano <arquivo>` | Editor de texto simples (`Ctrl+O` salva, `Ctrl+X` sai) | [[Trabalhando com Arquivos de Texto]] |
| `vi <arquivo>` | Editor tradicional (`i` edita, `Esc` sai do modo, `:wq` salva e sai) | [[Trabalhando com Arquivos de Texto]] |
| `clear` / `Ctrl + L` | Limpa a tela do terminal | [[Terminal Linux - Apresentação]] |
| `history` / `history -c` / `history -w` | Exibe, limpa ou grava histórico de comandos | [[Histórico de Comandos]] |
| `history \| grep "termo"` | Filtra comandos no histórico | [[Histórico de Comandos]] |
| `export HISTTIMEFORMAT="%c "` | Exibe data e hora no `history` | [[Histórico de Comandos]] |
| `set +o history` / `set -o history` | Desativa / reativa gravação temporária no histórico | [[Histórico de Comandos]] |

## 3. Usuários, Grupos, Privilégios e SSH
| Comando / Arquivo | Função | Aula de Referência |
|---|---|---|
| `sudo <comando>` | Executa comando com privilégios de administrador | [[Executando Tarefas Administrativas como Root]] |
| `sudo passwd root` | Define senha para o usuário `root` no Ubuntu | [[Logando como Usuário Root]] |
| `su` / `su <usuario>` | Alterna para `root` (`#`) ou outro usuário | [[Logando como Usuário Root]] |
| `useradd -m -c "Nome" -s /bin/bash <user>` | Cria usuário com home, comentário e shell Bash | [[Criando e Excluindo Usuários]] |
| `userdel -r <user>` | Remove usuário e seu diretório `/home` | [[Criando e Excluindo Usuários]] |
| `chsh -s /bin/bash <user>` | Altera o shell de login de um usuário | [[Criando e Excluindo Usuários]] |
| `usermod` (`-s`, `-c`, `-G`) | Modifica usuário existente ou seus grupos | [[Editando Informações do Usuário]], [[Criando Novos Grupos]] |
| `passwd <user>` / `passwd <user> -e` | Define senha ou força troca no próximo login | [[Editando Informações do Usuário]] |
| `groupadd` / `groupdel` | Cria ou exclui grupos | [[Criando Novos Grupos]] |
| `gpasswd -d <user> <grupo>` | Remove usuário de um grupo específico | [[Criando Novos Grupos]] |
| `ssh usuario@ip` | Acessa servidor Linux remotamente via terminal | [[Acesso Remoto via Linux (SSH)]] |
| `systemctl status sshd` / `restart sshd` | Verifica status/logs e reinicia o serviço SSH | [[Liberando Acesso Remoto do Usuário Root]] |
| `chown usuario:grupo <alvo>` | Altera dono e grupo de arquivo ou diretório | [[Conhecendo o Sistema de Permissões]] |
| `chmod 750 <alvo>` / `chmod +x <script>` | Altera permissões (`r=4`, `w=2`, `x=1`) ou execução | [[Alterando Permissões de Diretórios e Arquivos]], [[Entendendo Permissões de Execução para Scripts]] |
| `chmod +x script.sh` / `./script.sh` | Torna um Shell Script executável e o executa | [[Shell Script - Criando Usuários em Lote]] |

## 4. Arquivos de Configuração e Auditoria Importantes
- `/etc/passwd` — Lista de contas de usuários do sistema ([[Editando Informações do Usuário]]).
- `/etc/group` — Lista de grupos e seus membros ([[Executando Tarefas Administrativas como Root]], [[Criando Novos Grupos]]).
- `/etc/sudoers` — Regras de permissão do `sudo` ([[Executando Tarefas Administrativas como Root]]).
- `/etc/ssh/sshd_config` — Configuração do servidor SSH, incluindo `PermitRootLogin` ([[Liberando Acesso Remoto do Usuário Root]]).
- `~/.bashrc` e `~/.bash_history` — Configurações de histórico (`HISTSIZE`, `HISTFILESIZE`) e histórico salvo do usuário ([[Histórico de Comandos]]).
