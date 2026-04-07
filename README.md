# ⚡ Francosei Energies

**Sistema de Gestão de Energia Elétrica para pequenas empresas distribuidoras em Luanda, Angola**

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/GUI-Tkinter-green.svg)](https://docs.python.org/3/library/tkinter.html)
[![SQLite](https://img.shields.io/badge/Database-SQLite-orange.svg)](https://www.sqlite.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 Descrição

O **Francosei Energies** é um software desktop desenvolvido para auxiliar pequenas empresas e associações de bairro no controlo de pagamentos de energia elétrica.  
O sistema permite cadastrar clientes, registar pagamentos, emitir recibos em PDF e exportar relatórios detalhados para Excel, com uma interface amigável e segura (controlo de acesso por níveis de usuário).

---

## ✨ Funcionalidades

### 👥 Gestão de Clientes
- Cadastro, edição e exclusão lógica de clientes
- Pesquisa por nome ou telefone
- Visualização em tabela com scroll

### 💰 Gestão de Pagamentos
- Registo rápido de pagamentos associados a um cliente
- Geração automática de número de recibo
- Listagem dos pagamentos do dia com totalizador
- Reimpressão de recibos

### 📊 Relatórios (Excel)
- Exportar pagamentos de hoje, do mês ou de um período personalizado
- Arquivo formatado com cores, bordas e totais
- Abertura automática após exportação

### 📄 Recibos (PDF)
- Layout profissional com logo da empresa
- Tabela de itens, valor por extenso e campo para assinatura
- Salvo onde o usuário escolher (padrão: `Documentos/FrancoseiRecibos`)
- Abertura automática após geração

### 👤 Gestão de Usuários (Apenas Admin)
- Três níveis de acesso: **admin**, **gerente**, **operador**
- Cadastro/edição/desativação de usuários
- Reset de senha para `123456`
- Senhas armazenadas com hash (PBKDF2)

---

## 🛠️ Tecnologias Utilizadas

| Componente     | Tecnologia                          |
|----------------|-------------------------------------|
| Linguagem      | Python 3.9+                         |
| Interface      | Tkinter + ttk                       |
| Banco de dados | SQLite3                             |
| PDF            | ReportLab                           |
| Excel          | OpenPyXL                            |
| Imagens        | Pillow (PIL)                        |
| Hash de senha  | hashlib (PBKDF2)                    |

---

## 📋 Pré‑requisitos

- **Python 3.9 ou superior** instalado
- **Git** (opcional, para clonar o repositório)

---

## 🚀 Instalação e Execução

### 1. Clone o repositório


git clone https:josesegunda/projetos---jos-Segunda/new/francosei-energies.git
cd francosei-energies


2. Crie e active um ambiente virtual (recomendado)
bash

python -m venv venv
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate
```bash
