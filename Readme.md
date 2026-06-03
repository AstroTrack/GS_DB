# AstroTrack - Sistema de Monitoramento Logístico via Satélite

## Sobre o Projeto

O **AstroTrack** é uma solução desenvolvida para a **Global Solution 2026/1 da FIAP**, na disciplina **Mastering Relational and Non-Relational Database**.

O projeto tem como objetivo realizar o monitoramento de veículos e cargas em regiões com pouca ou nenhuma cobertura terrestre, utilizando comunicação via satélite para garantir rastreabilidade, segurança e visibilidade das operações logísticas.

A proposta está alinhada ao tema da Global Solution, **Economia Espacial**, demonstrando como tecnologias espaciais podem contribuir para a otimização do transporte e da logística.

---

## Objetivos

- Monitorar viagens em tempo real através de comunicação via satélite;
- Registrar checkpoints de localização dos veículos;
- Gerenciar clientes, motoristas e veículos;
- Controlar viagens e alertas operacionais;
- Automatizar processos utilizando PL/SQL;
- Demonstrar modelagem relacional e não relacional aplicadas ao mesmo contexto de negócio.

---

## Arquitetura do Banco de Dados

O banco de dados foi modelado utilizando Oracle Database e contém as seguintes entidades:

- **AT_CLIENTES**
- **AT_MOTORISTAS**
- **AT_VEICULOS**
- **AT_VIAGENS**
- **AT_CHECKPOINTS**
- **AT_ALERTAS**
- **AT_SATELITES**
- **AT_USUARIOS_SISTEMA**

### Principais Relacionamentos

- Um cliente pode possuir várias viagens;
- Um motorista pode realizar várias viagens;
- Um veículo pode participar de diversas viagens;
- Uma viagem pode possuir diversos checkpoints;
- Uma viagem pode possuir diversos alertas;
- Um satélite pode registrar múltiplos checkpoints.

---

## Estrutura do Projeto

```text
AstroTrack/
│
├── Documentacao/
│   ├── AstroTrack_Documentacao.pdf
│   ├── DER.png
│   ├── Modelo_Relacional.png
│   └── Modelo_NoSQL.json
│
├── SQL/
│   └── AstroTrack_Banco_Dados.sql
│
└── README.md
```

---

## Tecnologias Utilizadas

- Oracle Database
- Oracle SQL Developer
- Oracle SQL Data Modeler
- SQL
- PL/SQL
- JSON (Modelagem NoSQL)

---

## Funcionalidades Implementadas

### Banco Relacional

- Modelagem Conceitual (DER)
- Modelo Relacional
- Dicionário de Dados
- DDL (Data Definition Language)
- DML (Data Manipulation Language)

### Programação PL/SQL

- Procedures
- Functions
- Triggers
- Packages
- Blocos Anônimos
- Estruturas Condicionais
- Estruturas de Repetição
- Cursores Explícitos

### Consultas e Relatórios

- Relatórios SQL utilizando JOINs
- Indicadores operacionais
- Consultas gerenciais

### Banco Não Relacional

- Estrutura JSON para representação documental das viagens
- Agregação de cliente, motorista, veículo, checkpoints, alertas e satélites em um único documento

---

## Aplicação da Economia Espacial

O AstroTrack utiliza o conceito de comunicação via satélite para permitir o monitoramento de veículos em regiões remotas, onde não existe cobertura adequada de redes terrestres.

Essa abordagem aumenta a segurança das operações, melhora a rastreabilidade das cargas e demonstra uma aplicação prática das tecnologias espaciais no setor logístico.

---

## Requisitos Atendidos

O projeto contempla todos os requisitos da disciplina:

- ✅ Modelagem Relacional
- ✅ Modelagem NoSQL
- ✅ Mínimo de 6 tabelas
- ✅ Carga de dados
- ✅ Procedures
- ✅ Functions
- ✅ Triggers
- ✅ Packages
- ✅ Blocos Anônimos
- ✅ Estruturas Condicionais
- ✅ Estruturas de Repetição
- ✅ Cursores Explícitos
- ✅ Relatórios SQL

---

## Integrantes

| Nome | RM |
|--------|--------|
| Arthur Correia Delila | 563806 |
| Gabriel Henrique Souza Gonçalves | 563732 |
| José Ricardo Pereira Iannuzzi | 564112 |
| Rafael de Freitas Moraes | 563210 |
| Rafael Pascotte Mercadante | 564928 |

---

## 🎓 Instituição

**FIAP – Faculdade de Informática e Administração Paulista**

**Global Solution 2026/1**

Disciplina: **Mastering Relational and Non-Relational Database**