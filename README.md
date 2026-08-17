# 🗄️ Maximiano Corporation - Banco de Dados Relacional em MySQL

Meu primeiro projeto prático de modelagem e consulta de dados relacionais desenvolvido para gerenciar funcionários, departamentos, fornecedores e compras na empresa fictícia **Maximiano Corporation**.

---

## 📌 Estrutura do Banco de Dados

O banco é composto por 4 tabelas interligadas através de Chaves Primárias (`PRIMARY KEY`) e Estrangeiras (`FOREIGN KEY`):

- **`Funcionarios`**: Cadastro de colaboradores (Nome, E-mail, Idade, Cidade, Estado).
- **`Departamento`**: Alocação de cargos e hierarquia vinculados aos funcionários.
- **`Fornecedores`**: Empresas parceiras e seus respectivos estados.
- **`item_pedido`**: Registro de ordens de compra, quantidades e preços unitários.

---

## 🛠️ Tecnologias e Recursos Utilizados

- **SGBD:** MySQL 8.0 / MySQL Workbench
- **Recursos SQL:**
  - Definição de Estrutura (`CREATE TABLE`, `DECIMAL`, `AUTO_INCREMENT`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`).
  - Manipulação de Dados (`INSERT INTO`, `UPDATE`).
  - Consultas Avançadas (`INNER JOIN`, `LEFT JOIN`, `LIKE`, `CONCAT`, Cálculos de Campos Derivados).

---

## 📊 Consulta Principal (Unindo as 4 Tabelas)

```sql
SELECT 
    i.id_pedido,
    i.Produto,
    i.Quantidade,
    i.Preco_Unitario,
    (i.Quantidade * i.Preco_Unitario) AS Soma_total,
    f.Nome_fornecedor,
    func.Nome AS Funcionario_Responsavel,
    d.Cargo
FROM item_pedido i
INNER JOIN Fornecedores f ON i.id_fornecedor = f.id_fornecedor
INNER JOIN Funcionarios func ON i.Ordem_de_Compra LIKE CONCAT('%', func.Nome, '%')
INNER JOIN Departamento d ON func.Nome = d.Nome;
