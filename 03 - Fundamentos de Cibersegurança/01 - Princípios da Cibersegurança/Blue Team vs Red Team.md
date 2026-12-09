# Blue Team vs Red Team

Tags: #ciberseguranca #red-team #blue-team #purple-team #pentest #dio

## 1. Objetivo de aprendizagem
Compreender a abordagem estratégica de "jogos de guerra" na cibersegurança, diferenciando as funções de **Red Team** (ofensiva), **Blue Team** (defensiva) e **Purple Team** (integração), além das principais certificações da área.

## 2. Resumo organizado por tópicos
- **Conceito de "Jogo de Guerra":** simular cenários reais de ataque e defesa para encontrar brechas, testar reações e fortalecer a organização antes de um incidente real.
- **Red Team (Segurança Ofensiva):**
  - Atua como *Ethical Hacker* dentro de escopo autorizado.
  - Simula invasões, executa *pentests* (ex.: **Black Box Testing**, onde não tem informações prévias e faz reconhecimento/*recon*, engenharia social e varredura de portas/aplicações vulneráveis).
- **Blue Team (Segurança Defensiva):**
  - Neutraliza ataques, corrige brechas e protege a infraestrutura.
  - Atua em controle/mitigação de danos, resposta a incidentes, segurança operacional, busca por ameaças (*threat hunting*) e **perícia digital (*Digital Forensics*)** para rastrear a origem após um ataque.
- **Purple Team (Integração Red + Blue):**
  - Combina habilidades ofensivas e defensivas em uma única unidade, eliminando burocracias de comunicação entre times distintos e otimizando tempo e recursos.
- **Certificações citadas:** **CEH** (*Certified Ethical Hacker*) e **ECSA** (*EC-Council Certified Security Analyst*).

## 3. Explicação dos conceitos importantes
- **Black Box Testing:** Modalidade de teste em que o *pentester* não recebe dados prévios do alvo, precisando realizar reconhecimento (*recon*) desde o zero, assim como um atacante externo real.
- **Por que existe o Purple Team:** Times separados (Red e Blue) muitas vezes criam silos e atrasos na troca de informações; o Purple Team une as duas perspectivas para converter descobertas de ataque em melhorias rápidas de defesa.

## 4. Comandos, exemplos e procedimentos
Aula conceitual (sem comandos práticos).

## 5. Termos técnicos e definições
- **Red Team:** Equipe de segurança ofensiva que simula ataques autorizados para testar defesas. Veja [[Glossário Técnico]].
- **Blue Team:** Equipe de segurança defensiva focada em proteção, resposta a incidentes e perícia digital. Veja [[Glossário Técnico]].
- **Purple Team:** Integração colaborativa das funções de Red Team e Blue Team. Veja [[Glossário Técnico]].
- **Digital Forensics (Perícia Digital):** Análise de rastros e evidências após um incidente para identificar a origem do ataque. Veja [[Glossário Técnico]].
- **Black Box Testing / Recon:** Teste de invasão sem conhecimento prévio do ambiente, iniciando pelo reconhecimento (*recon*). Veja [[Glossário Técnico]].

## 6. Pontos importantes para memorizar
- **Red Team** = ataque autorizado / simulação ofensiva; **Blue Team** = defesa / resposta / perícia; **Purple Team** = fusão dos dois.
- *Black Box* exige reconhecimento (*recon*) prévio porque o testador não tem informações internas.
- **CEH** é uma das certificações mais conhecidas na área de *Ethical Hacking*.

## 7. Perguntas para revisão
1. Qual é a diferença principal entre a atuação do *Red Team* e do *Blue Team*?
2. O que faz um profissional de *Digital Forensics* dentro do *Blue Team*?
3. O que é o *Black Box Testing* e o que significa *Recon*?
4. Qual problema organizacional o *Purple Team* resolve?

## 8. Exercícios práticos
1. Escolha um cenário fictício (ex.: tentativa de *phishing* seguida de acesso não autorizado) e descreva qual seria o papel do *Red Team* e do *Blue Team* nesse exercício.

## 9. Referências ao arquivo de origem
- Arquivo de origem: `BlueTeam VS RedTeam.txt` (e vídeo `BlueTeam VS RedTeam.mp4`).
- Nota anterior: [[Boas Práticas em Cibersegurança]] | Próxima nota: [[Introdução - Sistemas Operacionais e VMs]].
