# 8% de sucesso. Mas de quem era a falha?

No post anterior eu contei que, ao implementar métricas de execução de jobs no Jenkins — ambiente com mais de 500 pipelines e 3.000+ execuções por dia —, encontrei uma taxa de sucesso de 8%. E que depois de um trabalho de melhoria contínua, esse número chegou a 90%.

A pergunta que veio logo em seguida, e que é o assunto deste artigo, foi outra:

**8% de sucesso é um problema da plataforma ou dos times?**

Parece uma pergunta política. Não é. É uma pergunta de engenharia — e a resposta muda completamente onde você investe esforço.

## O problema do número agregado

Uma taxa de sucesso única, somando tudo, é uma métrica órfã. Ninguém é dono dela. E métrica sem dono tem dois efeitos, os dois ruins:

**1. A plataforma leva a culpa por falha que não é dela.**
Um teste unitário quebrado por causa de um commit ruim entra na mesma conta que um agente que ficou indisponível. Do lado de fora, os dois viram "o Jenkins está instável". A plataforma responde por um problema que não pode resolver.

**2. A falha que é da plataforma some no meio da estatística.**
Quando 8% é o número, ninguém consegue enxergar que uma fatia dele é fila de execução, worker saturado ou credencial expirada. O problema real fica escondido atrás do agregado.

Ou seja: o número agregado consegue, ao mesmo tempo, te culpar pelo que não é seu e te esconder o que é.

## A pergunta que separa as duas métricas

A régua que eu passei a usar é simples:

> **A plataforma é dona de "o pipeline funcionou como serviço".
> O time é dono de "o código passou".**

Se o pipeline rodou, pegou agente, baixou dependência, executou os steps e chegou ao fim com um veredito confiável — a plataforma entregou. O veredito ser "falhou" porque o teste quebrou é resultado esperado do serviço, não defeito dele.

Se o pipeline não pegou agente, ficou 20 minutos na fila, estourou timeout de rede ou falhou com credencial expirada — o time não tinha como evitar. A falha é da plataforma.

## Como isso vira métrica na prática

A partir dessa régua, o número agregado se quebra em dois painéis com donos diferentes.

**Métricas de plataforma (dono: time de plataforma)**

- Taxa de falha por causa de infraestrutura (agente, rede, credencial, disco, timeout de provisionamento)
- Tempo de fila até o job começar (p50 e p95 — a média mente)
- Disponibilidade e saturação dos agentes
- Tempo de feedback do pipeline: quanto tempo até o dev saber o resultado
- Taxa de flaky: mesmo commit, resultados diferentes

**Métricas de time (dono: squad)**

- Taxa de sucesso de build do próprio time
- Tempo com a main vermelha (quanto tempo até corrigir depois de quebrar)
- Frequência de execução: pipeline que ninguém roda não é pipeline saudável, é pipeline morto
- Falhas em quality gate / testes

O trabalho técnico que sustenta isso é classificar a causa da falha. Sem categorizar o motivo — infra, código, flaky, configuração —, não existe divisão de ownership possível. E é aí que mora o esforço real: parsear log, padronizar código de saída, taguear job. Não é glamouroso, mas é o que transforma um número em decisão.

## Os dois anti-patterns que eu encontrei

**Retry automático como maquiagem.**
Colocar retry em tudo faz a taxa de sucesso subir sem que nada tenha sido corrigido. Pior: transfere o custo do problema do time para a plataforma, que passa a pagar em CPU, fila e tempo de feedback por um bug que continua lá. Se você usa retry, meça também a taxa de sucesso *na primeira tentativa*. É esse o número honesto.

**Plataforma dizendo "o problema é do time" e parando aí.**
Aqui vai a parte incômoda: mesmo quando a falha é do código do time, a **visibilidade** é responsabilidade da plataforma. Se um squad está falhando há três semanas e não sabe, isso é falha de plataforma. Dividir ownership não é dividir culpa — é deixar claro quem consegue agir sobre cada número, e garantir que quem consegue agir esteja enxergando.

## O que muda quando você divide

Depois de separar os painéis, a conversa deixa de ser "o Jenkins está ruim" e passa a ser:

- "[XX%] das falhas são de infra — e essa é a nossa fila de trabalho"
- "[XX%] são de código — e cada squad enxerga a sua no próprio painel"
- "[XX%] são flaky — e essa é a fila que a plataforma e os times atacam juntos"

Três frases, três donos, três backlogs. Nada disso existia enquanto o número era um só.

## E de novo: isso é métrica de carreira também

O artigo anterior era sobre métricas como matéria-prima da sua história profissional. Esse ponto se aplica aqui com uma camada a mais:

**Métrica que você não é dono não vira sua história — vira a sua desculpa.**

Se você responde por um número que não consegue mover, você não tem uma conquista para contar, tem uma justificativa para dar. Definir com clareza o que está sob o seu controle é o que te permite, depois, dizer com segurança: *isso aqui eu movi*.

## Conclusão

Medir foi o primeiro passo. Descobrir de quem é cada falha foi o passo que tornou o número acionável.

Se você tem um número agregado de saúde de CI/CD hoje, tente quebrá-lo em duas perguntas: quanto disso a plataforma consegue resolver sozinha, e quanto disso depende do time? Se você não consegue responder, o problema não é o ambiente — é a métrica.

E aí, na sua empresa: quem é o dono da falha de pipeline?

---

#DevOps #SRE #PlatformEngineering #CI_CD #Carreira #Jenkins
