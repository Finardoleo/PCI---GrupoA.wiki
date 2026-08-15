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
