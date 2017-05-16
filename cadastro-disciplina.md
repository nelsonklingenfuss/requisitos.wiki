### Descrição
Fazer cadastro de disciplina

### Atores
 1. Funcionário de secretaria

### Pré-condições
 1. Cadastrar Professores
 2. Cadastrar Curso

### Fluxo Principal
1.  Acessar pagina de cadastro
2.  Abrir área de cadastro
3.  Usuário cria nova categoria "Disciplina"
4.  Analisar requisição
5.  Usuário pressiona botão "incluir" para associar professor a disciplina
6.  Sistema analisa a requisição
7.  Usuário pressiona botão "incluir" para associar curso a disciplina
8.  Usuário salva informações
9.  Sistema analisa as informações e valida

### Fluxo Alternativos
1. validar a disciplina conforme a regra RN1
2. Exibir mensagem "Já existe uma disciplina com esse nome"

### Estrutura de dados
## Disciplina
* Nome
* Professor
* Curso
## Regra de negocio
(RN1)Validar o nome da disciplina
O sistema não permite a criação de disciplina com nome já existente