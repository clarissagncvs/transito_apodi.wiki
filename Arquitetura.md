<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Arquitetura do Sistema</h2>
<p>O projeto Trânsito Apodi utiliza uma estrutura modular para facilitar a manutenção e escalabilidade, separando responsabilidades entre configurações de ambiente, lógica de negócio e arquivos estáticos.</p>
<hr>
<h3>Estrutura de Diretórios</h3>
<p>Abaixo está a explicação de cada pasta principal conforme a organização atual do projeto:</p>
<h4>1. <code>apps/</code> — Módulos de Negócio</h4>
<p>Cada subpasta é um app Django independente que cuida de uma parte específica da cidade:</p>

App | Responsabilidade
-- | --
ocorrencias | Registro e gestão de incidentes de trânsito
semaforos | Controle e status da sinalização luminosa
usuarios | Gestão de perfis, autenticação e verificação (2FA)
vias | Cadastro e informações sobre as ruas e avenidas de Apodi


<hr>
<h3>Fluxo de Trabalho Recomendado</h3>
<p><strong>1. Adicionar estilo</strong>
Crie um arquivo em <code>static/css/pages/</code> e importe-o no seu template.</p>
<p><strong>2. Nova funcionalidade</strong>
Avalie se ela pertence a um app existente ou se deve ser um novo app em <code>apps/</code>.</p>
<p><strong>3. Qualidade antes do commit</strong></p>
<pre><code class="language-bash">flake8 apps/
</code></pre>
<p>Garante que o código segue os padrões definidos no <code>.flake8</code> antes de abrir o PR.</p></body></html><!--EndFragment-->
</body>
</html>