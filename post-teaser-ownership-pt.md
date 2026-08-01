Semana passada eu falei sobre os 8% de taxa de sucesso que encontrei no nosso Jenkins — 500+ pipelines, 3.000+ execuções por dia.

A pergunta que vem depois é mais difícil que o número:

**8% de sucesso é problema da plataforma ou dos times?**

Uma taxa de sucesso agregada é uma métrica órfã. Ninguém é dono dela. E isso consegue fazer as duas coisas erradas ao mesmo tempo:

→ A plataforma leva a culpa por teste quebrado por commit ruim
→ E a falha que realmente é da plataforma (fila, agente saturado, credencial expirada) some no meio da estatística

A régua que passei a usar:

**A plataforma é dona de "o pipeline funcionou como serviço". O time é dono de "o código passou".**

Escrevi um artigo destrinchando isso: quais métricas ficam de cada lado, o trabalho de classificar causa de falha que sustenta a divisão, os dois anti-patterns que encontrei (retry automático como maquiagem é o pior deles) e por que métrica que você não é dono não vira sua história — vira sua desculpa.

Link do artigo nos comentários 👇

E aí, na sua empresa: quem é o dono da falha de pipeline?

#DevOps #SRE #PlatformEngineering #CI_CD #Carreira #Jenkins
