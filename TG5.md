## Componentes do sistema:
![image](https://github.com/PAST0RELLI/Modelagem-de-neg-cio-e-prototipa-o/assets/126430809/882f03eb-365d-406b-8a3b-61ee98c632c7)

***
 #  Descreva o motivo de um componente estar conectado a outro:

*  ### AppCliente:
  Interface:  IAPIBackend                                                                                                                           
  Motivo da Conexão: O AppCliente precisa se comunicar com o API Backend para realizar operações como login, armazenamento de senhas, geração de senhas fortes, etc. A interface IAPIBackend define os serviços que o API Backend oferece ao AppCliente.

*  ###   API Backend:

 Interface: IAPIBackend                                                                                                                                    
 Motivo da Conexão: O API Backend implementa a interface IAPIBackend, fornecendo os serviços que o AppCliente consome.                                   
 Interfaces Utilizadas: IGerenciamentoDeSenhas, IAutenticacao, IBancoDeDados, IMonitoramentoDeSeguranca .

* ###   IGerenciamentoDeSenhas:                                                                                                                       
 Para operações de gerenciamento de senhas (armazenar, recuperar, excluir senhas).                                            
 IAutenticacao: Para autenticar e autorizar usuários.                                                                
 IBancoDeDados: Para armazenar e recuperar dados persistentes, como senhas e informações de usuários.                                             
 IMonitoramentoDeSeguranca: Para monitorar violações de dados e alertar usuários.                          

*  ### Gerenciamento de Senhas:
Interface: IGerenciamentoDeSenhas                                                                                                         
Motivo da Conexão: Implementa a interface IGerenciamentoDeSenhas para fornecer serviços de gerenciamento de senhas ao API Backend.                          
Interface Utilizada: ICriptografia                                                                                                      
Motivo da Conexão: Para criptografar senhas antes de armazená-las e descriptografá-las quando necessário.                                                     

*  ### Autenticação e Autorização:
Interface: IAutenticacao                                                                           
Motivo da Conexão: Implementa a interface IAutenticacao para fornecer serviços de autenticação e autorização ao API Backend.                               
Interface Utilizada: ICriptografia                                                                                         
Motivo da Conexão: Para criptografar dados sensíveis durante o processo de autenticação.                                                               

*  ### Criptografia:
Interface: ICriptografia                                                                                                                            
Motivo da Conexão: Implementa a interface ICriptografia para fornecer serviços de criptografia ao Gerenciamento de Senhas e ao Autenticação e Autorização.                            

*  ### Banco de Dados:
Interface: IBancoDeDados
Motivo da Conexão: Implementa a interface IBancoDeDados para fornecer serviços de armazenamento e recuperação de dados persistentes ao API Backend.

*  ### Monitoramento de Segurança:
Interface: IMonitoramentoDeSeguranca                                                                                                           
Motivo da Conexão: Implementa a interface IMonitoramentoDeSeguranca para fornecer serviços de monitoramento de segurança e alertas de violações de dados ao API Backend.

*  ### Extensão de Navegador:
Interface: IAPIBackend                                                                                                                   
Motivo da Conexão: A Extensão de Navegador utiliza a interface IAPIBackend para acessar os serviços fornecidos pelo API Backend, como autopreenchimento de logins e recuperação de senhas.