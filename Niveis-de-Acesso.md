<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Níveis de Acesso (RBAC)</h1>
<p>O sistema utiliza <strong>controle de acesso baseado em papéis</strong> (Role-Based Access Control), definido diretamente no model de usuário. Existem três perfis com permissões progressivas.</p>
<hr>
<h2>Visão Geral</h2>
<pre><code>
┌─────────────────┬──────────────────────┬──────────────────────┐
│    CIDADÃO      │       AGENTE         │   ADMINISTRADOR      │
│                 │                      │                      │
│  Acesso básico  │  Acesso operacional  │    Acesso total      │
│  (público)      │  (uso interno)       │    (irrestrito)      │
└─────────────────┴──────────────────────┴──────────────────────┘
</code></pre>
<hr>
<h2>Cidadão</h2>
<p>Perfil padrão atribuído a qualquer pessoa que se registre pelo formulário público.</p>

Permissão | Descrição
-- | --
✅ Visualizar mapa | Acessa o mapa de Apodi com vias e semáforos em tempo real
✅ Criar ocorrência | Reporta incidentes de trânsito com foto e localização
✅ Editar perfil | Atualiza seus próprios dados cadastrais
❌ Gerenciar ocorrências | Não pode alterar status de ocorrências de outros
❌ Painel administrativo | Sem acesso ao dashboard e às rotas protegidas


<hr>
<h2>Implementação no Código</h2>
<p>O tipo do usuário é definido por um campo <code>choices</code> no model:</p>
<pre><code class="language-python">class Usuario(AbstractUser):

    class Tipo(models.TextChoices):
        CIDADAO        = 'CIDADAO',        'Cidadão'
        AGENTE         = 'AGENTE',         'Agente de Trânsito'
        ADMINISTRADOR  = 'ADMINISTRADOR',  'Administrador'

    tipo = models.CharField(
        max_length=15,
        choices=Tipo.choices,
        default=Tipo.CIDADAO,
    )

    @property
    def is_admin_transito(self):
        return self.tipo == self.Tipo.ADMINISTRADOR

    @property
    def is_agente(self):
        return self.tipo == self.Tipo.AGENTE
</code></pre>
<p>O controle de acesso nas views é feito com um decorator customizado:</p>
<pre><code class="language-python"># Restringe a rota a administradores
@login_required
@admin_required
def usuario_lista(request):
    ...
</code></pre>
<blockquote>
<p>O perfil <code>ADMINISTRADOR</code> deve ser atribuído manualmente pelo painel <code>/admin</code> do Django ou via <code>manage.py shell</code>. Ele <strong>nunca</strong> deve ser selecionável no formulário de registro público.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>