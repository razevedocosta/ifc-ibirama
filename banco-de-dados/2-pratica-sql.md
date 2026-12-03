# 💻 Prática de SQL: Comandos SQL no MySQL

**Instituição:** Instituto Federal Catarinense (IFC) — Campus Ibirama  
**Disciplina:** Banco de Dados  
**Professor:** Prof. Msc. Rodrigo Azevedo  
**Ambiente:** MySQL 8.0+ / MariaDB (SQL Online — aba **MySQL** ou MySQL Workbench)

---

## 🎯 Objetivos da Atividade

Nesta lista prática, você irá executar operações fundamentais e intermediárias de manipulação e consulta de dados em **MySQL**:
1. **Inserção (`INSERT INTO`):** Cadastro de novos registros respeitando chaves primárias e estrangeiras.
2. **Atualização (`UPDATE`):** Modificação de registros pontuais e em lote com filtros condicionais.
3. **Deleção (`DELETE`):** Remoção segura de registros inativos ou sem vínculo histórico.
4. **Filtros e Ordenação (`WHERE`, `LIKE`, `ORDER BY`):** Refinamento e organização dos resultados.
5. **Agregação e Agrupamento (`COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`):** Extração de indicadores gerenciais.
6. **Junções (`INNER JOIN`):** Cruzamento de dados entre múltiplas tabelas relacionadas.

---

## 🛠️ Passo 0: Script Inicial (Criar Tabelas e Popular Dados)

Antes de iniciar os exercícios, abra o **SQL Online** (selecione **MySQL** no menu lateral) ou o **MySQL Workbench**, cole e execute o script completo abaixo para criar o banco de dados **Biblioteca IFC**:

```sql
-- Desativa temporariamente a checagem de FK para limpeza segura
SET FOREIGN_KEY_CHECKS = 0;
DROP TABLE IF EXISTS emprestimos;
DROP TABLE IF EXISTS livros;
DROP TABLE IF EXISTS leitores;
SET FOREIGN_KEY_CHECKS = 1;

-- 1. Tabela de Leitores
CREATE TABLE leitores (
    id_leitor INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    curso VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    ativo TINYINT(1) NOT NULL DEFAULT 1 -- 1 = Ativo, 0 = Inativo
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 2. Tabela de Livros
CREATE TABLE livros (
    id_livro INT PRIMARY KEY,
    titulo VARCHAR(120) NOT NULL,
    autor VARCHAR(80) NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    ano_publicacao INT NOT NULL,
    exemplares_disponiveis INT NOT NULL DEFAULT 1,
    CONSTRAINT chk_exemplares CHECK (exemplares_disponiveis >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 3. Tabela de Empréstimos
CREATE TABLE emprestimos (
    id_emprestimo INT PRIMARY KEY,
    id_leitor INT NOT NULL,
    id_livro INT NOT NULL,
    data_retirada DATE NOT NULL,
    data_devolucao DATE NULL, -- NULL significa que o livro ainda está emprestado
    multa DECIMAL(8, 2) NOT NULL DEFAULT 0.00,
    CONSTRAINT fk_emp_leitor FOREIGN KEY (id_leitor) REFERENCES leitores(id_leitor),
    CONSTRAINT fk_emp_livro FOREIGN KEY (id_livro) REFERENCES livros(id_livro)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Inserção de Leitores
INSERT INTO leitores (id_leitor, nome, curso, email, ativo) VALUES
(1, 'Mariana Alves', 'Informática', 'mariana@ifc.edu.br', 1),
(2, 'Lucas Ferreira', 'Administração', 'lucas@ifc.edu.br', 1),
(3, 'Gabriel Santos', 'Informática', 'gabriel@ifc.edu.br', 1),
(4, 'Sofia Costa', 'Vestuário', 'sofia@ifc.edu.br', 1),
(5, 'Rafael Nunes', 'Administração', 'rafael@ifc.edu.br', 0),
(6, 'Camila Ribeiro', 'Informática', 'camila@ifc.edu.br', 1);

-- Inserção de Livros
INSERT INTO livros (id_livro, titulo, autor, categoria, ano_publicacao, exemplares_disponiveis) VALUES
(10, 'Banco de Dados: Projeto e Implementação', 'Carlos Heuser', 'Tecnologia', 2019, 4),
(20, 'Engenharia de Software Moderna', 'Marco Tulio Valente', 'Tecnologia', 2020, 2),
(30, 'Clean Code (Código Limpo)', 'Robert C. Martin', 'Tecnologia', 2008, 0),
(40, 'Administração Geral e Pública', 'Idalberto Chiavenato', 'Gestão', 2016, 5),
(50, 'O Pequeno Príncipe', 'Antoine de Saint-Exupéry', 'Literatura', 1943, 3),
(60, 'Dom Casmurro', 'Machado de Assis', 'Literatura', 1899, 1);

-- Inserção de Empréstimos
INSERT INTO emprestimos (id_emprestimo, id_leitor, id_livro, data_retirada, data_devolucao, multa) VALUES
(101, 1, 10, '2026-11-01', '2026-11-08', 0.00),
(102, 1, 30, '2026-11-10', NULL, 0.00),
(103, 2, 40, '2026-11-02', '2026-11-15', 6.50),
(104, 3, 20, '2026-11-12', NULL, 0.00),
(105, 3, 10, '2026-11-14', '2026-11-20', 0.00),
(106, 4, 50, '2026-11-05', '2026-11-19', 10.00),
(107, 1, 20, '2026-11-18', NULL, 0.00);
```

