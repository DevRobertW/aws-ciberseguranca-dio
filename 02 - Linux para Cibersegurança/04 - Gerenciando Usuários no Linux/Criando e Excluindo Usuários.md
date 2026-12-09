# Criando e Excluindo Usuários

Tags: #linux #ciberseguranca #usuarios #useradd #userdel #chsh #dio

## 1. Objetivo de aprendizagem
Aprender a criar e excluir contas de usuários no Linux com `useradd` e `userdel`, configurar diretório pessoal (`-m`), comentário/nome completo (`-c`), shell padrão (`-s /bin/bash`), corrigir shell ausente com `chsh` e definir senhas com `passwd`.

## 2. Resumo organizado por tópicos
- **Tipos de usuários no Linux:**
  - **Servidor:** usuários administrativos (manutenção, instalação, configuração) ou usuários de serviço/consumo de recursos (acesso a arquivos, páginas).
  - **Desktop:** perfis individualizados de pessoas que compartilham o mesmo computador (cada um com sua pasta `Documentos`, `Imagens`, `Downloads`).
- **Boas práticas para nome de login:** não usar espaços em branco nem acentuação (ex.: `joao` ou `joao_silva`, nunca `João da Silva` como login).
- **`useradd` básico vs. completo:**
  - `useradd joao` cria o usuário sem senha, sem pasta `/home/joao` e sem shell Bash configurado.
  - Parâmetros essenciais: `-m` (cria `/home/<usuario>`), `-c "Nome Completo"` (comentário) e `-s /bin/bash` (define o shell padrão).
- **Corrigindo shell depois de criado (`chsh`):** se o usuário foi criado sem `-s /bin/bash`, o prompt aparece simples e sem cores; corrige-se com `chsh -s /bin/bash <usuario>`.
- **Definindo ou redefinindo senha (`passwd`):** `passwd joao` cadastra a senha inicial ou redefine uma senha esquecida.
- **Excluindo usuários (`userdel`):**
  - `userdel joao` remove o usuário, mas deixa a pasta `/home/joao` para trás.
  - `userdel -r joao` remove o usuário **e** seu diretório pessoal (e spool de e-mail, se existir). `-f` força a exclusão se necessário.
- **No Ubuntu Desktop:** o processo via terminal é idêntico (usando `sudo useradd ...` e `sudo passwd ...`), refletindo imediatamente na tela de login gráfica.

## 3. Explicação dos conceitos importantes
- **Por que especificar `-m` e `-s /bin/bash`:** Sem `-m`, o usuário não terá diretório pessoal em `/home`. Sem `-s /bin/bash`, ele cai em um shell básico (`/bin/sh`), sem prompt formatado, histórico completo ou cores padrão do Ubuntu.
- **Parâmetro `-p` do `useradd`:** O `-p` exige que a senha já seja passada **criptografada** (tema aprofundado na aula de Shell Script em lote).

## 4. Comandos, exemplos e procedimentos
```bash
# Consultar ajuda do useradd e userdel
useradd --help
userdel --help

# Criação completa recomendada (com pasta home, comentário e shell Bash)
useradd joao -m -c "João da Silva" -s /bin/bash

# Cadastrar ou redefinir senha do usuário
passwd joao

# Corrigir o shell de um usuário já criado (Change Shell)
chsh -s /bin/bash joao

# Excluir usuário removendo também sua pasta /home
userdel -r joao

# Forçar exclusão do usuário
userdel -rf joao

# Exemplo em ambiente Desktop com sudo
sudo useradd maria -m -c "Maria da Graça" -s /bin/bash
sudo passwd maria
```

## 5. Termos técnicos e definições
- **`useradd`:** Comando para criar novas contas de usuário no sistema. Veja [[Glossário Técnico]].
- **`userdel`:** Comando para excluir contas de usuário (com `-r` remove também o diretório home). Veja [[Glossário Técnico]].
- **`chsh`:** Comando (*change shell*) que altera o shell de login de um usuário. Veja [[Glossário Técnico]].
- **`/bin/bash`:** Caminho do interpretador de comandos Bash, padrão interativo no Ubuntu. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Nome de login não deve ter espaços nem acentos; use `-c "Nome Completo"` para o nome legível.
- Sempre use `-m` (criar home) e `-s /bin/bash` (definir shell) ao criar usuários interativos.
- Para apagar um usuário junto com seus arquivos em `/home`, use `userdel -r <usuario>`.
- Sem `passwd <usuario>`, o usuário criado ainda não consegue autenticar com senha.

## 7. Perguntas para revisão
1. O que acontece quando você executa apenas `useradd joao` sem nenhum parâmetro?
2. Para que servem os parâmetros `-m`, `-c` e `-s` no comando `useradd`?
3. Qual comando corrige o shell de um usuário que já foi criado sem `-s /bin/bash`?
4. Qual a diferença entre `userdel joao` e `userdel -r joao`?

## 8. Exercícios práticos
1. Como `root` (ou com `sudo`), crie um usuário `teste1` com `-m`, `-c "Usuário de Teste"` e `-s /bin/bash`.
2. Defina uma senha para `teste1` com `passwd teste1` e teste alternar para ele com `su teste1`.
3. Saia da sessão de `teste1` (`exit`) e exclua o usuário junto com sua pasta pessoal usando `userdel -r teste1`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Criando e excluindo usuários.txt` (e vídeo `Criando e excluindo usuários.mp4`).
- Nota anterior: [[Logando como Usuário Root]] | Próxima nota: [[Editando Informações do Usuário]].
