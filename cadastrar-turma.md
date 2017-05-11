DESCRIÇÃO

Efetuar o cadastro de turmas no sistema

ATORES

Secretária
PRÉ-CONDIÇÕES

Cadastro de curso
Cadastro de disciplina
FLUXO PRINCIPAL

Usuário acessa o cadastro de turmas
Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro)
Usuário seleciona opção "INCLUIR"
Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA
Usuário preenche todos os campos e clica em "SALVAR"
Sistema valida as informações de acordo com as regras: RN1, RN2
Sistema exibe mensagem de sucesso "Turma salva com sucesso"
FLUXOS ALTERNATIVOS

Nome da turma duplicado

Sistema valida regra de negócio RN1
Sistema exibe mensagem "Já existe turma com o mesmo nome"
ESTRUTURA DE DADOS

TURMA

NOME
TURNO
CURSO
DISCIPLINA
ANO LETIVO
REGRAS DE NEGÓCIO

(RN1) Validar o nome da turma

O sistema não deve permitir o cadastro de turma com um nome já existente
(RN2) Validar a duplicidade de curso/ano/disciplina

O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso