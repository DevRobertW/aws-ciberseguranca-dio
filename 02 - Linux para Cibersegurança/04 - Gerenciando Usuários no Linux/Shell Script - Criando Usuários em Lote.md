# Shell Script - Criando Usuários em Lote

Tags: #linux #shell-script #automacao #useradd #openssl #chmod #dio

## 1. Objetivo de aprendizagem
Aprender a criar usuários já com senha criptografada em um único comando (`useradd -p $(openssl passwd -6 ...)`), automatizar a criação de múltiplos usuários com expiração de senha (`passwd -e`) em um **Shell Script** (`.sh`), conceder permissão de execução (`chmod +x`) e executá-lo (`./script.sh`).

## 2. Resumo organizado por tópicos
- **Problema do parâmetro `-p` no `useradd`:** se você passar texto simples (ex.: `-p Senha123`), o Linux interpreta como se já fosse um hash criptografado e o login falha. A senha precisa ser gerada já criptografada.
- **Gerando senha criptografada inline:** usa-se subcomando `$(openssl passwd -6 Senha123)` dentro do `useradd -p`.
- **Estrutura de um Shell Script (`.sh`):**
  - Deve iniciar com a linha *shebang*: `#!/bin/bash`.
  - Pode exibir mensagens de progresso na tela com `echo "..."`.
  - Executa em sequência os comandos `useradd` e `passwd <usuario> -e` (forçando o usuário a trocar a senha no primeiro acesso).
- **Permissão de execução (`chmod +x`):** arquivos criados por padrão não são executáveis; é preciso rodar `chmod +x criar_user.sh` (o nome muda de cor no `ls`).
- **Executando o script:** `./criar_user.sh` (o `./` indica execução a partir do diretório atual).
- **Reaproveitamento:** o mesmo script pode ser levado para outros servidores para provisionar o mesmo conjunto de usuários rapidamente.

## 3. Explicação dos conceitos importantes
- **Substituição de comando `$( ... )`:** O shell executa primeiro o que está dentro de `$(...)` (`openssl passwd -6 Senha123`) e insere o hash resultante como argumento do `-p` no `useradd`.
- **`#!/bin/bash`:** Indica ao sistema operacional qual interpretador (Bash) deve executar os comandos contidos no arquivo `.sh`.
- **Segurança no provisionamento em lote:** Combinar senha inicial padrão + `passwd <usuario> -e` garante que cada usuário criado em lote seja obrigado a definir sua própria senha pessoal no primeiro login.

## 4. Comandos, exemplos e procedimentos
```bash
# Criar um único usuário já com senha criptografada
useradd convidado1 -m -c "Convidado Especial" -s /bin/bash -p $(openssl passwd -6 Senha123)

# Criar diretório para scripts e abrir arquivo .sh
cd /
mkdir scripts
cd scripts
nano criar_user.sh
```

Conteúdo do script `criar_user.sh` apresentado na aula:
```bash
#!/bin/bash

echo "Criando usuários do sistema..."

useradd guest10 -c "Usuário Convidado" -s /bin/bash -m -p $(openssl passwd -6 Senha123)
passwd guest10 -e

useradd guest11 -c "Usuário Convidado" -s /bin/bash -m -p $(openssl passwd -6 Senha123)
passwd guest11 -e

useradd guest12 -c "Usuário Convidado" -s /bin/bash -m -p $(openssl passwd -6 Senha123)
passwd guest12 -e

useradd guest13 -c "Usuário Convidado" -s /bin/bash -m -p $(openssl passwd -6 Senha123)
passwd guest13 -e

echo "Finalizado!"
```

```bash
# Conceder permissão de execução ao script
chmod +x criar_user.sh

# Executar o script
./criar_user.sh

# Conferir os usuários criados em /etc/passwd
cat /etc/passwd
```

## 5. Termos técnicos e definições
- **Shell Script:** Arquivo de texto (`.sh`) contendo uma sequência de comandos Linux executados automaticamente pelo shell. Veja [[Glossário Técnico]].
- **`#!/bin/bash` (Shebang):** Primeira linha do script que define o Bash como interpretador. Veja [[Glossário Técnico]].
- **`openssl passwd -6`:** Comando usado na aula para gerar o hash criptografado de uma senha para o `useradd -p`. Veja [[Glossário Técnico]].
- **`chmod +x`:** Comando que adiciona permissão de execução a um arquivo. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Nunca passe senha em texto puro para `useradd -p`; use `$(openssl passwd -6 <senha>)`.
- Scripts Bash começam com `#!/bin/bash` e recebem permissão de execução com `chmod +x nome.sh`.
- Para executar um script no diretório atual, use `./nome.sh`.
- `passwd <usuario> -e` força a troca da senha inicial no primeiro login.

## 7. Perguntas para revisão
1. Por que passar `-p Senha123` diretamente no `useradd` impede o usuário de fazer login?
2. Para que serve a primeira linha `#!/bin/bash` em um arquivo `.sh`?
3. Qual comando concede permissão de execução para um script recém-criado e como executá-lo?
4. Por que o script da aula combina `useradd` com `passwd <usuario> -e`?

## 8. Exercícios práticos
1. Crie uma pasta `~/scripts` e um arquivo `lote_teste.sh` com `#!/bin/bash` que crie dois usuários (`lab1` e `lab2`) com `-m`, `-s /bin/bash`, senha criptografada via `openssl` e expiração com `passwd -e`.
2. Dê permissão de execução com `chmod +x lote_teste.sh` e execute-o como `root` (`sudo ./lote_teste.sh`).
3. Confira em `/etc/passwd` se `lab1` e `lab2` foram criados e teste o primeiro login com um deles para validar a troca obrigatória de senha.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Shell Script Criando usuários em lote.txt` (e vídeo `Shell Script Criando usuários em lote.mp4`).
- Nota anterior: [[Liberando Acesso Remoto do Usuário Root]] | Próxima nota: [[Guia de Revisão - Comandos Linux Essenciais]].

## 10. Complemento
> [!NOTE] Conteúdo complementar (não veio diretamente da aula)
> **`openssl passwd -6` (SHA-512):** Em versões mais recentes do OpenSSL e distribuições Linux modernas, o algoritmo clássico `-6` (DES, limitado a 8 caracteres) é considerado legado; em ambientes reais prefira `openssl passwd -6` (SHA-512), que funciona com a mesma sintaxe `$(openssl passwd -6 SenhaForte)`.
