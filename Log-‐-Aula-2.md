# Dia 21/08 
- Inicialmente, começamos fazendo o checkpoint da aula anterior.
- Esclarecendo possível dúvida, o aluno Luis entrou no nosso grupo nessa aula.
- Durante a aula, discutimos ideias e hipóteses sobre novas possíveis intervenções ou métodos a se usar. Consideramos usar uma DSL, mas no fim deixamos a ideia de lado porque precisaríamos treinar um modelo com ela para fazer uma real diferença, e não somente pedir para ela usar.
- Depois de algumas discussões, concluímos que manteremos o mesmo "método" de resolução dos problemas - pedir para um modelo pensar e gerar a resposta, e comparar o desempenho dos modelos entre si, mas iremos considerar novos parâmetros de comparação, como:
* Taxa de Acerto em problemas do ARC-AGI-1 já existentes;
* Gasto de Tokens por task;
* A partir do gasto de tokens, fazer uma análise do gasto energético, ou algum outro parâmetro físico (como "gasto de água", por exemplo); 
* Taxa de Acerto em problemas novos criados do zero (utilizando algum agente), que não estão previamente na internet - resultados de transformações geométricas (rotação, translação e reflexão) sobre os problemas já existentes.
- Assim, vamos ignorar o tempo gasto em task por modelo, já que não é factível rodarmos um modelo desses nas nossas máquinas, e o tempo de execução do código é muito afetado pelo tempo de conexão da própria API, gerando ruídos.