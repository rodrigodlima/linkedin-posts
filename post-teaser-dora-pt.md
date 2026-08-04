Todo gestor cita DORA. Poucos times medem DORA.

E quase ninguém fala do que eu encontrei quando medi de verdade:

**um pipeline falhando 92% das vezes pode não aparecer em nenhum dos quatro números do DORA.**

O motivo mais perverso é o lead time. A instrumentação comum olha o deploy que aconteceu e volta até o commit — ou seja, mede a execução que deu certo.

As 9 tentativas anteriores que falharam por agente indisponível, timeout ou flaky não entram na conta. O tempo de fila, o log lido, o "rebuild" apertado três vezes: tudo evapora da métrica.

Viés de sobrevivência. Lead time bonito, desenvolvedor exausto.

E não para aí:

→ Change failure rate só conta falha DEPOIS do deploy. Pipeline quebrado antes disso não move o número
→ Você pode ter change failure rate excelente justamente porque quase nada consegue passar

Escrevi um artigo destrinchando os quatro números um a um, por que DORA é resultado e não diagnóstico, quais métricas de plataforma funcionam como leading indicator de cada um, e os três erros que eu vi na prática (transformar DORA em meta de time é o mais caro).

Link do artigo nos comentários 👇

Se seus quatro números estão verdes e os devs reclamam do CI, os devs estão certos.

#DevOps #SRE #PlatformEngineering #DORA #CI_CD #Carreira
