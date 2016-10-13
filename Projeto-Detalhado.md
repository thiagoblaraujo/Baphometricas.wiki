#Projeto Detalhado

## Diagrama


## Personas
Analista: Analista de Sistemas que deve realizar a medição (em Pontos de Função) de seus projetos.

Empresa de Desenvolvimento de Software: Empresa que utilizará o sistema para contar seus projetos de desenvolvimento e manutenção de software.

Empresa Contratante: Empresa a qual presta-se serviço de software, utilizando o ponto de função para determinar o custo dos projetos.

Desenvolvedor: Responsável por desenvolver o sistema Baphométricas.

Analista de Teste: Responsável por testar o sistema Baphométricas para verificar a conformidade do sistema com o que é esperado.


## Definição da Arquitetura de Software
Para este trabalho, será utilizada a arquitetura MVC (Model-View-Controller), sendo assim, alterações feitas na camada de visão do usuário não afeta a manipulação de dados.

## Descrição da Tecnologia

O trabalho será feito utilizando a linguagem de programação orientada a objetos Java e o banco de dados PostgreSQL 9.
Os seguintes frameworks serão utilizados:
- JSF: especificação Java para a construção de interfaces de usuário baseadas em componentes para aplicações web. 
- RichFaces: permite enriquecer a camada visual e a iteração das telas, usado em aplicações web em conjunto com o JSF.
- Hibernate: facilitar a comunicação do Java (orientada a objetos) com o Banco de Dados (relacional).
- JUnit 4: realização dos testes.


## Telas do Sistema

Protótipo da tela de login:
![](https://github.com/thiagoblaraujo/Baphometricas/blob/master/Tela_login.jpg)

Protótipo da tela de Boas Vindas:
![](https://github.com/thiagoblaraujo/Baphometricas/blob/master/Tela_BoasVindas.jpg)


## Descrição dos Padrões de Projeto utilizados
Singleton: Padrão utilizado para conexão com o Banco, só permitindo uma instância.

DAO = Padrão utilizado para abstrair e encapsular os mecanismos de acesso a dados escondendo os detalhes da execução da origem dos dados.

Método Fábrica: Para a criação de objetos 
