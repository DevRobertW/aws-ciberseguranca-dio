# Criando Novos Grupos

Tags: #linux #ciberseguranca #grupos #groupadd #groupdel #gpasswd #dio

## 1. Objetivo de aprendizagem
Aprender a criar e excluir grupos de usuários (`groupadd`, `groupdel`), criar usuários já vinculados a grupos (`useradd -G`), migrar ou atualizar grupos de usuários existentes com `usermod -G` e remover um usuário específico de um grupo usando `gpasswd -d`.

## 2. Resumo organizado por tópicos
- **Por que usar grupos:** facilita a administração de permissões (ex.: grupo `GRP_ADM` e grupo `GRP_VEN` para vendas); ao aplicar uma permissão a um grupo, todos os membros recebem essa permissão automaticamente.
- **Padronização e case-sensitivity:** se um grupo for criado em maiúsculas (`GRP_ADM`), deve ser referenciado exatamente assim nos comandos.
- **Criando e excluindo grupos:** `groupadd <grupo>` cria; `groupdel <grupo>` exclui (quando vazio).
- **Adicionando na criação do usuário:** `useradd ... -G GRP_ADM` vincula o novo usuário ao grupo especificado.
- **Cuidado importante com `usermod -G`:** `usermod -G <grupo> <usuario>` **substitui** os grupos secundários atuais pelo informado (removendo o usuário dos anteriores!). Para manter os grupos antigos e adicionar novos, deve-se listar todos eles separados por vírgula (`usermod -G adm,sudo,GRP_VEN mariana`).
- **Removendo usuário de apenas um grupo (`gpasswd -d`):** `gpasswd -d <usuario> <grupo>` remove o usuário somente daquele grupo, preservando os demais (ex.: remover `mariana` de `sudo` e `adm`, mantendo-a em `GRP_VEN`).

## 3. Explicação dos conceitos importantes
- **Substituição vs. Remoção pontual:** Um erro clássico de administração é rodar `usermod -G GRP_VEN mariana` achando que vai apenas acrescentar `GRP_VEN` — na prática, o comando sobrescreve os grupos secundários e retira `mariana` de `adm` e `sudo`. Para remover de um único grupo sem afetar os outros, usa-se `gpasswd -d`.
- **Organização por função:** Agrupar usuários por departamento (`GRP_ADM`, `GRP_VEN`) é a base para controle de acesso e princípio do menor privilégio.

## 4. Comandos, exemplos e procedimentos
```bash
# Criar e excluir grupos
groupadd GRP_ADM
groupadd GRP_VEN
groupadd GRP_TESTE
groupdel GRP_TESTE

# Verificar grupos e membros em /etc/group
cat /etc/group

# Criar usuário já vinculado a um grupo e com senha criptografada
useradd rodrigo -c "Rodrigo Silva" -m -s /bin/bash -p $(openssl passwd -crypt Senha123) -G GRP_ADM

# Mover usuário existente para um grupo (ATENÇÃO: substitui grupos secundários anteriores!)
usermod -G GRP_VEN joao

# Manter grupos anteriores e incluir novo grupo (listar todos separados por vírgula)
usermod -G adm,sudo,GRP_VEN mariana

# Remover usuário de apenas um grupo específico sem afetar os outros
gpasswd -d mariana sudo
gpasswd -d mariana adm
```

## 5. Termos técnicos e definições
- **`groupadd`:** Comando para criar um novo grupo no sistema. Veja [[Glossário Técnico]].
- **`groupdel`:** Comando para excluir um grupo existente. Veja [[Glossário Técnico]].
- **`gpasswd -d`:** Comando para remover um usuário específico de um grupo sem alterar seus outros grupos. Veja [[Glossário Técnico]].
- **`-G` (grupos suplementares):** Parâmetro de `useradd`/`usermod` que define os grupos secundários do usuário. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- `usermod -G <grupo> <usuario>` **sobrescreve** os grupos secundários atuais (sem `-a`).
- Para retirar um usuário de apenas um grupo (ex.: revogar acesso `sudo`), use `gpasswd -d <usuario> <grupo>`.
- Sempre confira o resultado em `cat /etc/group`.

## 7. Perguntas para revisão
1. Qual a vantagem de organizar usuários em grupos como `GRP_ADM` e `GRP_VEN`?
2. O que acontece com os grupos `adm` e `sudo` da usuária `mariana` se executarmos `usermod -G GRP_VEN mariana`?
3. Qual comando deve ser usado para remover `mariana` apenas do grupo `sudo`, mantendo-a em `adm` e `GRP_VEN`?
4. Como criar um usuário `carlos` já pertencente ao grupo `GRP_ADM`?

## 8. Exercícios práticos
1. Crie os grupos `GRP_TI` e `GRP_FIN` com `groupadd` e confira em `cat /etc/group`.
2. Crie um usuário `ana` já incluído no grupo `GRP_TI` usando `useradd -m -s /bin/bash -G GRP_TI ana`.
3. Adicione `ana` também ao grupo `GRP_FIN` sem removê-la de `GRP_TI` e depois remova-a apenas de `GRP_TI` usando `gpasswd -d`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Criando novos grupos.txt` (e vídeo `Criando novos grupos.mp4`).
- Nota anterior: [[Editando Informações do Usuário]] | Próxima nota: [[Adicionando Usuários a Grupos]].

## 10. Complemento
> [!NOTE] Conteúdo complementar (não veio diretamente da aula)
> **Flag `-aG` no `usermod`:** Em sistemas Linux modernos, para adicionar um usuário a um novo grupo **sem** precisar digitar novamente todos os grupos antigos, também é comum usar `usermod -aG <grupo> <usuario>` (onde `-a` significa *append* / acrescentar).
