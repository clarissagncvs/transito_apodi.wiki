<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Padrões de Código</h2>
<p>Este projeto utiliza o <strong><a href="https://flake8.pycqa.org/en/latest/">Flake8</a></strong> para garantir que todo o código Python siga padrões consistentes de qualidade e legibilidade, baseados no <strong>PEP 8</strong> — o guia de estilo oficial do Python.</p>
<hr>
<h3>O que é o Flake8?</h3>
<p>O Flake8 é uma ferramenta que combina três verificadores em um único comando:</p>

Ferramenta | O que verifica
-- | --
pycodestyle | Estilo de formatação (espaços, indentação, linhas longas)
PyFlakes | Erros lógicos (imports não usados, variáveis indefinidas)
McCabe | Complexidade ciclomática do código


<hr>
<h3>Ignorar um erro pontualmente</h3>
<p>Quando uma exceção for realmente necessária, use o comentário <code># noqa</code> na linha:</p>
<pre><code class="language-python"># ignorar um erro específico
from .models import Usuario  # noqa: F401

# ignorar múltiplos erros
resultado = valor1+valor2  # noqa: E225, E501
</code></pre>
<blockquote>
<p>Use <code># noqa</code> com moderação. Ele deve ser reservado para casos onde a regra não se aplica ao contexto, e não para "esconder" problemas reais.</p>
</blockquote>
<hr>
<h3>Configuração do projeto</h3>
<p>As regras aplicadas neste projeto estão definidas no arquivo <code>.flake8</code> na raiz do repositório. Qualquer ajuste nas regras deve ser feito nesse arquivo — nunca diretamente na linha de comando — para garantir que todos os membros do time usem a mesma configuração.</p>
<hr>
<h3>Integração com o CI</h3>
<p>O Flake8 é executado automaticamente pelo workflow <code>.github/workflows/pr.yml</code> a cada Pull Request aberto para a branch <code>main</code>. Isso garante que nenhum código fora dos padrões seja mergeado sem revisão.</p>
<p>Para evitar surpresas no CI, <strong>rode o Flake8 localmente antes de abrir um PR</strong>:</p>
<pre><code class="language-bash">flake8 apps/
</code></pre>
<p>Se o comando não retornar nada, o código está dentro dos padrões. </p></body></html><!--EndFragment-->
</body>
</html>

## Padrões de Código

Este projeto utiliza o **[[Flake8](https://flake8.pycqa.org/en/latest/)](https://flake8.pycqa.org/en/latest/)** para garantir que todo o código Python siga padrões consistentes de qualidade e legibilidade, baseados no **PEP 8** — o guia de estilo oficial do Python.

---

### Como rodar

```bash
# Verificar todos os apps
flake8 apps/

# Ver estatísticas de erros por tipo
flake8 apps/ --statistics

# Ver o código-fonte de cada erro
flake8 apps/ --show-source
```

---

### Categorias de erros

O Flake8 organiza os erros em prefixos. Os mais relevantes para este projeto:

#### `E` — Erros de estilo (pycodestyle)

| Código | Descrição | Exemplo |
|---|---|---|
| `E1xx` | **Indentação** | `E111` — indentação não é múltiplo de 4 |
| `E2xx` | **Espaços em branco** | `E225` — operador sem espaço ao redor |
| `E3xx` | **Linhas em branco** | `E302` — esperadas 2 linhas em branco antes de função |
| `E4xx` | **Imports** | `E401` — múltiplos imports na mesma linha |
| `E5xx` | **Comprimento de linha** | `E501` — linha muito longa (> 79 caracteres) |
| `E7xx` | **Instruções** | `E711` — comparação com `None` deve usar `is` |

#### `W` — Avisos de estilo (pycodestyle)

| Código | Descrição |
|---|---|
| `W191` | Indentação com tabs em vez de espaços |
| `W291` | Espaço em branco no final da linha |
| `W292` | Arquivo não termina com nova linha |
| `W605` | Sequência de escape inválida |

#### `F` — Erros lógicos (PyFlakes)

| Código | Descrição |
|---|---|
| `F401` | Import não utilizado |
| `F811` | Redefinição de nome já importado |
| `F821` | Uso de nome indefinido |
| `F841` | Variável local atribuída mas nunca usada |

#### `C` — Complexidade (McCabe)

| Código | Descrição |
|---|---|
| `C901` | Função com complexidade ciclomática muito alta |

---



### Configuração do projeto

As regras aplicadas neste projeto estão definidas no arquivo `.flake8` na raiz do repositório. Qualquer ajuste nas regras deve ser feito nesse arquivo — nunca diretamente na linha de comando — para garantir que todos os membros do time usem a mesma configuração.

---

### Integração com o CI

O Flake8 é executado automaticamente pelo workflow `.github/workflows/pr.yml` a cada Pull Request aberto para a branch `main`. Isso garante que nenhum código fora dos padrões seja mergeado sem revisão.

Para evitar surpresas no CI, **rode o Flake8 localmente antes de abrir um PR**:

```bash
flake8 apps/
```

Se o comando não retornar nada, o código está dentro dos padrões. 