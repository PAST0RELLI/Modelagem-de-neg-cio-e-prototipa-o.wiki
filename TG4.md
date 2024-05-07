 # Diagrama de sequência:
![image](https://github.com/PAST0RELLI/Modelagem-de-neg-cio-e-prototipa-o/assets/126430809/186e511b-912b-4bdf-819e-3323e1f9bbd7)

***
# Padrões GRASP:
1. Usuário:
* Responsabilidade: Fornecer suas credenciais (e-mail e senha) para autenticação.
* Motivo: O usuário é a fonte das informações necessárias para autenticar e acessar sua conta online. Ele fornece essas informações por meio da interface do usuário.
2. Controlador:
* Responsabilidade: Coordenar o fluxo de interação entre o usuário e o sistema, processando as solicitações do usuário e coordenando as ações necessárias.
* Motivo: O controlador é responsável por receber as entradas do usuário (credenciais e ação de acessar) e coordenar as operações do sistema, como verificar as credenciais e direcionar o usuário para a página de login da conta online.
3. Sistema:
* Responsabilidade: Verificar as credenciais fornecidas pelo usuário, direcionar o usuário para a página de login da conta online e autenticar o usuário com segurança.
* Motivo: O sistema é responsável por processar as solicitações do usuário, garantindo a segurança e a integridade das informações durante o processo de autenticação e acesso à conta online.
4. Interface de Usuário (UI):
 * Responsabilidade: Capturar as entradas do usuário (e-mail, senha e ação de acessar) e exibir informações relevantes para o usuário.
 * Motivo: A interface de usuário é responsável por fornecer uma maneira intuitiva e eficaz para que o usuário interaja com o sistema, capturando suas entradas e exibindo feedbacks adequados.
5. Informação (Credenciais):
* Responsabilidade: Armazenar as credenciais dos usuários com segurança e verificar sua autenticidade durante o processo de login.
* Motivo: A informação das credenciais é central para o processo de autenticação. É necessário garantir que essas informações sejam armazenadas e verificadas com segurança para proteger a conta do usuário.

***
# Descrição dos padrões:
Aplicado no contexto do caso de uso "Acessar conta online" do sistema de gerenciamento de senhas e explicar como foram aplicados e o motivo de sua utilização:

1. Padrão Controlador (Controller):
* Aplicação: O padrão Controller foi aplicado atribuindo a responsabilidade de coordenar o fluxo de interação entre o usuário e o sistema ao objeto Controlador.
* Motivo de Utilização: O Controlador atua como um intermediário entre a interface do usuário e o restante do sistema, recebendo as entradas do usuário (como credenciais e ação de acessar) e coordenando as operações necessárias no sistema, como verificação de credenciais e direcionamento do usuário para a página de login da conta online. Isso promove um baixo acoplamento entre os componentes do sistema, facilitando a manutenção e evolução do código.
2. Padrão Especialista na Informação (Information Expert):
* Aplicação: O padrão Information Expert foi aplicado atribuindo a responsabilidade de verificar as credenciais do usuário e autenticá-lo com segurança ao objeto Sistema.
* Motivo de Utilização: O Sistema possui as informações necessárias para autenticar o usuário (as credenciais armazenadas) e é especialista na verificação da autenticidade dessas credenciais. Isso promove a coesão ao agrupar responsabilidades relacionadas em um único objeto, facilitando a manutenção e evolução do sistema.
3. Padrão Interface de Usuário (UI):
* Aplicação: O padrão UI foi aplicado atribuindo a responsabilidade de capturar as entradas do usuário (como e-mail, senha e ação de acessar) e exibir informações relevantes ao objeto Interface de Usuário.
* Motivo de Utilização: A Interface de Usuário é responsável por fornecer uma interface intuitiva e eficaz para que o usuário interaja com o sistema. Ela captura as entradas do usuário e fornece feedbacks adequados, facilitando a interação do usuário com o sistema.
4. Padrão Informação (Credenciais):
* Aplicação: O padrão Informação foi aplicado atribuindo a responsabilidade de armazenar as credenciais dos usuários com segurança e verificar sua autenticidade durante o processo de login ao objeto Informação.
* Motivo de Utilização: A Informação das credenciais é central para o processo de autenticação. Ao atribuir a responsabilidade de gerenciar as credenciais ao objeto Informação, garantimos que essas informações sejam armazenadas e verificadas com segurança, protegendo a conta do usuário contra acesso não autorizado.                                                                                                                 

`Ao aplicar esses padrões GRASP, conseguimos distribuir adequadamente as responsabilidades entre os objetos do sistema, promovendo um design coeso, flexível e de fácil manutenção. Isso facilita a compreensão do sistema e sua evolução ao longo do tempo.`