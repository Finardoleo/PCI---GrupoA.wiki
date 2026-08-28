# Dia 21/08
- Chegando em casa, utilizando o Antigravity, foi possível realizar um número incrivelmente maior de implementações e correções no código, sendo elas:
  - Utilização do 'Thinking Mode: High' para o reasoning dos modelos, e minimal para a formatação da resposta final; 
  - Por consequência da maior capacidade de raciocínio, padronização de uma formatação da resposta final, permitindo uma correção automática feita pelo próprio código; 
  - Tracking de tokens gastos para cada etapa do processo, e tracking do tempo de requisição da API; 
  - Separação dos dados em 5 diferentes pastas (agora .csv) em reasoning, tokens gastos, tempo dentro de cada etapa, taxa de acerto e grids; 
  - Modo de execução para todas as tasks disponíveis no data folder, garantindo atomicidade e a não reexecução de tasks já preenchidas;
  - Modo de execução de apenas tasks incorretas e/ou com dados insuficientes (para casos em que tenha dado algum erro durante a comunicação da API).
- Mais tarde, ainda com o Antigravity e seguindo uma lógica parecida com a dos vencedores do ARC-Prize para geração de novos problemas (usando transformações em 2D) foi desenvolvida uma função capaz de gerar novas tasks (cuja funcionalidade está descrita no README).
- Ainda é necessária a realização de mais testes sobre esses novos códigos gerados, mas, no momento, parecem estar de acordo.
- Em seguida, foi implementada a possibilidade de uma execução paralela para os problemas, com até 4 workers simultâneos diferentes usando API individuais, evitando o estouro de tokens máximo. Ainda não foi testado com calma a sua funcionalidade.
- Por fim, deixamos o PC ligado durante a noite para realizar um batch de teste com todas as tasks da pasta de "training".

# Dia 22/08
- Continuamos rodando as tasks, e decidimos reexecutar todas as que deram algum erro da API (em especial, por estouro de tokens) e as tasks que deram "INCORRECT", mas que no reasoning tinha "Insufficient Data" (tasks que teria possivelmente dado algum erro relacionado à API, e não ao pensamento do modelo), até que elas adquirissem um resultado final "INCORRECT" ou "CORRECT", sem "erros" (referentes a API).
- A partir das tasks em que o modelo atingiu uma resposta "CORRECT", criamos novas tasks em que ambos o input e o output foram rotacionados em 2D.
- Verificamos duas das tasks rotacionadas, escolhidas aleatoriamente, junto do Gemini Pro, e concluímos que a transformação de ROTAÇÃO foi realizada com sucesso pelo programa criado anteriormente.
- Por fim, deixamos o PC ligado durante a noite para realizar outro batch de teste, agora com todas as tasks da pasta de "New Tasks/Rotated" (tasks que o Gemma acertou, e que foram rotacionadas em 90°).

# Dia 23/08
- Continuamos rodando as tasks rotacionadas, e decidimos reexecutar todas as que deram algum erro da API (em especial, por estouro de tokens) e as tasks que deram "INCORRECT", mas que no reasoning tinha "Insufficient Data" (tasks que teria possivelmente dado algum erro relacionado à API, e não ao pensamento do modelo), até que elas adquirissem um resultado final "INCORRECT" ou "CORRECT", sem "erros" (referentes a API).

# Dia 24/08
- Terminamos de rodar as tasks rotacionadas, então começamos a rodar as novas tasks criadas com "reflexão"/"espelhamento" tanto no input quanto no output, novamente a partir das que o Gemma tinha inicialmente acertado.

# Dia 25/08
- Terminamos de rodar as tasks com "reflexão"/"espelhamento", então começamos a rodar as novas tasks criadas a partir de transformações mistas (cor, reflexão e/ou rotação) - podendo ser diferentes entre o input e o output, novamente a partir das que o Gemma tinha inicialmente acertado.

# Dia 26/08
- Mantivemos as tasks de "Merged" rodando, que ainda não haviam acabado.

# Dia 27/08
- Terminamos de rodar as tasks de "Merged" e, então, geramos conclusões e slides, além de gráficos, sobre os dados adquiridos nos resultados, para apresentar durante o Checkpoint da aula do dia seguinte.
## Nota
- Durante a última aula, duas alternativas foram levantadas no grupo para regular o output:
  - Utilizar uma segunda IA para formatar a resposta;
  - Alterar o prompt usado, tentando ajudar o modelo de alguma maneira;
- Os modelos, ao invés de enviar somente respostas formatadas, enviavam explicações, verificavam as próprias respostas e poluíam a resposta final. Assim, o output dos modelos acabava sendo livre, sem estruturas claras.
- Contudo, ao utilizar o modo High Thinking do Gemma, ele foi capaz de acertar a formatação em xml da resposta do grid (prediction) e da explicação (reasoning).