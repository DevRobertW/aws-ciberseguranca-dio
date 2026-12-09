# Logando como Usuário Root

Tags: #linux #ciberseguranca #root #su #passwd #ssh #dio

## 1. Objetivo de aprendizagem
Aprender a definir a senha do usuário `root` no Ubuntu, alternar para a sessão de superusuário com `su`, retornar ao usuário convencional e compreender os riscos de segurança de permanecer logado como `root` ou permitir seu login remoto.

## 2. Resumo organizado por tópicos
- **Quando usar `su` em vez de `sudo`:** em sequências longas de configuração (ex.: subir um servidor web), pode ser mais prático alternar temporariamente para `root`, realizar as tarefas e **voltar imediatamente** ao usuário convencional.
- **Risco de segurança do `root`:** quem tiver acesso à sessão ou senha do `root` pode ver arquivos de qualquer usuário, apagar dados e até destruir o sistema operacional.
- **Ubuntu vs. outras distribuições:** distribuições como Red Hat, CentOS, Debian e Fedora pedem a senha do `root` na instalação; o Ubuntu cria o usuário `root`, mas **sem senha atribuída** por padrão.
- **Definindo a senha do `root` (`sudo passwd root`):** atribui uma senha ao usuário `root` existente (em produção, deve ser uma senha complexa).
- **Alternando para `root` (`su`) e voltando (`su <usuario>`):**
  - `su` solicita a senha do `root` e muda o prompt de `$` para `#`.
  - Logado como `root`, não é necessário usar `sudo`, e é possível acessar pastas de outros usuários em `/home`.
  - Para voltar ao usuário comum: `su denilson` (como `root`, não pede senha para trocar para outro usuário).
- **Bloqueio padrão de acesso remoto como `root`:** ao tentar conectar via PuTTY/SSH diretamente como `root`, o Ubuntu bloqueia por segurança (*Acesso negado*).

## 3. Explicação dos conceitos importantes
- **Por que nunca ficar logado diretamente como `root`:** Reduz a superfície de risco contra erros humanos destrutivos e comprometimento de credenciais. A boa prática é entrar como usuário comum, usar `sudo` (ou `su` pontualmente) e retornar ao usuário comum.
- **Bloqueio remoto do `root`:** Mesmo após definir uma senha para o `root`, o acesso remoto direto via SSH continua bloqueado por padrão no Ubuntu como camada extra de proteção contra ataques de força bruta ou vazamento de senha.

## 4. Comandos, exemplos e procedimentos
```bash
# Definir (ou alterar) a senha do usuário root usando sudo
sudo passwd root
# 1º pede a senha do usuário atual (para o sudo)
# 2º pede a nova senha do root e a confirmação

# Alternar para o superusuário root (pede a senha do root)
su
# Observe que o prompt muda de '$' para '#'

# Como root, criar e acessar diretórios sem sudo e inspecionar /home
cd /
mkdir teste
ls -l
cd /home/denilson

# Voltar do root para o usuário convencional (não pede senha)
su denilson
```

## 5. Termos técnicos e definições
- **`passwd`:** Comando usado para definir ou alterar a senha de um usuário existente. Veja [[Glossário Técnico]].
- **`su`:** Comando (*substitute user* / *switch user*) usado para alternar para outro usuário (ou para o `root` quando omitido o nome). Veja [[Glossário Técnico]].
- **Ambiente de produção:** Ambiente real em operação, onde senhas complexas e restrições rígidas de `root` são obrigatórias. Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- No Ubuntu, o `root` existe desde a instalação, mas vem sem senha definida; usa-se `sudo passwd root` para configurá-la.
- Prompt `#` indica sessão `root`; `$` indica usuário convencional.
- Ao terminar tarefas administrativas como `root`, volte imediatamente para o usuário comum (`su <usuario>` ou `exit`).
- O acesso remoto SSH como `root` vem **bloqueado por padrão** no Ubuntu por segurança.

## 7. Perguntas para revisão
1. Qual é a diferença entre o Ubuntu e distribuições como Debian/Fedora/CentOS em relação à senha do `root` na instalação?
2. Como o comando `passwd root` funciona se o `root` ainda não tinha senha?
3. O que muda visualmente no prompt após executar `su` com sucesso?
4. Por que o acesso remoto direto como `root` via SSH é bloqueado por padrão?

## 8. Exercícios práticos
1. Verifique o símbolo atual do seu prompt (`$` ou `#`).
2. Caso esteja em ambiente de laboratório/estudo, defina uma senha para o `root` com `sudo passwd root`, entre com `su`, verifique o prompt `#` e retorne ao seu usuário com `su <seu_usuario>`.
3. Tente abrir uma sessão SSH/PuTTY diretamente com o usuário `root` para confirmar o bloqueio padrão de segurança.

## 9. Referências ao arquivo de origem
- Arquivos de origem consolidados (mesma aula): `Logando como usuário root.txt` e `bcd3d53e-4781-4ec7-8cb2-f93f032d4a97.txt` (vídeos `Logando como usuário root.mp4` e `bcd3d53e-4781-4ec7-8cb2-f93f032d4a97.mp4`).
- Nota anterior: [[Executando Tarefas Administrativas como Root]] | Próxima nota: [[Criando e Excluindo Usuários]].
