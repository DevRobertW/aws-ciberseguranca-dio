# Adicionando Usuários a Grupos

Tags: #linux #ciberseguranca #grupos #sudo #adm #usermod #dio

## 1. Objetivo de aprendizagem
Compreender como os grupos controlam privilégios administrativos (`adm` e `sudo`), verificar a negação de privilégios para usuários comuns e conceder acesso administrativo adicionando um usuário existente a esses grupos com `usermod -G`.

## 2. Resumo organizado por tópicos
- **Grupo pessoal automático:** ao criar um usuário (ex.: `mariana`), o Linux cria automaticamente um grupo com o mesmo nome (`mariana`).
- **Usuário comum sem privilégios administrativos:** ao logar via SSH como `mariana` e tentar `sudo mkdir /mariana`, o sistema informa que ela não está no arquivo `sudoers`, pois não pertence aos grupos `adm` e `sudo`.
- **Concedendo privilégios via grupos (`usermod -G`):** como `root`, executa-se `usermod -G adm,sudo mariana` para adicioná-la aos dois grupos administrativos.
- **Atualização da sessão:** após adicionar o usuário aos grupos, a sessão SSH aberta anteriormente ainda não reconhece os novos grupos; é necessário fazer logoff (`exit`) e logar novamente para que os privilégios entrem em vigor.
- **Verificação:** após relogar, `sudo mkdir /mariana` passa a funcionar normalmente (solicitando a senha da própria usuária).

## 3. Explicação dos conceitos importantes
- **Controle de acesso baseado em grupos:** Em vez de liberar comandos manualmente para cada pessoa em `/etc/sudoers`, basta incluir o usuário nos grupos `adm` e `sudo`.
- **Diferença entre usuário administrativo e `root`:** Mesmo após entrar em `adm` e `sudo`, `mariana` não se torna `root` — ela continua sendo um usuário comum que precisa invocar `sudo` para tarefas administrativas, mantendo rastreabilidade e segurança.
- **Refresh de sessão:** Permissões de grupo são carregadas no momento do login; sessões já abertas precisam ser encerradas (`exit`) e reabertas.

## 4. Comandos, exemplos e procedimentos
```bash
# Como root: criar usuário já com comentário, home, shell e senha criptografada
useradd mariana -c "Mariana dos Anjos" -m -s /bin/bash -p $(openssl passwd -crypt Senha123)

# Conferir grupos existentes no sistema
cat /etc/group

# Na sessão da usuária mariana (antes de adicionar aos grupos):
sudo mkdir /mariana
# Resultado: mariana is not in the sudoers file.

# Como root: adicionar mariana aos grupos adm e sudo
usermod -G adm,sudo mariana

# Conferir novamente em /etc/group
cat /etc/group

# Na sessão da usuária mariana: sair e entrar novamente para atualizar os grupos
exit
# (Fazer novo login via SSH como mariana)
sudo mkdir /mariana
ls -l /
```

## 5. Termos técnicos e definições
- **Grupo `adm` / `sudo`:** Grupos padrão do Ubuntu que concedem privilégios administrativos via `sudo`. Veja [[Glossário Técnico]].
- **Grupo pessoal:** Grupo criado automaticamente com o mesmo nome do usuário no momento do `useradd`. Veja [[Glossário Técnico]].
- **Logoff (`exit`):** Encerramento da sessão atual do usuário no terminal/SSH. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Todo usuário criado ganha um grupo pessoal com seu próprio nome.
- Usuários novos não têm acesso ao `sudo` até serem incluídos em grupos administrativos (como `adm` e `sudo`).
- Alterações de grupo só passam a valer na **próxima sessão de login** (`exit` + novo login).
- Um usuário no grupo `sudo` ainda precisa digitar `sudo` antes dos comandos administrativos.

## 7. Perguntas para revisão
1. O que acontece quando um usuário recém-criado (fora de `adm` e `sudo`) tenta executar `sudo mkdir /teste`?
2. Qual comando adiciona um usuário já existente aos grupos `adm` e `sudo` simultaneamente?
3. Por que o usuário precisa sair (`exit`) e logar novamente após ser adicionado ao grupo `sudo`?
4. Um usuário membro do grupo `sudo` deixa de precisar do comando `sudo` para criar pastas na raiz `/`?

## 8. Exercícios práticos
1. Crie um usuário comum `lucas` e abra uma sessão com ele (`su lucas` ou via SSH). Tente rodar `sudo ls /root` e observe a mensagem de erro.
2. Como `root`, adicione `lucas` aos grupos `adm` e `sudo`.
3. Encerre a sessão de `lucas`, faça login novamente e teste `sudo ls /root` para confirmar que o privilégio foi aplicado.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Adicionando usuários a grupos.txt` (e vídeo `Adicionando usuários a grupos.mp4`).
- Nota anterior: [[Criando Novos Grupos]] | Próxima nota: [[Acesso Remoto via Linux (SSH)]].
