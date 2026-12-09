# Entendendo Permissões de Execução para Scripts

Tags: #linux #ciberseguranca #permissoes #chmod #shell-script #dio

## 1. Objetivo de aprendizagem
Compreender por que scripts recém-criados não possuem permissão de execução por padrão e aprender as duas formas de conceder ou remover essa permissão com `chmod`: **numérica** (`744` / `644`) e **simbólica** (`+x` / `-x`).

## 2. Resumo organizado por tópicos
- **Permissão padrão ao criar um arquivo:** ao criar um script (ex.: `date.sh` com `#!/bin/bash`), o sistema atribui por padrão `rw-r--r--` (`644`): leitura e gravação para o dono, e apenas leitura para grupo e outros — **sem `x` (execução)**.
- **Erro ao tentar executar sem `x`:** rodar `./date.sh` retorna *permissão negada*.
- **Forma 1 — Modo numérico:** alterar de `644` para `744` (`chmod 744 date.sh`) adiciona execução (`+1`) apenas ao dono (`4+2+1 = 7`), mantendo grupo e outros com leitura (`4`). Para remover, volta-se para `chmod 644 date.sh`.
- **Forma 2 — Modo simbólico (`+x` / `-x`):**
  - `chmod +x date.sh`: adiciona permissão de execução ao arquivo de forma simplificada.
  - `chmod -x date.sh`: remove a permissão de execução.

## 3. Explicação dos conceitos importantes
- **Por que o Linux não dá `x` por padrão:** Como medida de segurança, arquivos de texto recém-criados não nascem executáveis automaticamente; o administrador precisa decidir explicitamente quais scripts podem ser executados.
- **Modo numérico vs. `+x`:** O modo numérico (`744`) permite controlar com exatidão os três blocos de uma vez, enquanto `chmod +x` é um atalho prático quando se quer apenas habilitar a execução de um script.

## 4. Comandos, exemplos e procedimentos
```bash
# Criar um script simples
nano date.sh
```
Conteúdo de `date.sh`:
```bash
#!/bin/bash

echo "Exibindo a data atual:"
date
```
```bash
# Conferir permissões padrão (rw-r--r-- / 644)
ls -l date.sh

# Tentar executar antes de dar permissão (falha: Permission denied)
./date.sh

# Forma 1: Conceder execução ao dono via modo numérico (744) e remover (644)
chmod 744 date.sh
./date.sh
chmod 644 date.sh

# Forma 2: Conceder e remover execução via modo simbólico (+x / -x)
chmod +x date.sh
./date.sh
chmod -x date.sh
```

## 5. Termos técnicos e definições
- **Permissão de execução (`x`):** Atributo necessário para que um script ou binário possa ser executado diretamente via `./arquivo.sh`. Veja [[Glossário Técnico]].
- **`chmod +x` / `chmod -x`:** Forma simbólica de adicionar ou remover a permissão de execução. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Arquivos novos nascem sem `x` (`644`: `rw-r--r--`).
- `chmod 744 script.sh` libera leitura, gravação e execução para o dono e somente leitura para grupo e outros.
- `chmod +x script.sh` ativa a execução; `chmod -x script.sh` desativa.

## 7. Perguntas para revisão
1. Qual é a permissão padrão de um arquivo `.sh` recém-criado no `nano`?
2. Por que `./date.sh` falha logo após ser criado e salvo?
3. Como converter `rw-r--r--` (`644`) para `rwxr--r--` usando o modo numérico do `chmod`?
4. Qual comando simbólico remove a permissão de execução de um script?

## 8. Exercícios práticos
1. Crie o script `date.sh` com `#!/bin/bash`, `echo "Exibindo a data atual:"` e `date`.
2. Verifique as permissões com `ls -l date.sh` e tente executá-lo com `./date.sh`.
3. Habilite a execução com `chmod 744 date.sh`, execute, depois remova com `chmod -x date.sh` e habilite novamente com `chmod +x date.sh`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Entendendo melhor as permissões de execução para scripts.txt` (e vídeo `Entendendo melhor as permissões de execução para scripts.mp4`).
- Nota anterior: [[Alterando Permissões de Diretórios e Arquivos]] | Próxima nota: [[Shell Script - Criando Usuários em Lote]].
