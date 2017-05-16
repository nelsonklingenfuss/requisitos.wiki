### DESCRIÇÃO

1. Efetuar o cadastro de responsáveis

### ATORES
1. Funcionário da secretária

### FLUXO PRINCIPAL

1.  usuário inicia o cadastramento de responsável
2.  O sistema exibe os campos: Nome; CPF; RG; Número de conta bancaria; CEP; Endereço; Data de nascimento; Telefone
3.  Usuário deve preencher todos os campos e clicar no botão "incluir"
4.  Sistema verifica as informações conforme as regras de negócio
5.  O sistema valida as informações e inclui o novo responsável

### FLUXOS ALTERNATIVOS

1. O sistema verifica as informações conforme as regras de negocio
2. O sistema não permite o cadastramento de responsável com CPF já existente
3. O sistema exibe a mensagem " já existe alguém cadastrado com esses dados, por favor tente novamente"
4. O sistema retorna à página de campos

### ESTRUTURA DE DADOS
## Responsável

* Nome
* CPF
* RG
* Número da conta bancária
* CEP
* Endereço
* Data de nascimento
* Telefone

### REGRAS DE NEGÓCIO

(RN1)Validar informações
* O sistema não pode permitir o cadastro de um responsável com CPF já existente
(RN2)Informações Obrigatórias
* Sistema não permite o cadastro ser finalizado, sem os campos CPF, Nome, CEP, Endereço, Número de conta Bancária preenchidos