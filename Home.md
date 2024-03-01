A análise de dados em redes sociais faz possível extrair informações importantes dos meios socioculturais e políticos, onde podem ser construídas grandes observações sobre o comportamento da sociedade e movimentos que indiquem uma nova conduta social. Com este trabalho, temos o estudo do crescimento do interesse em política no Brasil. 

A coleta de 2.5 milhões de tweets foram feitas através da ferramenta SNScraper.

Para tratamento dos dados, foram removidas as ambiguidades, retweets, feita a tokenização, remoção das stop-words e indexação da base de dados. Foram gerados bigramas e trigramas para, caso preciso, entender um pouco do contexto de cada palavra. 
Para visualização dos dados foram geradas nuvem de palavras e gráficos de série temporal.

![Nuvem de palavras dos tweets capturados de 07-11-2012.](https://github.com/mateussotero/AnaliseDeDados-Twitter/blob/main/nuvem%20de%20palavras.jpg)

![Série temporal do quantitativo de tweets capturados de 2012 a 2023.](https://github.com/mateussotero/AnaliseDeDados-Twitter/blob/main/serie%20temporal.jpg)

Gráfico criado através da biblioteca matplotlib, onde é possível identificar um aumento no volume de tweets relacionados a política a cada ano. Também vemos alguns picos na quantidade de tweets em períodos isolados que possivelmente tem correlação com eventos políticos de relevância no país no determinado momento em questão. A visualização dada por este gráfico sugestiona a solidez da base extraída, a quantidade e qualidade dos dados obtidos, trazendo sustentação para o trabalho aqui proposto.

Na análise foi observado o estudo do dia com maior outlier em cada ano para uma possível correlação com eventos relacionados à política no país que justifique o crescimento na quantidade de tweets no dia.

Em resumo, os dados levantados neste estudo sugerem que os usuários estão cada vez mais atentos às notícias sobre política, aumentando o engajamento na rede social e que houve um aumento considerável ao longo dos anos do interesse em política pelos usuários brasileiros da rede social.

![Evolução anual da quantidade de tweets acumulados por ano.](https://github.com/mateussotero/AnaliseDeDados-Twitter/blob/main/evolu%C3%A7%C3%A3o%20da%20quantidade%20de%20tweets.jpg)