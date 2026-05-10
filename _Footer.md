# Trânsito Apodi - Documentação

Bem-vindo à wiki oficial do projeto **Trânsito Apodi**.

Esta documentação descreve a arquitetura, funcionamento e padrões de desenvolvimento do sistema.

---

## Sobre o Projeto

O sistema permite:

- Cidadãos relatarem ocorrências
- Agentes monitorarem o trânsito
- Melhorar a segurança viária em Apodi-RN

### Stack

<div style="display: flex; gap: 8px; flex-wrap: wrap; margin: 10px 0;">

  <!-- Python -->
  <a href="https://www.python.org/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  </a>

  <!-- Django -->
  <a href="https://www.djangoproject.com/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Django-5.0-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django">
  </a>

  <!-- SQLite -->
  <a href="https://www.sqlite.org/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  </a>

  <!-- Flake8 -->
  <a href="https://flake8.pycqa.org/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Flake8-Code%20Quality-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="Flake8">
  </a>

<!---pytest--->
  <a href="https://docs.pytest.org/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Pytest-Testing-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest">
  </a>


  <!-- SMTP Gmail -->
  <a href="https://support.google.com/mail/answer/7126229" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/SMTP-Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="SMTP Gmail">
  </a>

  <!-- Leaflet (mapa - em desenvolvimento) -->
  <a href="https://leafletjs.com/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Leaflet-Map-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet">
  </a>

</div>

---

## Navegação

- [Guia de Instalação](./Guia-de-Instalacao)
- [Fluxo de Autenticação](./Fluxo-de-Autenticacao)
- [Níveis de Acesso](./Niveis-de-Acesso)
- [Padrões de Código](./Padroes-de-Codigo)
- [Arquitetura](./Arquitetura)

---

## Status

| Funcionalidade        | Status |
|----------------------|--------|
| Cadastro             | ✅ |
| Envio de e-mail      | ✅ |
| Validação de código  | ✅ |
| Mapa                 | ✅ |
| Painel do agente     | ✅ |
| Painel do admin     | ✅ |

---


📅 Última atualização: Abril de 2026