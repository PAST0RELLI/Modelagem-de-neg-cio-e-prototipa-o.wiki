
![Captura de tela 2024-04-09 134409](https://github.com/PAST0RELLI/Modelagem-de-neg-cio-e-prototipa-o/assets/126430809/ceb4bdd5-45e1-4205-b536-2f025cfdd9db)

=>Regras de Negócio                   
- R1: Um usuário deve ter no mínimo uma senha cadastrada.                  
- R2: A senha do usuário deve ser criptografada antes de ser armazenada.                     
- R3: O sistema deve monitorar violações de dados e notificar os usuários caso suas senhas sejam comprometidas.                     
- R4: O usuário deve ser capaz de gerar senhas fortes e exclusivas para cada conta.                          
- R5: O sistema deve permitir que o usuário defina uma categoria para suas senhas (opcional).                               
- R6: O sistema deve calcular a força da senha (opcional).                       

=>Padrões de Análise e Modificações               
 Entidade Relacionamento: Usado para definir as entidades, seus atributos e seus relacionamentos.              
 Agregação: Usado para modelar a relação "possui" entre Usuário e Senha.                        
 Composição: Não foi utilizada neste modelo.              
 Herança: Não foi utilizada neste modelo.              

=>Descrição Baseada em Casos de Uso:
 Caso de uso: Acessar conta online               
 Entidades envolvidas: Usuário, Senha                  
 Regras de negócio: R1, R2, R5                     
 Caso de uso: Gerar senha forte         
 Entidades envolvidas: Usuário, Senha             
 Regras de negócio: R4, R6                    

Prototipação:                                      

=>Telas e Navegabilidade

Tela 1: Login           
Elementos:             
Campo de texto para email           
Campo de texto para senha             
Botão "Entrar"                     
Link para "Esqueci minha senha"                      
Objetivo: Autenticação do usuário.                 

Tela 2: Home                     
Elementos:                         
Lista de senhas cadastradas                  
Botão "Adicionar nova senha"                    
Barra de pesquisa                             
Filtros por categoria (opcional)                          
Objetivo: Visualização e gerenciamento das senhas.             
![Sem título](https://github.com/PAST0RELLI/Modelagem-de-neg-cio-e-prototipa-o/assets/126430809/7207be3b-6e02-41b4-879c-bbaa41e40b1e)

Tela 3: Adicionar Senha                
Elementos:                          
Campo de texto para descrição                                     
Campo de texto para login               
Campo de texto para senha                           
Campo de texto para URL                         
Seletor de categoria (opcional)                              
Botão "Salvar"                     
Objetivo: Cadastro de uma nova senha.          

Tela 4: Editar Senha                    
Elementos:                
Mesmos elementos da tela "Adicionar Senha"               
Botão "Salvar"                
Botão "Excluir"                             
Objetivo: Edição de uma senha cadastrada.               

Navegação:                                  
O usuário pode navegar entre as telas através de um menu lateral ou botões de ação.                                 
A tela "Home" é a tela inicial do aplicativo.                                         