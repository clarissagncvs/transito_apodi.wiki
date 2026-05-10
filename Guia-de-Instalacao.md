
# Como executar o projeto

## 1. Clonar o repositório

```bash
git clone https://github.com/clarissagncvs/transito_apodi
```

## 2. Entrar na pasta

```bash
cd transito_apodi
```

## 3. Criar ambiente virtual

```bash
python -m venv venv
```

### Em computadores do IF

```bash
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```
```bash
python -m venv venv
```
```bash
venv\Scripts\activate
```

## 4. Ativar o ambiente

**Windows**

```bash
venv\Scripts\activate
```

**Linux/Mac**

```bash
source venv/bin/activate
```

## 5. Instalar dependências

```bash
pip install -r requirements.txt
```
ou
```bash
python -m pip install -r requirements.txt
```

## Em computadores do IF

```bash
pip install ﻿asgiref==3.7.2 astroid==3.3.8 autopep8==2.3.2 black==26.3.1 click==8.3.3 colorama==0.4.6 dill==0.3.8 dj-database-url==3.1.2 Django==5.0.6 django-cors-headers==4.3.1 django-debug-toolbar==4.4.6 django-ratelimit==4.1.0 djangorestframework==3.15.2 djangorestframework-simplejwt==5.3.1 flake8==7.3.0 gunicorn==25.3.0 iniconfig==2.3.0 isort==5.13.2 mccabe==0.7.0 mypy_extensions==1.1.0 packaging==26.1 pathspec==1.1.0 pillow==12.2.0 platformdirs==4.2.2 pluggy==1.6.0 pycodestyle==2.14.0 pyflakes==3.4.0 Pygments==2.20.0 PyJWT==2.8.0 pylint==3.3.1 pytest==9.0.3 pytest-django==4.12.0 pytest-mock==3.15.1 python-dotenv==1.0.1 pytokens==0.4.1 setuptools==82.0.1 sqlparse==0.4.4 tomlkit==0.12.5 tzdata==2024.1 wheel==0.47.0 whitenoise==6.12.0
```
ou

```bash
python -m pip asgiref==3.7.2 astroid==3.3.8 autopep8==2.3.2 black==26.3.1 click==8.3.3 colorama==0.4.6 dill==0.3.8 dj-database-url==3.1.2 Django==5.0.6 django-cors-headers==4.3.1 django-debug-toolbar==4.4.6 django-ratelimit==4.1.0 djangorestframework==3.15.2 djangorestframework-simplejwt==5.3.1 flake8==7.3.0 gunicorn==25.3.0 iniconfig==2.3.0 isort==5.13.2 mccabe==0.7.0 mypy_extensions==1.1.0 packaging==26.1 pathspec==1.1.0 pillow==12.2.0 platformdirs==4.2.2 pluggy==1.6.0 pycodestyle==2.14.0 pyflakes==3.4.0 Pygments==2.20.0 PyJWT==2.8.0 pylint==3.3.1 pytest==9.0.3 pytest-django==4.12.0 pytest-mock==3.15.1 python-dotenv==1.0.1 pytokens==0.4.1 setuptools==82.0.1 sqlparse==0.4.4 tomlkit==0.12.5 tzdata==2024.1 wheel==0.47.0 whitenoise==6.12.0
```

## 6. Rodar migrações

```bash
python manage.py makemigrations
```
```bash
python manage.py migrate
```

## 7. Iniciar servidor

```bash
python manage.py runserver
```

---

## Organização com Branches

### 1. Criar uma nova branch

Sempre que iniciar uma funcionalidade ou correção:

```bash
git checkout -b nome-da-branch
```

Exemplo:

```bash
git checkout -b feature/login
```


### 2. Fazer alterações

```bash
git add .
```
```bash
git commit -m "Descrição da alteração"
```


### 3. Subir a Branch pro GitHub/Repositório Remoto

```bash
git status
```
```bash
git pull
```
```bash
git push origin nome-da-branch
```

### Padrão de nomes de branches

* feature/nome-da-funcionalidade
* fix/nome-do-problema
* hotfix/nome-urgente
* docs/documentação


### Boas práticas

* Não trabalhar diretamente na master
* Criar uma branch para cada tarefa
* Escrever mensagens de commit claras
* Manter as branches atualizadas
* Excluir branches após o merge

---

## Configuração de Variáveis de Ambiente

### Arquivo `.env`

O projeto utiliza um arquivo `.env` para armazenar informações sensíveis, como:

* Chaves secretas
* Configurações de banco de dados
  
Esse arquivo não é versionado.

### Como configurar

1. Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

No Windows:

```bash
copy .env.example .env
```
2. Criando SECRET_KEY

```bash
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

3. Edite o arquivo `.env`:

```env
SECRET_KEY = 'sua_chave_secreta'
DEBUG = True
DATABASE_URL = nome_do_banco
```

### Importante

* Não enviar o `.env` para o repositório
* Cada desenvolvedor deve ter seu próprio `.env`
* Manter o `.env.example` atualizado

### Boas práticas

* Atualizar o `.env.example` ao adicionar novas variáveis
* Avisar o time sobre mudanças
* Utilizar valores seguros em produção

