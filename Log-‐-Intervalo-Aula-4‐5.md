# Dia 04/09
- Deixamos os testes das 400 tasks de training rodando novamente para cada modelo, para verificar se a proporção de acerto ainda continua a mesma, ou se existe um fator de "sorte" para a resolução de tasks pelos modelos.

# Dia 05/09
- Continuamos rodando as 400 tasks que ainda faltavam para o Gemma.
- Passamos horas tentando fazer slides manualmente no Canva, procurando encontrar algum balanceamento entre informação e objetividade, mas no fim, só não chegamos em uma conclusão forte.
- Voltamos a utilizar a IA para fazer os slides, focando em tornar o texto o mais resumido e bem estruturado o possível. Tentamos ao máximo corrigir os slides e deixá-los como os professores sugeriram, apesar de termos dificuldade em resumir o conteúdo. Esperamos ter conseguido, por agora.
- Tentamos criar 50 novas tasks com um gerador online (github), mas tivemos problemas com a API - parece que só funciona direito se for da OpenAI, ou, pelo menos, só a nossa não deu certo no momento mesmo. Enfim, isso leva tempo e não parece estar adaptado para poder salvar o que deu certo caso tenha dado erro, porque não salvou nada do que teoricamente foi gerado enquanto rodava, então abandonamos essa ideia, pelo menos por enquanto.
- Corrigimos os cálculos de tempo e de token comparativos entre os modelos para considerarem apenas as tasks com intersecção de acerto, isto é, que ambos modelos acertaram.
- Geramos as novas tasks a partir das transformações de tasks que os modelos erraram, com o intuito de verificar se eles ainda mantém uma proporção igual, ou se ela decai, para concluir se eles realmente erram as tasks que tinham dado como incorretas, ou se os erros são apenas decorrentes de fatores de sorte ou ruídos. Deixamos os testes rodando.

# Dia 06/09
- Continuamos rodando as tasks novas geradas pelas que os modelos erraram. O processo demora bastante porque algumas das chaves de API começaram a falhar bastante.

# Dia 07/09
- Ainda passamos o dia rodando as tasks anteriormente mencionadas. Como as chaves de API estão falhando bastante, o processo está bem lento. Talvez quando chegar a vez do Gemini, isso possa ser feito mais rapidamente.
- Enquanto as tasks rodam, corrigimos o Artigo, além da apresentação de slides, para tentar ao máximo seguir as críticas e observações feitas pelos professores. Caso não consigamos terminar de rodar as últimas tasks que estamos tentando, vamos apenas desistir de adicionar esse último ponto no trabalho e usaremos o que já temos agora.
- Devido a muitos erros com as chaves de API, vamos deixar para continuar rodando as tasks amanhã (e não durante a noite), já que elas só estavam retornando erros (de API).

# Dia 08/09
- As chaves ainda seguiram dando erro de API. Esse foi outro dia que acabamos não conseguindo rodar nenhuma task.

# Dia 09/09
- Acredito que minhas chaves voltaram ao normal, então retomamos com os testes das tasks.
- Os outros membros do grupo agora começaram a rodar as tasks com outras chaves de API pra tentar rodar os testes que ainda faltavam.

# Dia 10/09
- Por falta de tempo devido aos inúmeros erros com a API, descartamos os últimos testes (transformações para as tasks do dataset de treinamento que o modelo inicialmente errou) que faltavam, então não incorporamos na apresentação.
- Fizemos os últimos ajustes necessários e dividimos os slides da apresentação.