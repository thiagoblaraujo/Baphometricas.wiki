#Projeto Detalhado

## Diagrama


## Personas
Analista: Analista de Sistemas que deve realizar a medição (em Pontos de Função) de seus projetos.

## Definição da Arquitetura de Software
Para este trabalho, será utilizada a arquitetura MVC (Model-View-Controller), uma vez que a intenção é que o sistema seja um software livre que possa se adequar a várias empresas, sendo assim, alterações feitas no layout não afetam a manipulação de dados.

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
