# Fluxo de Autenticação e Verificação

O sistema de autenticação foi desenvolvido para garantir que cada conta seja vinculada a um e-mail real e ativo, prevenindo o registro de perfis falsos (spam).

## Fluxograma do Processo
Abaixo, descrevemos o passo a passo lógico do sistema:

### 1. Registro: 

O usuário preenche o formulário (Username, Email, Senha).

### 2. Criação Inativa: 

O UsuarioService cria o objeto no banco de dados com a flag is_active=False.

### 3. Geração de Token:

Um código numérico aleatório de 6 dígitos é gerado e salvo no perfil do usuário, com um timestamp de expiração (10 minutos).

### 4. Envio de E-mail:

 O sistema dispara um e-mail transacional em HTML contendo o código.

### 5. Sessão Temporária: 

O ID do usuário é armazenado na request.session para identificá-lo na próxima tela sem que ele esteja logado.

### 6. Verificação: 

O usuário insere o código recebido na página de validação.

### 7. Ativação: 

Se o código estiver correto e dentro do prazo, a flag is_active torna-se True e o código é deletado do banco.

---

## Detalhes Técnicos
### 1. O Modelo de Usuário
Estendemos o AbstractUser do Django para incluir campos necessários à verificação:

codigo_verificacao: Armazena o hash ou o código temporário.

codigo_expira_em: Campo DateTimeField para controle de tempo.

tipo: Define se o usuário é CIDADAO ou AGENTE.

### 2. Segurança no Envio (SMTP)
Utilizamos o protocolo SMTP com TLS para garantir que a comunicação entre o servidor Django e o provedor de e-mail (Gmail/Outlook) seja criptografada.

---

## Regras de Negócio
### Expiração: 

O código perde a validade após 10 minutos. Se o usuário tentar validar após esse tempo, o sistema solicita um novo envio.

### Acesso Negado: 

Usuários com is_active=False não conseguem realizar login no sistema, mesmo que a senha esteja correta.

### Persistência: 
O código de verificação é deletado após o uso bem-sucedido para evitar reutilização.

---

## Como testar o fluxo?

Para desenvolvedores que desejam testar a lógica sem configurar um e-mail real:

Altere o EMAIL_BACKEND para
```bash
#settings.py
EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
```

Realize o cadastro.

O código e o HTML aparecerão diretamente no terminal do VS Code.