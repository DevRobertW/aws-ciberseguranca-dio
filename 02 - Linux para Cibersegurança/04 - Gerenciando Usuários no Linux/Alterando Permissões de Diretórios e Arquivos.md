# Alterando Permissões de Diretórios e Arquivos

Tags: #linux #ciberseguranca #permissoes #chmod #chown #dio

## 1. Objetivo de aprendizagem
Aprender a modificar permissões de diretórios e arquivos utilizando o comando `chmod` no modo numérico (octal: `4`, `2`, `1`, `0`), aplicando o princípio do menor privilégio para donos, grupos e outros usuários.

## 2. Resumo organizado por tópicos
- **Comando `chmod` (modo numérico):** atribui permissões somando valores para cada bloco (Dono, Grupo, Outros):
  - **Leitura (`r`)** = `4`
  - **Gravação (`w`)** = `2`
  - **Execução (`x`)** = `1`
  - **Nenhuma permissão (`-`)** = `0`
- **Combinações comuns:**
  - `7` (`4 + 2 + 1`): leitura, gravação e execução (permissão total).
  - `6` (`4 + 2`): leitura e gravação.
  - `5` (`4 + 1`): leitura e execução.
  - `3` (`2 + 1`): gravação e execução.
  - `0`: nenhuma permissão.
- **Exemplos práticos da aula:**
  - `chmod 750 adm`: dona (`debora`) com acesso total (`7`), grupo `GRP_ADM` com leitura e execução (`5`), outros sem nenhum acesso (`0` — nem conseguem abrir a pasta).
  - `chmod 775 vem`: dona (`mariana`) e grupo `GRP_VEN` com acesso total (`7`), outros apenas com leitura e execução (`5`).
  - `chmod 750 textoADM.txt` (com `chown root:GRP_ADM textoADM.txt`): permissão granular em arquivo específico dentro da pasta.
  - `chmod 777 publica`: permissão total para dono, grupo e outros (pasta pública compartilhada; muda a cor de destaque no `ls -l`, semelhante ao `/tmp`).

## 3. Explicação dos conceitos importantes
- **Ordem dos 3 dígitos no `chmod`:** O 1º dígito sempre define o **Dono**, o 2º define o **Grupo** e o 3º define **Outros**.
- **Controle granular (diretório vs. arquivo):** Mesmo que um membro do grupo tenha acesso a um diretório, um arquivo específico dentro dele pode ter dono `root` e permissão `750`, impedindo que membros do grupo alterem ou excluam aquele arquivo específico.
- **Cuidado com `chmod 777`:** Libera leitura, escrita e exclusão para **qualquer** usuário do sistema; deve ser usado apenas quando uma pasta realmente precisa ser pública para todos.

## 4. Comandos, exemplos e procedimentos
```bash
# Dono = total (7), Grupo = leitura+execução (5), Outros = nada (0)
chmod 750 adm
ls -l

# Dono = total (7), Grupo = total (7), Outros = leitura+execução (5)
chmod 775 vem

# Permissão específica em um arquivo: grupo GRP_ADM pode apenas ler/executar (5)
chown root:GRP_ADM textoADM.txt
chmod 750 textoADM.txt

# Criar pasta pública com permissão total para todos (777)
mkdir publica
chmod 777 publica
ls -l
```

## 5. Termos técnicos e definições
- **`chmod`:** (*Change Mode*) Comando utilizado para alterar as permissões de acesso de arquivos e diretórios. Veja [[Glossário Técnico]].
- **Notação numérica (octal):** Soma dos pesos `4` (`r`), `2` (`w`) e `1` (`x`) para cada bloco de permissão. Veja [[Glossário Técnico]].
- **Permissão `777`:** Concede leitura, gravação e execução irrestritas para dono, grupo e outros. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Valores base: **Leitura = 4**, **Gravação = 2**, **Execução = 1**, **Nada = 0**.
- Ordem dos dígitos: **Dono | Grupo | Outros**.
- `chmod 750` bloqueia completamente usuários de fora do grupo (`0` = nem abre o diretório).
- `chmod 777` libera tudo para todos — use apenas em cenários intencionalmente públicos.

## 7. Perguntas para revisão
1. Quais são os valores numéricos de leitura (`r`), gravação (`w`) e execução (`x`) no `chmod`?
2. O que significa exatamente aplicar `chmod 750` em um diretório?
3. Qual código numérico representa "leitura e gravação, sem execução"?
4. Qual o risco de aplicar `chmod 777` indiscriminadamente em diretórios de servidor?

## 8. Exercícios práticos
1. Crie um diretório `restrito` e aplique `chmod 750 restrito`. Verifique a saída com `ls -ld restrito`.
2. Teste o acesso com um usuário do grupo e com um usuário de fora do grupo para confirmar o bloqueio do `0`.
3. Crie um arquivo `doc.txt` e aplique `chmod 640 doc.txt` (dono lê/grava, grupo apenas lê, outros nada).

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Alterando as permissões de um diretório arquivo.txt` (e vídeo `Alterando as permissões de um diretório arquivo.mp4`).
- Nota anterior: [[Conhecendo o Sistema de Permissões]] | Próxima nota: [[Entendendo Permissões de Execução para Scripts]].
