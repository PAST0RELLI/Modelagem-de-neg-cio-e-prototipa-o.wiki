
1. Requisitos Funcionais:                                           

 Casos de Uso:                              

=>Acessar Conta Online:                                    
 Ator: Usuário                                            
 Pré-condições:                                           
  -Usuário possui conta no sistema.                      
  -Usuário possui a senha da conta.                           
 Fluxo de eventos:                                                   
  -Usuário informa e-mail e senha.                     
  -Sistema valida credenciais.                                  
  -Sistema autentica usuário e o direciona à conta online.                         
 Pós condições:                                         
  -Usuário autenticado e acessa conta online.                       

=>Armazenar Senha:                  
 Ator: Usuário        
 Pré-condições:                      
  -Usuário autenticado no sistema.                    
 Fluxo de eventos:                               
 -Usuário informa dados da senha (descrição, login, senha, URL, categoria).                     
 -Sistema valida dados da senha.                     
 -Sistema criptografa senha e a armazena no banco de dados.                          
 -Sistema informa ao usuário sobre o sucesso da operação.                        
 Pós condições:                              
 -Senha armazenada com segurança no sistema.                                

=>Gerar Senha Forte:                                   
 Ator: Usuário                               
 Pré-condições:                        
 -Usuário autenticado no sistema.                                                  
 Fluxo de eventos:                                         
 -Usuário informa descrição da senha e quantidade de caracteres.                 
 -Sistema gera senha forte e aleatória.               
 -Sistema informa a senha gerada ao usuário.                     
 Pós condições:                               
 -Usuário obtém senha forte e aleatória.                                 

 =>Monitorar Violações de Dados:                                           
 Ator: Sistema                        
 Pré-condições:                                  
 -Sistema conectado à internet.                  
 Fluxo de eventos:                      
 -Sistema monitora violações de dados em tempo real.                                
 -Sistema verifica se as senhas dos usuários foram comprometidas.                                   
 -Se uma senha for comprometida, o sistema notifica o usuário por email.                   
 Pós condições:                                    
- Usuários são notificados caso suas senhas sejam comprometidas.                           

=>Gerenciar Categorias:                       
 Ator: Usuário                                             
 Pré-condições:                                      
 -Usuário autenticado no sistema.                   
 Fluxo de eventos:                                                       
 -Usuário pode criar, editar e excluir categorias.                                          
 -Usuário pode associar categorias às suas senhas.                                   
 Pós condições:                             
 -Usuário pode organizar suas senhas em categorias.

=>Visualizar Histórico de Acessos:                            
 Ator: Usuário                                                
 Pré-condições:                              
 -Usuário autenticado no sistema.                                            
 Fluxo de eventos:                           
 -Usuário pode visualizar data, hora e IP de cada acesso à sua conta.                    
 Pós condições:                                                                           
 -Usuário pode monitorar os acessos à sua conta.                      
 
=>Funcionalidades Adicionais:                 
 -Integração com navegadores para autopreenchimento de logins.                     
 -Importação e exportação de senhas.                                            
 -Controle de acesso granular para diferentes tipos de usuários (administradores, usuários padrão, etc.).                             
 -Relatórios de atividades e auditoria.                                          

 2.Requisitos Não Funcionais:                
 
 =>Desempenho:                          
 -Sistema capaz de armazenar e gerenciar um grande número de senhas.                           
 -Autenticação rápida e eficiente dos usuários.                                 
 -Geração de senhas fortes e aleatórias em tempo real.                           
 -Monitoramento de violações de dados em tempo real.                                   
 -Notificação rápida dos usuários sobre violações de dados.                             

=>Segurança:                             
 -Armazenamento criptografado das senhas no banco de dados.                            
 -Técnicas robustas de autenticação e autorização.                        
 -Proteção contra ataques cibernéticos.                           
 
=>Usabilidade:                            
 -Interface amigável e intuitiva.                                       
 -Facilidade de uso para usuários de todos os níveis de conhecimento técnico.                                            

=>Acessibilidade:
-Acessibilidade para pessoas com deficiência.
