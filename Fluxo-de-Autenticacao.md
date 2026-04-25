<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Fluxo de Autenticação e Verificação</h1>
<p>O sistema de autenticação foi desenvolvido para garantir que cada conta seja vinculada a um e-mail real e ativo, prevenindo o registro de perfis falsos e spam.</p>
<hr>
<h2>Fluxograma do Processo</h2>
<pre><code>┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   [1] Usuário preenche o formulário (Username, Email, Senha)    │
│                            │                                    │
│                            ▼                                    │
│   [2] UsuarioService cria conta com is_active = False           │
│                            │                                    │
│                            ▼                                    │
│   [3] Sistema gera código de 6 dígitos + timestamp (10 min)     │
│                            │                                    │
│                            ▼                                    │
│   [4] E-mail transacional em HTML é disparado via SMTP          │
│                            │                                    │
│                            ▼                                    │
│   [5] ID do usuário salvo na request.session (sem login)        │
│                            │                                    │
│                            ▼                                    │
│   [6] Usuário insere o código na página de validação            │
│                            │                                    │
│               ┌────────────┴────────────┐                       │
│               ▼                         ▼                       │
│          Correto                 Expirado / Errado              │
│    is_active = True             Solicita novo envio             │
│    Código deletado              Código invalidado               │
│    Redireciona ao login                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Detalhes Técnicos</h2>
<h3>Model de Usuário</h3>
<p>O <code>AbstractUser</code> do Django foi estendido com os seguintes campos:</p>

Campo | Tipo | Descrição
-- | -- | --
codigo_verificacao | CharField | Armazena o código temporário gerado
codigo_expira_em | DateTimeField | Controla o prazo de expiração do código
tipo | CharField (choices) | Define o perfil: CIDADAO ou AGENTE


<hr>
<h2>Como testar sem configurar e-mail</h2>
<p>Para desenvolvedores que desejam testar a lógica localmente sem precisar de um servidor SMTP real, basta substituir o backend no <code>settings.py</code>:</p>
<pre><code class="language-python"># settings.py — apenas para desenvolvimento local
EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
</code></pre>
<p>Com essa configuração:</p>
<ol>
<li>Realize o cadastro normalmente pelo formulário</li>
<li>O código de verificação e o HTML do e-mail aparecerão <strong>diretamente no terminal</strong> do VS Code</li>
<li>Copie o código exibido e insira na página de validação</li>
</ol>
<blockquote>
<p>Lembre-se de reverter para <code>smtp.EmailBackend</code> antes de subir qualquer PR para a branch <code>main</code>.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>