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