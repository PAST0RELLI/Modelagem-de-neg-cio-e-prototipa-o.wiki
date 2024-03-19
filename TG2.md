![](file:///C:/Users/gabri/Downloads/TG2.jpg)
=>Relacionamentos
-Usuário possui várias senhas:
Cardinalidade: 1:N
Atributo na tabela Senha: Usuário_id (chave estrangeira)
-Senha pode ser afetada por várias violações de dados:
Cardinalidade: N:N
Tabela associativa: Senha_Violacao_Dados
Atributo: Senha_id (chave estrangeira)
Atributo: Violacao_dados_id (chave estrangeira)
=>Regras de Negócio
- R1: Um usuário deve ter no mínimo uma senha cadastrada.
- R2: A senha do usuário deve ser criptografada antes de ser armazenada.
- R3: O sistema deve monitorar violações de dados e notificar os usuários caso suas senhas sejam comprometidas.
- R4: O usuário deve ser capaz de gerar senhas fortes e exclusivas para cada conta.
- R5: O sistema deve permitir que o usuário defina uma categoria para suas senhas (opcional).
- R6: O sistema deve calcular a força da senha (opcional).
=>Padrões de Análise e Modificações
- Entidade Relacionamento: Usado para definir as entidades, seus atributos e seus relacionamentos.
- Agregação: Usado para modelar a relação "possui" entre Usuário e Senha.
- Composição: Não foi utilizada neste modelo.
- Herança: Não foi utilizada neste modelo.
=>Descrição Baseada em Casos de Uso
- Caso de uso: Acessar conta online
- Entidades envolvidas: Usuário, Senha
- Regras de negócio: R1, R2, R5
- Caso de uso: Gerar senha forte
- Entidades envolvidas: Usuário, Senha
- Regras de negócio: R4, R6