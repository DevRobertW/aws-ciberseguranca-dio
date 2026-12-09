# Liberando Acesso Remoto do Usuário Root

Tags: #linux #ciberseguranca #ssh #sshd #root #systemctl #logs #dio

## 1. Objetivo de aprendizagem
Entender por que o acesso remoto SSH direto como `root` é bloqueado por padrão, inspecionar o serviço `sshd` e seus logs com `systemctl status sshd`, configurar o arquivo `/etc/ssh/sshd_config` (`PermitRootLogin yes`) e reiniciar o serviço para aplicar a alteração.

## 2. Resumo organizado por tópicos
- **Princípio de segurança do bloqueio padrão:** evitar que um invasor que descubra a senha do `root` acesse diretamente como superusuário; o fluxo seguro exige logar com usuário comum e depois usar `su` ou `sudo` (e, idealmente na nuvem como **AWS**, usar certificado/chave criptográfica).
- **Serviço `sshd` e arquivo de configuração:** o daemon de acesso remoto é o `sshd`, configurado em `/etc/ssh/sshd_config`.
- **Diretiva `PermitRootLogin`:** no arquivo `/etc/ssh/sshd_config`, a linha `#PermitRootLogin prohibit-password` (comentada com `#` e esperando chave/certificado) impede login do `root` por senha. Descomentar e alterar para `PermitRootLogin yes` libera o acesso com senha.
- **Permissão para editar:** abrir `/etc/ssh/sshd_config` sem `sudo` exibe aviso de somente leitura (*unwritable*); é necessário `sudo nano /etc/ssh/sshd_config`.
- **Aplicando alterações (`systemctl`):** após salvar (`Ctrl + O`, `Enter`, `Ctrl + X`), deve-se reiniciar o serviço com `sudo systemctl restart sshd` (ou reiniciar a máquina com `reboot`).
- **Monitoramento e logs (`systemctl status sshd`):** exibe se o serviço está ativo, memória usada e **logs recentes de tentativas de login** (incluindo falhas de autenticação do `root`, logins aceitos, IP de origem e porta).
- **Alerta final de segurança:** liberar `PermitRootLogin yes` **não é aconselhável em produção**; foi demonstrado apenas para ambiente local de estudo.

## 3. Explicação dos conceitos importantes
- **`/etc/ssh/sshd_config`:** Arquivo principal de configuração do servidor OpenSSH. Linhas iniciadas com `#` são comentários (ignoradas ou indicando o valor padrão).
- **Auditoria via `systemctl status sshd`:** Permite identificar tentativas de invasão ou falhas de senha (ex.: tentativas bloqueadas de login como `root` e IPs de origem).
- **Conexão com AWS:** O professor destaca que o ideal para acesso remoto — especialmente em máquinas virtuais na nuvem como a **AWS** — é a autenticação baseada em certificado/chave, em vez de senha.

## 4. Comandos, exemplos e procedimentos
```bash
# Visualizar o arquivo de configuração do servidor SSH
cat /etc/ssh/sshd_config

# Editar o arquivo com privilégios administrativos
sudo nano /etc/ssh/sshd_config
# Localizar a linha:
#   #PermitRootLogin prohibit-password
# Alterar para:
#   PermitRootLogin yes
# Salvar (Ctrl + O, Enter) e sair (Ctrl + X)

# Verificar status do serviço SSH e logs recentes de autenticação
systemctl status sshd
# Pressionar Ctrl + C para sair da visualização se necessário

# Reiniciar o serviço SSH para aplicar a nova configuração
sudo systemctl restart sshd
```

## 5. Termos técnicos e definições
- **`sshd`:** Serviço (*SSH Daemon*) responsável por receber conexões remotas SSH no servidor Linux. Veja [[Glossário Técnico]].
- **`/etc/ssh/sshd_config`:** Arquivo de configuração do servidor SSH. Veja [[Glossário Técnico]].
- **`PermitRootLogin`:** Diretiva do `sshd_config` que controla se o usuário `root` pode fazer login via SSH. Veja [[Glossário Técnico]].
- **`systemctl`:** Utilitário de gerenciamento de serviços do sistema (`status`, `restart`, etc.). Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- Por segurança, o login remoto direto como `root` com senha vem **desabilitado por padrão**.
- Alterações em `/etc/ssh/sshd_config` exigem `sudo` para editar e `sudo systemctl restart sshd` para entrar em vigor.
- `systemctl status sshd` mostra tanto o estado do serviço quanto os logs de logins aceitos e falhos.
- **Nunca** deixe `PermitRootLogin yes` ativo em servidores de produção expostos na internet ou na nuvem.

## 7. Perguntas para revisão
1. Por que o Ubuntu bloqueia o login SSH direto do usuário `root` por padrão?
2. Qual arquivo deve ser editado para alterar o comportamento de login do `root` via SSH, e qual diretiva controla isso?
3. O que acontece se você tentar editar `/etc/ssh/sshd_config` com `nano` sem `sudo`?
4. Após editar `/etc/ssh/sshd_config`, qual comando aplica a mudança sem precisar reiniciar o servidor inteiro?
5. Que tipo de informação de segurança pode ser observada em `systemctl status sshd`?

## 8. Exercícios práticos
1. Execute `systemctl status sshd` e identifique o estado do serviço e as últimas entradas de log.
2. Inspecione `/etc/ssh/sshd_config` com `cat` ou `sudo nano` e localize a diretiva `PermitRootLogin`.
3. (Apenas em VM de laboratório local) Altere para `PermitRootLogin yes`, reinicie com `sudo systemctl restart sshd`, teste o login e depois reverta para a configuração segura comentada (`#PermitRootLogin prohibit-password`) reiniciando o serviço novamente.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `Liberando acesso remoto do usuário root.txt` (e vídeo `Liberando acesso remoto do usuário root.mp4`).
- Nota anterior: [[Acesso Remoto via Linux (SSH)]] | Próxima nota: [[Shell Script - Criando Usuários em Lote]].

## 10. Complemento
> [!WARNING] Conteúdo complementar (não veio diretamente da aula)
> **Em produção:** A recomendação de segurança é manter `PermitRootLogin no` (ou `prohibit-password` quando estritamente necessário com chave SSH) e utilizar autenticação por par de chaves SSH (`PubkeyAuthentication yes`) associada a um usuário não-root com `sudo`.
