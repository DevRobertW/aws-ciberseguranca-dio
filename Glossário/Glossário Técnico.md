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

## Módulo 03 — Cibersegurança, Redes e Anonimato
- **ABNT2:** Padrão brasileiro de layout de teclado.
- **Alocação Dinâmica (*Dynamically Allocated*):** Modo de disco virtual que cresce sob demanda até o limite configurado, sem ocupar o espaço total imediatamente.
- **Backup:** Cópia redundante de dados para recuperação após falhas, perdas ou ataques.
- **Black Box Testing / Recon:** Teste de invasão sem conhecimento prévio do alvo, iniciando pelo reconhecimento (*recon*).
- **Black Hat / White Hat / Grey Hat:** Classificação de hackers conforme legalidade e consentimento (malicioso/ilegal, ético autorizado por contrato, ou intermediário sem autorização prévia).
- **Broadcast:** Último endereço de uma sub-rede IPv4, usado para envio simultâneo a todos os hosts da rede.
- **Cibersegurança:** Conjunto de ações e técnicas voltadas à proteção de sistemas, redes, programas e dados contra ataques.
- **Cliente-Servidor / P2P (*Peer-to-Peer*):** Arquiteturas de rede centralizada (servidor atende clientes) vs. descentralizada (nós atuam como clientes e servidores simultaneamente).
- **Cracker:** Indivíduo que viola sistemas com intenção maliciosa ou criminosa.
- **CVE / CVSS:** Catálogo público de vulnerabilidades (*Common Vulnerabilities and Exposures*) e sistema de pontuação de gravidade de 0 a 10 (*Common Vulnerability Scoring System*).
- **Data Breach / Cryptojacking:** Vazamento de dados sensíveis; uso não autorizado do dispositivo da vítima para minerar criptomoedas.
- **Deep Web / Dark Web / Surface Web:** Camadas da internet segundo a indexação por buscadores (*Surface* = indexada; *Deep/Dark* = não indexada).
- **DHCP (*Dynamic Host Configuration Protocol*):** Protocolo que atribui endereços IPv4 automaticamente em uma rede.
- **Digital Forensics (Perícia Digital):** Análise de rastros e evidências após um incidente cibernético.
- **Disaster Recovery:** Estratégia para restabelecer sistemas e reduzir o tempo de parada (*downtime*) após um incidente.
- **DNS Leak Test:** Ferramenta web usada para conferir o IP público e servidores DNS expostos durante a navegação.
- **DoS (*Denial of Service*):** Ataque de negação de serviço que sobrecarrega um servidor até torná-lo indisponível.
- **Drivers / Task Scheduling:** Softwares que integram hardware ao SO; agendamento de tarefas no processador.
- **GRUB:** Gerenciador de inicialização (*bootloader*) usado pelo Linux no boot.
- **GUI (*Graphical User Interface*) / CLI:** Interface gráfica vs. interface de linha de comando.
- **Hacking / Ethical Hacking:** Exploração técnica de sistemas; quando realizada com contrato e consentimento para correção de falhas, chama-se *Ethical Hacking*.
- **Host:** Computador/sistema físico principal que hospeda máquinas virtuais.
- **Indexação:** Processo de catalogação de páginas web por motores de busca como Google e Bing.
- **ISP (*Internet Service Provider*):** Provedor de acesso à internet.
- **Kali Linux:** Distribuição Linux especializada em *pentest*, análise de redes e perícia digital.
- **LAN / MAN / WAN / SAN / VLAN:** Tipos de rede por alcance/função (local, metropolitana, longa distância, armazenamento, LAN virtual).
- **Manual Proxy Setup:** Configuração manual de IP e porta de proxy diretamente no sistema operacional.
- **Máscara de Rede / CIDR:** Valor que separa a porção de rede da porção de host em um endereço IP.
- **MFA (*Multi-Factor Authentication*):** Autenticação em múltiplas camadas (ex.: senha + código no celular).
- **Nmap / Wireshark / Metasploit / Aircrack-ng:** Ferramentas clássicas de segurança presentes no Kali Linux.
- **Nó / Link:** Equipamento conectado à rede e o meio de transmissão (cabo Ethernet ou Wi-Fi).
- **Nó de entrada / Nó de saída (*Tor Nodes*):** Pontos da rede Tor que encaminham o tráfego em camadas criptografadas.
- **Octeto:** Bloco de 8 bits (1 byte) que compõe cada parte de um endereço IPv4 (`0` a `255`).
- **Open Source:** Modelo de software com código-fonte aberto para modificação e redistribuição sem royalties.
- **Modelo OSI / TCP/IP:** Modelos de referência em camadas (7 camadas no OSI; 4 camadas no TCP/IP).
- **Patch:** Atualização corretiva lançada para corrigir falhas ou vulnerabilidades.
- **Pendrive bootável (*Live USB*):** Mídia USB preparada para iniciar um SO sem instalá-lo no disco interno.
- **Phishing:** Técnica de fraude (e-mail/mensagem) para enganar usuários e roubar credenciais.
- **Porta Lógica:** Número que identifica um protocolo/serviço específico (ex.: 80 HTTP, 443 HTTPS, 20/21 FTP).
- **Princípio do Privilégio Mínimo:** Conceder ao usuário apenas as permissões estritamente necessárias para sua função.
- **Protocolo de Rede:** Conjunto de normas que padroniza a comunicação entre dispositivos.
- **Proxy:** Servidor intermediário que executa requisições em nome do cliente, ocultando seu IP.
- **Ransomware:** Malware que criptografa arquivos da vítima e exige pagamento de resgate.
- **Red Team / Blue Team / Purple Team:** Equipes de segurança ofensiva, defensiva e integração colaborativa entre ambas.
- **Rede de Computadores:** Conjunto de dispositivos interconectados para troca de dados e recursos.
- **Rede Onion / Freenet / I2P:** Redes descentralizadas voltadas à privacidade fora da web indexada.
- **Shoulder Surfing:** Observação direta da tela/teclado de alguém para capturar senhas ou dados.
- **Sistema legado / Sistema Operacional (SO):** Software/SO antigo ainda mantido em operação sem suporte; software base entre usuário e hardware.
- **Tails Linux:** Distribuição Linux *live* voltada ao anonimato via Tor sem deixar rastros locais.
- **Topologia de Rede:** Forma de organização física/lógica dos nós (Barramento, Anel, Estrela, Malha).
- **Tor Browser:** Navegador *open source* baseado no Firefox para acessar a rede Tor.
- **Unix:** Sistema operacional criado em 1969, precursor histórico do Linux.
- **Virtualização:** Execução isolada de sistemas operacionais sobre outro sistema físico.
- **VPN (*Virtual Private Network*):** Rede privada virtual que cria um túnel criptografado para proteger o tráfego.
- **Windscribe:** Serviço/cliente de VPN utilizado na prática para mascarar IP e criptografar a navegação.
- **XSS / SQL Injection:** Ataques de injeção de código JavaScript ou comandos SQL em aplicações sem validação adequada.
