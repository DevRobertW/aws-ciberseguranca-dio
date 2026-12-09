# Conhecendo o Sistema de Permissões

Tags: #linux #ciberseguranca #permissoes #chown #ls #dio

## 1. Objetivo de aprendizagem
Compreender como as permissões de arquivos e diretórios são representadas no Linux (`ls -l`), identificar os três blocos de acesso (dono, grupo e outros), entender o significado de `r`, `w` e `x` e aprender a alterar o proprietário e o grupo de diretórios/arquivos com `chown`.

## 2. Resumo organizado por tópicos
- **Lendo a coluna de permissões (`ls -l`):**
  - 1º caractere: `d` = diretório; `-` = arquivo comum.
  - 9 caracteres seguintes divididos em **3 blocos de 3 letras**:
    1. **Dono** (proprietário do arquivo/diretório)
    2. **Grupo** (usuários pertencentes ao grupo associado)
    3. **Outros** (todos os demais usuários do sistema)
- **Significado das letras:**
  - `r` (*read*): leitura (ver conteúdo do arquivo ou listar o diretório).
  - `w` (*write*): gravação/escrita (alterar, criar, renomear ou excluir).
  - `x` (*execute*): execução de arquivos/scripts ou **abertura/entrada** em diretórios (`cd`).
- **Exceção do superusuário (`root`):** as restrições de permissão não bloqueiam o `root`, que pode ler, gravar e apagar em qualquer diretório do sistema (por isso sua senha deve ser complexa).
- **Alterando dono e grupo (`chown`):** *change owner* permite definir simultaneamente o novo proprietário e o novo grupo com `chown <usuario>:<grupo> <diretorio_ou_arquivo>` (exige `root` ou `sudo`).

## 3. Explicação dos conceitos importantes
- **Arquivos `.txt` vs. Diretórios quanto ao `x`:** Um arquivo de texto comum não recebe `x` por padrão porque não é um programa ou script executável. Já em diretórios, a permissão `x` é necessária para poder entrar neles (`cd`).
- **Isolamento por blocos:** Se um usuário não é o dono e não faz parte do grupo do diretório, ele cai no 3º bloco (*outros*). Por exemplo, se *outros* tiver apenas `r` e `x`, `mariana` consegue entrar na pasta de `denilson` e ler com `cat`, mas recebe *permissão negada* ao tentar salvar alterações com `nano` ou criar arquivos com `touch`.
- **Planejamento com `chown`:** Ao criar pastas compartilhadas na raiz (como `/adm` e `/vendas`), o `root` nasce como dono e grupo. Usando `chown debora:GRP_ADM /adm`, transfere-se a posse para a responsável e para o grupo correspondente.

## 4. Comandos, exemplos e procedimentos
```bash
# Listar permissões, dono e grupo
ls -l

# Criar diretórios compartilhados na raiz como root
cd /
mkdir adm
mkdir vem

# Consultar membros dos grupos antes de atribuir posse
cat /etc/group

# Alterar dono e grupo de um diretório (chown usuario:grupo alvo)
chown debora:GRP_ADM adm
chown mariana:GRP_VEN vem

# Conferir a alteração
ls -l
```

## 5. Termos técnicos e definições
- **Permissões `rwx`:** Conjunto de leitura (*read*), gravação (*write*) e execução/abertura (*execute*). Veja [[Glossário Técnico]].
- **Blocos de permissão (Dono / Grupo / Outros):** Os três grupos de 3 caracteres exibidos após o tipo de objeto no `ls -l`. Veja [[Glossário Técnico]].
- **`chown`:** (*Change Owner*) Comando que altera o usuário proprietário e/ou o grupo de um arquivo ou diretório. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- `ls -l`: 1º caractere = tipo (`d` ou `-`); blocos seguintes = **Dono (3)**, **Grupo (3)**, **Outros (3)**.
- `r` = leitura, `w` = gravação, `x` = execução (ou entrada no diretório).
- Sintaxe do `chown`: `chown usuario:grupo caminho`.
- As permissões não restringem o `root`.

## 7. Perguntas para revisão
1. O que representam os três blocos de três caracteres na saída de `ls -l` (ex.: `rwxr-xr-x`)?
2. Qual a diferença do significado de `x` para um arquivo comum e para um diretório?
3. Por que o usuário `root` consegue criar ou editar arquivos dentro da pasta pessoal de outro usuário mesmo sem ser o dono?
4. Para que serve o comando `chown mariana:GRP_VEN /vem`?

## 8. Exercícios práticos
1. Execute `ls -l /home` e identifique o tipo, as permissões de dono, grupo e outros de cada diretório.
2. Como `root` (ou com `sudo`), crie `/teste_perm` e altere o dono para o seu usuário comum e o grupo para um grupo existente usando `chown`.
3. Teste acessar um arquivo de outro usuário que tenha apenas `r--` para *outros* usando `cat` e tente modificá-lo com `nano` para observar o bloqueio de gravação.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Conhecendo o sistema de permissões.txt` (e vídeo `Conhecendo o sistema de permissões.mp4`).
- Nota anterior: [[Adicionando Usuários a Grupos]] | Próxima nota: [[Alterando Permissões de Diretórios e Arquivos]].
