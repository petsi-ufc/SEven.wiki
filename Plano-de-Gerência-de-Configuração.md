# Histórico de Revisão

Data        | Versão | Descrição | Autor
------------|--------|-----------|-----------------------
27/09/2018  | 1.0    | Criação   | Fagner P. Silva

## 1. Introdução
Este documento tem como finalidade apresentar as políticas do projeto para controle de gerência de configuração.

## 2. Ferramentas 
O projeto utiliza das seguintes tecnologias/ferramentas. 

Ferramente | Versão    | Descrição
-----------|-----------|--------------------------------------------
Java       | 1.6 a 1.8 | Linguagem de programação utilizada 
Git        | 2.17.x    | Sistema de controle de versão
GitHub     |  -        | Gerenciamento de código e documentos
Postgres   | 9.X       | Banco de dados
Tomcat     | 7.0 a 8.5 | Servidor web java
Java JDK   | 1.8       | Pacote com utilitários para dev em java

As configurações inicias do projeto estão descritas no README, nele você pode acompanhar um pequeno tutorial para configurar o projeto.

## 3. Política de Monitoramento de Código
O monitoramento do código será feito a partir da seguinte política de branches:

![Politica de Branch](https://lh3.googleusercontent.com/DLSwAkSwh57-tNEdrBRHcjoNzEB_-I_VWtOiSIi9dOMa0Bx0IsqSfcLeoWsOJdbhY95FKsC-91GTf8eLFgEPCXsolnR0Qp8YgnbsSQ_M5vvc600GApJQmcstXph-orygouJDlXEZal7J9Pt6b_FTgBDygYlIjzZZU5Z7xUUmURKy5ge7Bi3Up8rM_3VZNOfWYV9BVcS_ik7LZzmmlsmp7D6SWq1Up6EBnHiNUpb_e_shw-kzt4nCh64q0VnXmJ9SY-2bcdZhaLG84aOKFBXKWVFq5vhcGmljteficwDc52Hj2ZCgikILajVPJFr8xeJUibm4Y_Ls0af30E9os1xpZq7jWPu64Jl_wcmD3hTQqQuNxDwWhIIsY7LwZutHt4OP1-XZiSYZBwt-ObVvCuDqrv-5AgS49xtdNnjgsOWKbE5yJQRWDvDDQuT5WJncN7OsXutr9v8zyKj8I8_R69WerlTh8xLth0cC_4xtvJfmnBZiXRV58Ow7vff9CLFZVbeBIrH-Zkz5uJX7Rd1SEmDBpq0d6kbJg08QqX1q2N8mdwI86pMLcrDSMTdvWNOlP2SY4axRkm3UM-92S-x81xhOA-9Tr6an3avDJa7aNWC2H0oRv9T0gPMG7Qone5q63CQ=w665-h267-no)

Seguindo a imagem apresentado de baixo para cima: cada desenvolvedor deve ter sua branch caso seja alocado 
para trabalhar em uma issue, o nome da branch deve seguir o padrão definido na seção 3.1. Terminado o trabalho, 
caso todos os testes tenham resultado positivo, o desenvolvedor solicita a revisão da branch para um outro desenvolvedor. Estando em perfeito estado, a branch deve ser acoplada à branch **develop**. A branch de **develop** deve ser integrada à branch **master**, após apresentar resultados posivitos nos testes finais. 
Por sua vez a branch **develop** somente será integrada a master na entrega das releases.

### 3.1. Padrões de Nomeação
  
Para nomeação de um branch utilize o seguinte padrão:
 
"issue-(id da issue)" → **EX:** *issue-15*

Para mensagens de commit: 

"[#(id da issue)] - (descrição)" → **EX:** *"[#15] - Atualização da classe pessoa"*





