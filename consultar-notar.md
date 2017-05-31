DESCRIÇÃO

Permite a consulta de notas já publicadas de trabalhos e provas

ATORES

Professor
PRÉ-CONDIÇÕES

Cadastro de aluno
Cadastro de professor
Cadastro de turma
Cadastro de disciplina
FLUXO PRINCIPAL

Usuário entra no sistema de avaliações
O sistema verifica o ID do professor
O sistema Verifica a disciplina associada
O usuário entra nas turmas e seleciona o aluno
O sistema verifica a seleção
o usuário seleciona a avaliação ou trabalho
O sistema verifica a seleção
O usuário verifica os dados digitados
O usuário sai do sistema
O sistema verifica a integridade das notas
o sistema exibe a mensagem "Código da consulta armazenado"
FLUXOS ALTERNATIVOS

Não existe o trabalho ou prova
o usuário seleciona a avaliação ou trabalho
O sistema verifica a seleção
O sistema exibe a mensagem "Essa atividade não existe ou não foi realizada"
O sistema volta a tela inicial
Aluno inexistente ou inválido
O usuário entra nas turmas e seleciona o aluno
O sistema verifica a seleção
O sistema exibe a mensagem "O aluno não existe ou é inválido"
O sistema retorna a tela inicial
ESTRUTURA DE DADOS

Nome do aluno
Nome do professor
Disciplina
Turma
Avaliações
Código de consulta
REGRAS DE NEGÓCIO

-(RN1)O sistema não deve permitir a consulta de uma nota de uma atividade que não existe -(RN2)O sistema não deve permitir a consulta das notas de uma aluno que não existe ou é inválido