# Excluindo Arquivos e Diretórios

Tags: #linux #fundamentos #rm #rmdir #dio

## 1. Objetivo de aprendizagem
Aprender a lidar com nomes contendo espaços em branco, excluir diretórios vazios com `rmdir`, excluir arquivos e diretórios com conteúdo usando `rm` e `rm -rf`, e aplicar curingas (`*`) para exclusão em lote.

## 2. Resumo organizado por tópicos
- **Diretórios com espaço no nome:** sem aspas, `mkdir meus documentos` cria dois diretórios separados (`meus` e `documentos`). Para criar um único diretório com espaço, deve-se envolver o nome em aspas simples (`'meus documentos'`).
- **Excluindo diretórios vazios (`rmdir`):** remove apenas diretórios vazios; se houver arquivos ou subdiretórios dentro, o comando falha informando que o diretório não está vazio.
- **Excluindo arquivos (`rm`):** remove arquivos (no Ubuntu, não pede confirmação por padrão e não envia para lixeira).
- **Exclusão com filtros/curingas:** `rm arquivo*` apaga todos os arquivos que começam com `arquivo`.
- **Exclusão múltipla:** é possível criar ou remover vários diretórios/arquivos de uma vez separando os nomes por espaço (ex.: `mkdir Documentos Planilhas`, `rmdir Escolares Financeiras`).
- **Excluindo diretórios com conteúdo (`rm -rf`):** combina `-r` (recursivo, entra e apaga todo o conteúdo interno) e `-f` (forçar).
- **Regra importante:** não é possível excluir um diretório estando dentro dele; é preciso sair antes (`cd ..`).

## 3. Explicação dos conceitos importantes
- **`rmdir` vs. `rm`:** `rmdir` (*remove directory*) é seguro para diretórios vazios porque se recusa a apagar pastas com conteúdo. Já `rm` é voltado para arquivos, mas com `-r` (recursivo) passa a remover diretórios e tudo o que estiver dentro deles.
- **Ausência de lixeira no terminal:** Ao usar `rm` ou `rm -rf` no terminal, os arquivos são removidos diretamente sem ir para uma lixeira gráfica. Por isso, o professor enfatiza que `rm -rf` é extremamente útil, porém perigoso se usado sem atenção.
- **Aspas simples para espaços:** Sempre que um diretório tiver espaço no nome, use aspas (ex.: `cd 'meus documentos'`, `rmdir 'meus documentos'`).

## 4. Comandos, exemplos e procedimentos
```bash
# Criar e acessar diretório com espaço no nome
mkdir 'meus documentos'
cd 'meus documentos'

# Remover diretório vazio
rmdir meus

# Remover múltiplos diretórios vazios de uma vez
rmdir Escolares Financeiras

# Remover arquivos específicos
rm texto1.txt
rm texto2.txt

# Remover arquivos usando curinga (*)
rm arquivo*

# Criar múltiplos diretórios ou arquivos em um único comando
mkdir Documentos Planilhas
touch vendas1.txt vendas2.txt

# Remover diretório inteiro com subdiretórios e arquivos (recursivo e forçado)
rm -rf Planilhas
```

## 5. Termos técnicos e definições
- **`rmdir`:** Comando que remove apenas diretórios vazios. Veja [[Glossário Técnico]].
- **`rm`:** Comando utilizado para remover arquivos e (com `-r`) diretórios. Veja [[Glossário Técnico]].
- **Curinga (`*`):** Caractere especial que representa qualquer sequência de caracteres em filtros de arquivos. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- `mkdir meus documentos` cria **duas** pastas; use `mkdir 'meus documentos'` para criar **uma** pasta com espaço.
- `rmdir` só apaga diretórios **vazios**.
- Não há lixeira para exclusões feitas com `rm` no terminal: verifique sempre o caminho antes de usar `rm -rf`.
- Você deve estar **fora** do diretório (`cd ..`) para conseguir excluí-lo.

## 7. Perguntas para revisão
1. O que acontece ao executar `mkdir meus documentos` sem aspas?
2. Por que o comando `rmdir Planilhas` falha se existirem subdiretórios dentro de `Planilhas`?
3. O que significam as flags `-r` e `-f` no comando `rm -rf`?
4. Por que é necessário ter cuidado redobrado ao usar `rm -rf`?

## 8. Exercícios práticos
1. Crie um diretório chamado `'meus testes'` usando aspas simples, entre nele e depois saia para removê-lo com `rmdir`.
2. Crie a estrutura `projetos/app` e coloque dois arquivos dentro de `app` usando `touch`.
3. Tente remover `projetos` com `rmdir` (observe o erro) e depois remova toda a árvore com `rm -rf projetos`.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Excluindo arquivos e diretórios.txt` (e vídeo `Excluindo arquivos e diretórios.mp4`).
- Nota anterior: [[Criando Diretórios]] | Próxima nota: [[Localizando Arquivos]].
