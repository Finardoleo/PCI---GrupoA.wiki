# Dia 14/08
## Gabriel
- Em casa, conectei novamente os ambientes de trabalho necessários, corrigindo os que não estavam funcionando no laboratório.
- Depois, utilizei o Copilot, ainda com GPT-5 mini, para criar a baseline funcional. Prompt inicial usado:
> I want to create a solver for ARC-AGI-1 problems in python. I want to have two options - one to solve a single task, and another for a batch of tasks on a .txt file. I want you to use Gemma 4, with a Google Gemini API (that I will input on a .env file). All tasks are listed in the data folder, which are formated in JSON files. I want you to divide functions in a main, solver, llmhandler and all that you deem necessary. I also want you to output, as well as the grid, the reasoning behind that. At last, I want you to check the correct answers.
- Depois de vários prompts tentando corrigir, ainda tive estrondosa dificuldade pra fazer o código que o Copilot gerou funcionar. O maior desafio até aqui foi conectar com a API do Google AI Studio. 
- Depois de pedir para o Gemini Pro corrigir a estrutura da função da requisição da API, ele encontrou, finalmente, o nome correto da API. Finalmente a conexão com a API foi estabelecida, mas ainda houve erros.
- Após a conexão ser feita, rodar o programa ainda estava retornando uma saída incorreta - o "Reasoning" não estava bem definido, e o output do grid da task era incorreto.
- Mesmo realizando inúmeras tentativas de correção, até mesmo pedindo ajuda para o Gemini Pro (para arrumar o código), ainda não foi possível de chegar em uma solução - a IA continua entregando outputs incorretos para as tasks.
- Passado um tempo, pedi para que o Gemini Pro refizesse o código (com base no que já existia), e ele fez uma nova versão, inclusive gerando mais de um grid e pegando a saída de maior consenso, e ainda assim o output gerado estava incorreto.
- Depois de mais um tempo tentando corrigir, ao pegar a saída "raw" do modelo, percebi que o Reasoning por trás da solução está correta, ele só está errando na hora de gerar o Output/grid/JSON, aparentemente.
- Fiz upload de tudo o que eu fiz para o Github.
- Parei por aqui. Continuarei outro dia.

# Dia 17/08
## Gabriel
- Decidi recomeçar o baseline do 0, com ajuda do Gemini Pro desde o início. Acredito que ele estava conseguindo me ajudar a fazer o que eu pedia, mas estava sendo "segurado" pelo mau código do Copilot (GPT-5 mini). Agora, o prompt que decidi usar foi bem mais completo, segue:
> I want to create a solver for ARC-AGI-1 problems in python. I want to have two options - one to solve a single task, and another for a batch of tasks on a .txt file. I want you to use Gemma 4 31B (that is called GEMMA_MODEL=gemma-4-31b-it), with a Google Gemini API (that I will input on a .env file) - so send the task for Gemma to solve it. All tasks are listed in the data folder, which are formated in JSON files and is divided in two folders - training and evaluation - which, for this purpose, will act as the same. I have uploaded an example to you.  I want you to divide functions in a main, solver, llmhandler and all that you deem necessary. I also want Gemma to output, as well as the final grid, the reasoning used to get that. At last, I want you to check the correct answers. I want every request to have a 15 second delay between them, so that it doesn't overload it. You can also use a majoritary voting system - the same task has 3 requests, and the most voted answer is chosen. 
>Lastly, I want you to always output the data obtained in a spreadsheet containing: 
>- in the first column, the tasks evalueted 
>- in the first row of each of the next columns, the model used (which I will switch Gemma later)
>- for each of the next rows, if it got the correct task answer (can be like a colour or text "CORRECT", you choose based on which visualization would be better) and the reasoning behind it
>
>For every time I run the script, I want to have the option to create a new file with that data, or to append the new data to an already existing file (it can be done using the same name, or whatever you deem best).
>
>I think that sums it up, if you have any doubts about design choice, you can ask me and then we'll make the necessary changes
- Então, continuei adicionando mais informação:
> For a tie, just choose the first one. Next, I want you to create the README for the project, also containing the two steps for the commands you just told me, and put in the README file how to download the requirements (and the step by step that someone need to do in their machine, like filling the .env - you can also create a .envexample)
- Depois de bastante tempo, mesmo recomeçando completamente, o Gemini Pro ainda teve extrema dificuldade de fazer a conexão com a API funcionar.
- Após mais tempo ainda, percebi que aparentemente a API que eu estava usando era quem não estava mais funcionando - ao criar uma nova o problema foi arrumado.
- O programa parecia ter exatamente o mesmo problema do anterior - a parte do reasoning estava funcionando corretamente, mas o código ainda não estava conseguindo corrigir automaticamente (dava erro no parsing do JSON).
- Então, o Gemini fez algumas mudanças e novas correções. Ao rodar o "novo" código, ele finalmente deu certo, retornando o grid correto, o status "True" e editando a planilha.
- Ainda é necessário fazer algumas leves correções na escrita à planilha, já que ele só está escrevendo o status, esquecendo de escrever o reasoning e o modelo a qual pertence aquela coluna, mas finalmente uma das execuções deu certo.
- Por hoje vou parar, mas amanhã pretendo corrigir essa questão.

