# Histórico de Comandos

Tags: #linux #fundamentos #history #auditoria #bash #dio

## 1. Objetivo de aprendizagem
Aprender a consultar, filtrar, reaproveitar, formatar com data/hora e gerenciar o histórico de comandos (`history`), compreendendo sua importância para produtividade e auditoria básica de segurança.

## 2. Resumo organizado por tópicos
- **Comando `history`:** armazena por padrão os últimos 1.000 comandos executados **por usuário** (cada usuário tem seu próprio histórico).
- **Listagem parcial:** `history 30` ou `history 3` exibe apenas os últimos N comandos.
- **Reaproveitamento de comandos:**
  - `!<número>`: executa novamente o comando daquela posição (ex.: `!303`).
  - `!!`: executa o último comando utilizado.
  - `!?termo?`: busca e executa o comando mais recente que contém o termo (ex.: `!?date?`).
- **Filtrando com `grep`:** `history | grep "Planilhas"` lista comandos anteriores que contenham o termo buscado (sensível a maiúsculas/minúsculas).
- **Adicionando data e hora (`HISTTIMEFORMAT`):** usando `export HISTTIMEFORMAT="%c "` (ou formatos como `%d`, `%m`, `%y`), o `history` passa a exibir data e hora de execução.
- **Limpando ou desativando o histórico (e impacto em segurança):**
  - `history -c`: limpa as entradas do histórico da sessão atual.
  - `set +o history` / `set -o history`: desativa e reativa o registro no histórico (embora o próprio `set +o history` fique registrado antes de desativar).
- **Configuração permanente em `.bashrc` e `.bash_history`:**
  - Arquivo oculto `~/.bashrc` define variáveis como `HISTSIZE` (quantidade de comandos, ex.: 1000 -> 50) e `HISTFILESIZE` (tamanho máximo do arquivo em bytes, ex.: 2000).
  - `history -w`: grava o histórico no arquivo oculto `~/.bash_history`.
- **Visão de segurança:** o `history` ajuda o `root` a auditar ações dos usuários, mas não deve ser a única fonte, pois usuários instruídos podem alterá-lo; existem outros logs e controles no sistema.

## 3. Explicação dos conceitos importantes
- **Histórico por usuário:** O histórico de `root` é separado do histórico de `denilson`. Limpar com `history -c` em um usuário não apaga o histórico de outro.
- **Variável de ambiente `HISTTIMEFORMAT`:** Variáveis de ambiente costumam ser escritas em MAIÚSCULAS e configuradas com `export`. Incluir um espaço ao final de `"%c "` evita que o horário fique colado no nome do comando.
- **`.bashrc` vs. `.bash_history`:** `~/.bashrc` guarda as configurações do shell Bash (como quantos comandos reter); `~/.bash_history` é o arquivo onde os comandos ficam gravados em disco.

## 4. Comandos, exemplos e procedimentos
```bash
# Exibir histórico completo e últimos N comandos
history
history 30
history 3

# Reexecutar comandos do histórico
!303          # Executa o comando de número 303
!!            # Executa o último comando
!?ls?         # Executa o comando mais recente contendo 'ls'

# Filtrar histórico sem executar
history | grep "Planilhas"
history | grep "ls"

# Exibir data e hora no history (com espaço após %c)
export HISTTIMEFORMAT="%c "
history

# Consultar ajuda do history e limpar histórico atual
history --help
history -c

# Desativar e reativar registro no histórico
set +o history    # Desativa
set -o history     # Reativa

# Gravar histórico em ~/.bash_history e visualizar arquivo
history -w
cat ~/.bash_history

# Editar limites HISTSIZE e HISTFILESIZE no ~/.bashrc
ls -a ~
nano ~/.bashrc
```

## 5. Termos técnicos e definições
- **`history`:** Comando interno do Bash que lista e gerencia os comandos executados pelo usuário. Veja [[Glossário Técnico]].
- **`grep`:** Comando utilizado para buscar padrões de texto em saídas ou arquivos. Veja [[Glossário Técnico]].
- **Variável de ambiente:** Parâmetro configurado no sistema/shell (como `HISTTIMEFORMAT`) que altera o comportamento de programas. Veja [[Glossário Técnico]].
- **`.bashrc`:** Arquivo oculto de configuração do Bash localizado no diretório pessoal do usuário. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Cada usuário possui seu próprio histórico (`~/.bash_history`).
- `!!` repete o último comando; `!<n>` repete o comando `n`.
- `export HISTTIMEFORMAT="%c "` habilita data e hora no `history`.
- `history | grep "termo"` é muito útil para auditoria rápida, mas não substitui os logs formais do sistema.

## 7. Perguntas para revisão
1. Como exibir apenas os últimos 10 comandos executados no terminal?
2. Qual a diferença entre executar `!?ls?` e `history | grep "ls"`?
3. Para que serve o comando `export HISTTIMEFORMAT="%c "`?
4. Onde ficam configurados os limites `HISTSIZE` e `HISTFILESIZE` de um usuário?
5. Por que o `history` não deve ser a única ferramenta de auditoria de segurança do administrador?

## 8. Exercícios práticos
1. Execute `history 15` e reexecute um dos comandos listados usando `!<número>`.
2. Configure `export HISTTIMEFORMAT="%c "` e verifique a mudança na saída do `history`.
3. Filtre todos os comandos `ls` do seu histórico usando `history | grep "ls"`.
4. Liste os arquivos ocultos da sua pasta pessoal (`ls -a ~`) e visualize as variáveis `HISTSIZE` e `HISTFILESIZE` dentro de `~/.bashrc` com `cat` ou `nano`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Histórico de comandos.txt` (e vídeo `Histórico de comandos.mp4`).
- Nota anterior: [[Trabalhando com Arquivos de Texto]] | Próxima nota: [[Executando Tarefas Administrativas como Root]].
