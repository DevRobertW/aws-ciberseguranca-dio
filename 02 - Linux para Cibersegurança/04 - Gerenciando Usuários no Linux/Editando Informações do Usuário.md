# Editando Informações do Usuário

Tags: #linux #ciberseguranca #usermod #passwd #expiracao #etc-passwd #dio

## 1. Objetivo de aprendizagem
Aprender a configurar data de expiração de contas temporárias (`useradd -e`), alterar propriedades de usuários existentes com `usermod`, forçar troca de senha no próximo login (`passwd -e`) e consultar os usuários cadastrados no arquivo `/etc/passwd`.

## 2. Resumo organizado por tópicos
- **Conta com data de expiração (`useradd -e`):** ideal para acessos temporários (ex.: um usuário `guest` que só pode acessar o servidor até uma data específica no formato `AAAA-MM-DD`, como `2022-06-26`).
- **Alterando usuário existente (`usermod`):** evita ter que apagar e recriar a conta; permite atualizar shell (`-s /bin/bash`), comentário (`-c`), expiração (`-e`), etc.
- **Forçando troca de senha no próximo login (`passwd -e`):** expira a senha imediatamente para que o sistema obrigue o usuário a definir sua própria senha no próximo acesso SSH/login (*Current password* -> *New password*).
- **Consultando usuários em `/etc/passwd`:** `cat /etc/passwd` lista todos os usuários do sistema (humanos e de sistema/serviços) com 7 campos separados por `:`:
  1. Nome de login (ex.: `guest`)
  2. Marcador de senha (`x`)
  3. UID (ID do usuário; usuários comuns iniciam em `1000`, ex.: `1000`, `1001`, `1002`)
  4. GID (ID do grupo principal do usuário)
  5. Comentário / nome completo (definido com `-c`)
  6. Diretório pessoal (`/home/<usuario>`)
  7. Shell padrão (`/bin/bash`, ou shells sem login para contas de serviço/sistema)
- **Boa prática de edição:** **não editar `/etc/passwd` manualmente** no editor de texto; usar sempre `usermod`.

## 3. Explicação dos conceitos importantes
- **Controle de acesso temporário (Segurança):** Definir expiração com `-e` evita que contas de convidados, terceiros ou temporários permaneçam ativas indefinidamente após o término de um projeto.
- **Forçar troca de senha (`passwd -e`):** O administrador define uma senha inicial provisória e força o usuário a alterá-la no primeiro acesso, garantindo que nem o administrador conheça a senha final do usuário.
- **Contas de sistema em `/etc/passwd`:** A maioria das linhas em `/etc/passwd` pertence a serviços/programas do sistema que não fazem login interativo.

## 4. Comandos, exemplos e procedimentos
```bash
# Criar usuário temporário com data de expiração (AAAA-MM-DD)
useradd guest -c "Convidado" -m -e 2022-06-26
passwd guest

# Alterar o shell ou comentário de um usuário já existente com usermod
usermod guest -s /bin/bash
usermod guest -c "Convidado Especial"

# Forçar o usuário a trocar a senha no próximo login
passwd guest -e

# Consultar todos os usuários cadastrados no sistema
cat /etc/passwd
```

## 5. Termos técnicos e definições
- **`usermod`:** Comando (*user modify*) utilizado para alterar configurações de uma conta de usuário existente. Veja [[Glossário Técnico]].
- **`passwd -e`:** Opção que expira imediatamente a senha do usuário, exigindo alteração no próximo logon. Veja [[Glossário Técnico]].
- **`/etc/passwd`:** Arquivo de texto que registra as contas de usuários do sistema e seus atributos (UID, GID, home, shell). Veja [[Glossário Técnico]].
- **UID / GID:** Identificadores numéricos únicos de usuário e de grupo principal no Linux. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Use `useradd -e AAAA-MM-DD` para definir expiração automática da conta.
- Use `passwd <usuario> -e` para obrigar a troca de senha no próximo login.
- Nunca edite `/etc/passwd` na mão; use `usermod` para alterações e `cat /etc/passwd` apenas para consulta.
- Ao criar um usuário, o Linux cria automaticamente um grupo pessoal com o mesmo nome dele.

## 7. Perguntas para revisão
1. Como criar um usuário `temporario` cujo acesso expire automaticamente em uma data específica?
2. Qual comando permite adicionar o shell `/bin/bash` a um usuário que já foi criado sem ele, sem precisar excluí-lo?
3. O que acontece quando o usuário tenta fazer login após o administrador executar `passwd <usuario> -e`?
4. Quais informações podem ser observadas ao executar `cat /etc/passwd`?

## 8. Exercícios práticos
1. Crie um usuário `visitante` com pasta home (`-m`), comentário `"Visitante"` (`-c`) e sem especificar `-s /bin/bash`.
2. Corrija o shell de `visitante` usando `usermod -s /bin/bash visitante` e altere o comentário para `"Visitante Temporário"`.
3. Execute `passwd visitante -e` e verifique o comportamento no próximo login; em seguida, inspecione a linha do usuário em `cat /etc/passwd`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Editando informações do usuário.txt` (e vídeo `Editando informações do usuário.mp4`).
- Nota anterior: [[Criando e Excluindo Usuários]] | Próxima nota: [[Criando Novos Grupos]].