# Dia 18/08
## Gabriel
- Seguindo de onde parei, corrigi outros pequenos problemas que ainda estavam acontecendo, adicionei uma flag pra poder "desabilitar" a votação tripla (para acelerar o debugging) e comecei a tentar rodar em batches, pra ver se tudo funcionava de acordo.
- Mesmo assim, o maior problema continuou sendo verificar se a resposta estava correta - o modelo simplesmente, por nada no mundo, gera uma saída padronizada e formatada, independentemente de quantas vezes ou como eu pedisse isso.
- Depois de rodar vários e vários testes e perceber que em, basicamente, todos eles o modelo acertava no reasoning E no grid final, mas o código não conseguia conferir/validar a resposta, pela falta de padronização, decidi que a melhor opção seja só guardar a mensagem crua da IA mesmo, e não se ela acertou ou não. Imagino que, depois, podemos enviar os dados para um modelo dedicado para isso, como o próprio Gemini Pro, para os analisar e tirar conclusões.
- A ideia de usar o Gemini Pro para avaliar e corrigir os dados funcionou, e ele ainda deu um resumo por trás do reasoning que o modelo usou. O problema agora em si vira que o modelo está gastando tokens demais girando em torno da resposta, mas nunca dando uma resposta de fato - ele fica checando e checando as mesmas coisas. Uma tentativa agora vai ser a de aumentar os tokens, mas ainda há de se testar outros casos com as novas mudanças.
- Mesmo assim, parece que deu exatamente o mesmo problema. Felizmente, agora a "única"/principal barreira está sendo justamente a capacidade do modelo/uso de tokens máximos, então o código e a ideia de pedir para o Gemini Pro avaliar os dados funcionam, ao menos.
- Por aqui precisei parar, mas acho que o próximo passo é começar a testar aumentar o número de tokens e/ou iniciar os testes com os outros modelos.
- Felizmente, como um último teste, parece que ter aumentado os tokens máximos ajudou consideravelmente.

# Dia 19/08
## Gabriel
- Rodei mais um batch de testes no lab, os quais servirão para compararmos entre os resultados dos modelos.
- Como havia esquecido de colocar um tracking de tempo (que fazia parte do nosso objetivo), esses testes, no fim, terão de ser refeitos.
- Depois da nova adição do timer pelo Leo, coloquei para o código gravar o dado na planilha final e, depois, rodei alguns dos testes pro primeiro modelo (baseline).

# Dia 19/08 II
- Implementação de tracking de time da LLM em task singular, nenhum problema, resolução com um prompt.
- Tentativa de implementação de precisão (taxa de acertos da LLM) em task singular, implementação problemática, debugs junto ao copilot, após muitas tentativas não houve sucesso, precisão é dada em 0.0% o que não corresponde aos dados.
- Aparente causa dos problemas: LLMs não dando output correto no estágio 2.
- Aparentemente o parser capta a grid de input menor de 2x2 ao inves da grid de output 6x6.
- Problema resolvido .
- Verificar agora para testes em batch.
- Modo batch parece funcional.

# Dia 20/08
## Gabriel
- Rodei o segundo batch de testes no lab, agora para o modelo "gemma-4-26b-a4b-it". Acredito que o próximo modelo que formos usar tenha que, talvez, ser um relativamente melhor que o do baseline, mas podemos limitar os tokens para compensar.
- Chegando em casa, rodei o terceiro (para o modelo gemini-3.5-flash-lite) e quarto (para o mesmo modelo gemini-3.5-flash-lite, mas com metade dos tokens máximos) batches de testes e mandei para o Gemini Pro analisar a planilha e retornar uma com apenas as tasks, os modelos, "Incorreto"/"Correto" e um resumo da comparação dos reasonings para determinada task.
- Por fim, pedi para o Gemini me gerar um código que pudesse criar um gráfico com os dados que eu passei e salvei a imagem no repositório.
- Com os resultados dos testes, a análise e correção deles por parte do Gemini Pro e o gráfico, acredito termos dados o suficiente para trazermos para a aula de amanhã.

# Dia 20/08 II
- Diversos testes usados para testar de forma extensiva os mecanismos de validação de resposta.
- Resultados inconclusivos.
- LLMs insistem em não prover suas respostas de forma formatada.
- Até o momento não existe meio de codificar um parser capaz de ler com exatidão as respostas.