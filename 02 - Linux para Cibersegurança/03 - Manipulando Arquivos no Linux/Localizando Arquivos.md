# Localizando Arquivos

Tags: #linux #fundamentos #find #ls #dio

## 1. Objetivo de aprendizagem
Aprender a listar arquivos em outros diretórios sem sair do local atual usando `ls` com caminho e filtros, e a realizar buscas recursivas por nome em toda a árvore de diretórios utilizando o comando `find`.

## 2. Resumo organizado por tópicos
- **Listagem remota de diretórios:** não é obrigatório entrar em um diretório (`cd`) para ver seu conteúdo; basta passar o caminho ao `ls` (ex.: `ls /sys/kernel`).
- **Listagem com filtro de caminho:** combinação de caminho e curinga `*` (ex.: `ls /sys/kernel/p*`).
- **Quando não sabemos o caminho exato (`find`):** o comando `find` percorre recursivamente todos os subdiretórios a partir do local atual (ou de um diretório informado).
- **Busca por nome (`-name`):** parâmetro utilizado no `find` para procurar arquivos pelo nome exato ou com curingas (ex.: `find -name "arq*"` ou `find -name "passwd*"`).
- **Impacto das permissões na busca:** ao executar `find` a partir da raiz `/` com um usuário comum, diretórios restritos (como `/var/log/private`) retornam *permissão negada*, enquanto os diretórios acessíveis exibem os resultados normalmente.

## 3. Explicação dos conceitos importantes
- **Ponto de partida do `find`:** Se executado dentro de `/home`, o `find` busca apenas dentro de `/home` e seus subdiretórios, exibindo caminhos relativos começando por `./` (ex.: `./denilson/arquivo3.txt`). Se executado em `/`, busca em todo o sistema de arquivos.
- **Limitação por privilégio:** Um usuário convencional não consegue inspecionar pastas privadas de sistema ou de outros usuários durante o `find`, o que reforça o isolamento de permissões no Linux.

## 4. Comandos, exemplos e procedimentos
```bash
# Listar o conteúdo de outro diretório sem sair do diretório atual
ls /sys
ls /sys/kernel

# Listar aplicando filtro por inicial dentro de um caminho específico
ls /sys/kernel/p*
ls /sys/kernel/s*

# Buscar arquivos pelo nome a partir do diretório atual (ex.: dentro de /home)
cd /home
find -name "arq*"

# Buscar arquivos começando com "passwd" a partir da raiz /
cd /
find -name "passwd*"
```

## 5. Termos técnicos e definições
- **`find`:** Comando usado para localizar arquivos e diretórios recursivamente na árvore de diretórios. Veja [[Glossário Técnico]].
- **Parâmetro `-name`:** Opção do `find` que filtra a busca pelo nome do arquivo ou padrão com curingas. Veja [[Glossário Técnico]].
- **`./` (ponto barra):** Representa o diretório atual na saída dos caminhos encontrados pelo `find`. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- `ls /caminho/alvo` lista qualquer diretório acessível sem precisar usar `cd`.
- `find -name "padrao*"` busca recursivamente a partir do diretório atual.
- Mensagens de *Permission denied* no `find` indicam pastas onde o usuário atual não tem permissão de leitura.

## 7. Perguntas para revisão
1. Como listar os arquivos dentro de `/sys/kernel` estando posicionado em `/home`?
2. Qual a diferença prática entre usar `ls /etc/p*` e `find -name "p*"`?
3. O que significa o prefixo `./` nos resultados exibidos pelo comando `find`?
4. Por que o `find` exibe erros de permissão negada quando executado em `/` por um usuário comum?

## 8. Exercícios práticos
1. Estando em `~`, liste todos os arquivos de `/etc` que começam com `p` sem usar `cd /etc`.
2. Vá para `/etc` e use `find -name "ssh*"` para localizar arquivos e diretórios relacionados ao SSH.
3. Compare os resultados de `find -name "passwd*"` executado em `/` como usuário comum e posteriormente com `sudo`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Localizando arquivos.txt` (e vídeo `Localizando arquivos.mp4`).
- Nota anterior: [[Excluindo Arquivos e Diretórios]] | Próxima nota: [[Filtrando a Exibição de Arquivos]].
