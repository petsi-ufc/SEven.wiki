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
Postgresql | 9.X       | Banco de dados
Tomcat     | 7.0 a 8.5 | Servidor web java
Java JDK   | 1.8       | Pacote com utilitários para dev em java

As configurações inicias do projeto estão descritas no README, nele você pode acompanhar um pequeno tutorial para configurar o projeto.

## 3. Política de Monitoramento de Código
O monitoramento do código será feito a partir da seguinte política de branches:

![Politica de Branch](https://lh3.googleusercontent.com/Ch6O0B36aMOnN-To_axrM7Q6WpTMK4b2G5f7FU6bqpDa7FEVkJ64E3DOaGdyQUhAc1ZIANuKPWa1Oc1eCypReL12CFw8T4d-8MNnhGfh3cs81XkkkJ7Sa9kAeTvLt-dnwtXXmQSG1P7VRjBTv4eJmMbLEgsTSukkeFj9r4PlhlQG3oZ_4YNpQjAUuCmK1T9s9YNVvLCS9Nenye2Mu4RgibKMqikWap_5E3qcpg3EwbLBPuhIQsDsQhkh8C9sTjyLs8J9S7obfhKxjwD-2n_s9ho5kfbV2FXwuWANu0Jl4st3sIM3h-pBbsTFM_amE_U-x_5omoSA9-Dozx81Dn-oA_EzQGTjmZ2FldPdtbYA8ArRi0for15w3NbeVeeMKC8HHSyWXui8UrP937QDSOkngt4AEF5Nw7_FuhLqcQZIGzBvnbNfOaa0AjFwRuJsFrbtwytAhLf8xZcreznVcyo1nsfRFDBYlgf-NjmfH13LdbEqE0FUBzSTP5osPTmQtMEUx3_VOenzr_wVoAidG8sl4-9vJj-DvxS_apER6koSFRBxkINBGFzKR5ij3o8C89KOKGg4DBaPSa_73lCxUDZzLeGfQVHNtgb6ZXzNzwF8L5PDC00nU5gyHqVW6tYys_U=w1224-h491-no)

Seguindo a imagem apresentado de baixo para cima: cada desenvolvedor deve ter sua branch caso seja alocado 
para trabalhar em uma issue, o nome da branch deve seguir o padrão definido na seção 3.1. Terminado o trabalho, 
caso todos os testes tenham resultado positivo, o desenvolvedor solicita a revisão da branch para um outro desenvolvedor. Estando em perfeito estado, a branch deve ser acoplada à branch **develop**. A branch **develop** deve ser integrada à branch **master**, após apresentar resultados posivitos nos testes finais. 
Por sua vez a branch **develop** somente será integrada a master na entrega das releases.

### 3.1. Padrões de Nomeação
  
Para nomeação de um branch utilize o seguinte padrão:
 
"issue-(id da issue)" → **EX:** *issue-15*

Para mensagens de commit: 

"[#(id da issue)] - (descrição)" → **EX:** *"[#15] - Atualização da classe pessoa"*





