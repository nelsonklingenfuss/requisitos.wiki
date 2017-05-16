### Descrição
 Fazer cadastro de aluno

### Atores
1. Funcionários da secretaria 

### Pré-condições
1. Cadastro do responsável

### Fluxo Principal
1.  Iniciar o cadastro do aluno
2.  O sistema exibe os campos de cadastro:Nome; Responsável; Data de nascimento; CEP; Endereço; Telefone
3.  Preencher os campos e clicar em "incluir"
4.  Fazer a verificação dos dados de acordo com as regras
5.  Sistema valida as informações, se corretas e inclui novo aluno

### Fluxo alternativo
1.  Sistema verifica as informações a partir das regras
2.  Sistema não permite o cadastro de usuário com CPF já existente 
3.  O sistema exibe a mensagem "Aluno já existente, reveja as informações"
4.  O sistema retorna ao campo cadastro

### Estrutura de dados
## Alunos
* Nome
* Data de nascimento
* Responsável
* CEP
* Endereço
* Telefone

### Regras de negocio
(RN1)Valida as informações
* O sistema não pode permitir o cadastro de alunos com CPF já existente 