> 💡 **Dica para MySQL Workbench:** Caso utilize o MySQL Workbench e receba o erro *Safe Update Mode (Error 1175)* nos comandos `UPDATE` ou `DELETE` sem chave primária, execute `SET SQL_SAFE_UPDATES = 0;` antes de rodar o comando.

---

## 📝 Lista de Exercícios Práticos

### 🔹 Bloco 1: Inserção (`INSERT INTO`)
1. **Cadastrar Novo Leitor:** Insira um novo leitor na tabela `leitores` com `id_leitor = 7`, nome `'Pedro Henrique'`, curso `'Vestuário'`, e-mail `'pedro@ifc.edu.br'` e status ativo (`1`).
2. **Cadastrar Novo Livro:** Insira o livro `id_livro = 70`, título `'Arquitetura Limpa'`, autor `'Robert C. Martin'`, categoria `'Tecnologia'`, ano `2017`, com `3` exemplares disponíveis.
3. **Registrar Novo Empréstimo:** Registre o empréstimo `id_emprestimo = 108` para o leitor `7` (`Pedro Henrique`) pegando o livro `70` (`Arquitetura Limpa`) na data `'2026-11-25'`, ainda sem data de devolução (`NULL`) e multa `0.00`.

### 🔹 Bloco 2: Atualização (`UPDATE`)
4. **Registrar Devolução:** O leitor `1` (`Mariana Alves`) devolveu o livro do empréstimo `102`. Atualize `data_devolucao` para `'2026-11-26'` e aplique uma `multa` de `4.00` nesse empréstimo.
5. **Reposição de Estoque:** Como o livro `30` (*Clean Code*) foi devolvido no exercício anterior, atualize `exemplares_disponiveis` da tabela `livros` somando `+ 1` exemplar para o `id_livro = 30`.
6. **Atualização em Lote com Filtro:** Aplique um desconto de **20%** (`multa = multa * 0.80`) em todos os empréstimos que possuem multa maior que `5.00`.

### 🔹 Bloco 3: Deleção (`DELETE`)
7. **Excluir Cadastro Inativo:** Exclua da tabela `leitores` todos os alunos que estão com status inativo (`ativo = 0`).
8. **Excluir Leitores sem Histórico:** Remova da tabela `leitores` qualquer leitor que **nunca realizou um empréstimo** (utilize subconsulta com `NOT IN` na tabela `emprestimos`).

### 🔹 Bloco 4: Filtros e Ordenação (`SELECT`, `WHERE`, `ORDER BY`)
9. **Ordenação Alfabética:** Liste o `titulo`, o `autor` e o `ano_publicacao` de todos os livros da categoria `'Tecnologia'`, ordenados por `titulo` em ordem alfabética crescente (`ASC`).
10. **Ordenação por Mais Recente:** Liste todos os livros que possuem pelo menos `1` exemplar disponível (`exemplares_disponiveis > 0`), ordenados do ano de publicação **mais recente para o mais antigo** (`DESC`).
11. **Busca Parcial (`LIKE`):** Liste os títulos e autores de todos os livros escritos por `'Robert C. Martin'` ou que contenham a palavra `'Dados'` no título.
12. **Empréstimos em Aberto:** Liste todos os registros da tabela `emprestimos` onde o livro ainda **não foi devolvido** (`data_devolucao IS NULL`).

### 🔹 Bloco 5: Contagem, Agregação e Agrupamento (`COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`)
13. **Contagem Total e Soma:** Em uma única consulta na tabela `livros`, exiba a quantidade total de títulos cadastrados (`COUNT`) e a soma total de exemplares físicos disponíveis (`SUM`).
14. **Agrupamento por Curso (`GROUP BY`):** Mostre quantos leitores ativos existem em cada `curso`, ordenando do curso com mais leitores para o com menos leitores.
15. **Agrupamento por Categoria:** Calcule a média do ano de publicação (`AVG(ano_publicacao)`) e o total de exemplares disponíveis (`SUM`) agrupados por `categoria` de livro.
16. **Filtro pós-agrupamento (`HAVING`):** Liste o `id_leitor` e a quantidade de empréstimos realizados por cada leitor, exibindo **apenas** os leitores que pegaram **2 ou mais livros** (`COUNT(*) >= 2`).

### 🔹 Bloco 6: Desafio Extra com Junção (`INNER JOIN`)
17. **Relatório Completo de Empréstimos:** Exiba o `id_emprestimo`, o `nome` do leitor, o `titulo` do livro e a `data_retirada` de todos os empréstimos realizados, ordenados pela `data_retirada` mais recente.

---

## 📤 Instruções de Entrega
* Salve todos os comandos SQL resolvidos em um arquivo chamado `resolucao_mysql_seu_nome.sql` e envie no **SIGAA**.

Ou, acesse <a href="https://script.google.com/a/macros/ifc.edu.br/s/AKfycbxLFuA6x7ehdiMch6umT6w6bB9gBnuRvd1R3ugGCL_uOQBFz39_kMHgIGEm5Ce5Rooq/exec">este link</a> e preencha dentro do formulário disponível.