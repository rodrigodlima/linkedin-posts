# DORA no mundo real: os quatro números não enxergaram meus 8%

Todo gestor cita DORA. Poucos times medem DORA. E quase ninguém fala do que acontece quando você mede de verdade, num ambiente que não é o do artigo original.

Nos posts anteriores desta série eu contei que encontrei uma taxa de sucesso de 8% nos jobs do nosso Jenkins — 500+ pipelines, 3.000+ execuções por dia — e depois falei sobre de quem é a falha, separando métrica de plataforma de métrica de time.

Aqui vai a parte que me incomodou: **um pipeline falhando 92% das vezes pode não aparecer em nenhum dos quatro números do DORA.**

Vale a pena entender por quê, porque isso muda como você usa o framework.

## Recapitulando os quatro

- **Frequência de deploy** — com que frequência você entrega em produção
- **Lead time for changes** — do commit até o código rodando em produção
- **Change failure rate** — quantas mudanças em produção causam degradação
- **Tempo de recuperação** — quanto tempo até restaurar depois de um deploy falho

Framework sólido. O problema não é ele. É o que ele foi desenhado para observar: **o fluxo de mudança até a produção**. Não a saúde da máquina que leva a mudança até lá.

## Por que o CI quebrado fica invisível

**1. Lead time só mede quem sobreviveu**

Esse é o mais perverso. A instrumentação comum de lead time olha o deploy que aconteceu e volta até o commit. Ou seja: ela mede a execução que deu certo.

As 9 tentativas anteriores que falharam por agente indisponível, timeout ou flaky não estão na conta. O tempo que o dev passou esperando fila, olhando log e apertando "rebuild" evapora da métrica. É viés de sobrevivência: você mede o caminho feliz e conclui que o caminho é feliz.

Resultado: lead time bonito, desenvolvedor exausto.

**2. Change failure rate só conta falha depois do deploy**

Change failure rate mede mudança que chegou em produção e causou problema. Pipeline que falha *antes* do deploy, por definição, não entra. É até correto conceitualmente — o gate funcionou. Mas isso significa que uma plataforma de CI se desfazendo não move esse número um milímetro.

Você pode ter change failure rate excelente justamente porque quase nada consegue passar.

**3. Frequência de deploy pode se mover para o lado errado**

Quando entregar dói, o time reage de forma racional: entrega menos vezes, com lotes maiores. A frequência cai — mas ela cai *devagar*, e a explicação vira "o time está com muita demanda", não "o CI está quebrado". O sintoma aparece longe da causa e semanas depois.

**4. Tempo de recuperação só denuncia o CI na pior hora possível**

Se o seu rollback depende do mesmo pipeline que está instável, a instabilidade da plataforma vira tempo de recuperação. Aqui o CI finalmente aparece nos números — durante o incidente. Tarde demais para ser diagnóstico.

## A conclusão prática: DORA é resultado, não diagnóstico

Os quatro números são **lagging indicators**. Eles te dizem que o sistema de entrega está bom ou ruim, com atraso, e sem apontar onde.

As métricas de plataforma do post anterior são **leading indicators** dos mesmos quatro:

| Sintoma no DORA | Causa que aparece antes na plataforma |
|---|---|
| Lead time subindo | Tempo de fila (p95), saturação de agente |
| Frequência de deploy caindo | Taxa de sucesso na primeira tentativa |
| Recuperação lenta | Tempo de execução do pipeline de rollback |
| Time reclamando sem número que sustente | Taxa de flaky |

DORA responde *como estamos*. As métricas de plataforma respondem *por que* e *o que fazer segunda de manhã*. Usar só o primeiro grupo te dá um placar sem um plano.

## Três erros que eu vi na prática

**Transformar DORA em meta de time.**
DORA nasceu como pesquisa para diagnosticar capacidade de entrega — não como placar para ranquear squads. No segundo em que "frequência de deploy" vira OKR, aparece deploy vazio pra fazer número. A métrica sobe, a capacidade não muda. Goodhart cobrando o pedágio de sempre.

**Comparar com o benchmark "elite" sem contexto.**
As faixas do relatório saem de uma população enorme e heterogênea. Comparar um time num domínio regulado, com janela de mudança e aprovação formal, contra a mediana global, produz frustração, não direção. Compare com você mesmo há três meses.

**Usar média em vez de percentil.**
Lead time médio de 2 horas com p95 de 3 dias descreve duas realidades diferentes, e é a segunda que o dev vive. Sempre p50 e p95.

## E o ownership disso?

Aqui volta o ponto do artigo anterior: **nenhum dos quatro números do DORA tem dono único.**

Nenhum engenheiro de plataforma move frequência de deploy sozinho. Nenhum squad move lead time sozinho se a fila do CI é de 20 minutos. São métricas de sistema, e sistema não tem um dono — tem uma cadeia.

O que dá para fazer é honesto e suficiente: a plataforma assume os leading indicators que ela controla, os times assumem os deles, e o DORA fica como o painel compartilhado que diz se o conjunto está melhorando. Cobrar um número de sistema de uma pessoa só é a receita para métrica manipulada.

## Conclusão

DORA continua sendo o melhor vocabulário comum que temos para falar de performance de entrega com quem não está no terminal. Só não é um diagnóstico.

Se você olhar seus quatro números e eles estiverem verdes enquanto os devs reclamam do CI, os devs estão certos. Confie neles e vá medir a camada de baixo.

E aí, você mede DORA na sua empresa — ou só cita?

---

#DevOps #SRE #PlatformEngineering #DORA #CI_CD #Carreira
