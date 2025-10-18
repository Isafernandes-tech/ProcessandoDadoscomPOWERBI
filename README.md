# Projeto MySQL Azure & Power BI - Integração e Transformação de Dados

![Status](https://img.shields.io/badge/Status-Concluído-blue)
![MySQL](https://img.shields.io/badge/MySQL-Azure-orange)
![PowerBI](https://img.shields.io/badge/PowerBI-Transformação-green)

---

## 📖 Descrição do Projeto

O objetivo deste projeto era **integrar uma instância MySQL hospedada na Azure com o Power BI**, realizar a **limpeza e transformação dos dados** e preparar tabelas para análise e relatórios.  

Devido ao tempo muito curto para conclusão do curso, não foi possível executar todas as etapas na prática. Ainda assim, todas as fases do projeto foram compreendidas e documentadas aqui, mostrando o entendimento completo do fluxo de integração e transformação de dados.

---

## 🗂 Etapas do Desafio

As etapas previstas no desafio incluíam:

1. **Criação de instância MySQL na Azure**: configurar servidor, usuário e firewall para acesso seguro.  
2. **Criação do banco de dados**: utilizando a base disponível no GitHub, com tabelas de colaboradores, departamentos, projetos, etc.  
3. **Conexão ao banco via Cloud Shell e MySQL Workbench**: testar comandos SQL e consultar dados.  
4. **Integração com Power BI**: conectar a instância MySQL para importar e transformar os dados.  
5. **Transformação e limpeza dos dados**:
   - Revisar cabeçalhos e tipos de dados;  
   - Ajustar valores monetários para tipo double;  
   - Tratar valores nulos, especialmente em campos de gerentes (`Super_ssn`) e departamentos;  
   - Mesclar tabelas `employee` e `department` para associar colaboradores aos seus departamentos;  
   - Mesclar colaboradores com nomes de seus gerentes;  
   - Combinar nome e sobrenome em uma coluna única;  
   - Combinar departamento e localização para criar registros únicos;  
   - Eliminar colunas desnecessárias;  
   - Agrupar dados para análise de quantidade de colaboradores por gerente.  

---

## ⚡ Objetivo das Transformações

O principal objetivo das transformações era **garantir consistência, eliminar redundâncias e criar tabelas prontas para análise**.  
As mesclas e junções planejadas buscavam:  
- Facilitar relatórios no Power BI;  
- Preparar dados para um possível modelo estrela;  
- Criar tabelas combinadas de colaboradores, gerentes e departamentos, mantendo todas as relações importantes.  

Exemplo de query SQL que poderia ser utilizada para mesclar colaboradores com seus gerentes e departamentos:

```sql
SELECT e.employee_id,
       CONCAT(e.fname, ' ', e.lname) AS nome_colaborador,
       d.dname AS departamento,
       CONCAT(m.fname, ' ', m.lname) AS gerente
FROM employee e
LEFT JOIN employee m ON e.super_ssn = m.ssn
LEFT JOIN department d ON e.dno = d.dnumber;
🔹 Observações Importantes

A entrega é teórica, mas demonstra compreensão de todo o processo.

Explicações detalham como os dados seriam preparados e transformados para análise.

O foco foi mostrar entendimento das etapas de integração, transformação e modelagem, mesmo sem execução completa.

🛠 Tecnologias Previstas

MySQL 8.0+ (Azure)

Power BI Desktop

Cloud Shell da Azure

MySQL Workbench

💡 Autor

Isabelle Nascimento

📌 Conclusão

Este README descreve com clareza todas as etapas que seriam realizadas no projeto, incluindo integração com MySQL Azure, transformações no Power BI, limpeza e mesclas de dados, e preparação para análise.
Embora o tempo tenha sido insuficiente para a execução prática, ele demonstra total compreensão do fluxo e das técnicas aplicadas.

