# Fundamentos de segurança de aplicações

Base de conhecimento objetiva para apoiar a skill `skills/vulnerability-analysis/SKILL.md` (GuardAI). Foco exclusivo em **segurança defensiva, revisão de código e aprendizado**.

## OWASP Top 10 (edição 2025)

Lista de referência com os riscos mais comuns em aplicações web, mantida pela OWASP (https://owasp.org/Top10/). Categorias da edição 2025:

1. **A01 – Broken Access Control:** falhas de controle de acesso (inclui SSRF), permitindo acessar recursos ou ações sem permissão.
2. **A02 – Security Misconfiguration:** configurações inseguras, padrões de fábrica mantidos ou permissões excessivas.
3. **A03 – Software Supply Chain Failures:** riscos em dependências, pacotes e pipelines de build/entrega.
4. **A04 – Cryptographic Failures:** proteção fraca ou ausente de dados sensíveis em trânsito ou em repouso.
5. **A05 – Injection:** inserção de dados não confiáveis interpretados como comando ou consulta (ex.: SQL Injection, Command Injection, XSS).
6. **A06 – Insecure Design:** falhas de arquitetura e lógica antes mesmo da implementação.
7. **A07 – Authentication Failures:** fraquezas em login, sessões, tokens e recuperação de senha.
8. **A08 – Software or Data Integrity Failures:** falta de verificação de integridade em atualizações, artefatos ou desserialização.
9. **A09 – Security Logging & Alerting Failures:** ausência de logs e alertas suficientes para detectar incidentes.
10. **A10 – Mishandling of Exceptional Conditions:** tratamento inadequado de erros e falhas que expõem dados ou deixam o sistema em estado inseguro (fail open).

> Observação: edições e nomes do OWASP Top 10 mudam com o tempo. Quando precisar citar uma edição ou categoria específica com precisão atual, confira em https://owasp.org/Top10/.

## SQL Injection (SQLi)

- **O que é:** falha que ocorre quando dados externos são concatenados diretamente em uma consulta ao banco de dados, alterando a lógica original da query.
- **Sinais no código:** strings SQL montadas com `+`, interpolação (`f"..."`, `` `${...}` ``) ou `.format()` usando entrada do usuário.
- **Impacto típico:** leitura indevida, alteração ou exclusão de registros, além de possível contorno de autenticação.
- **Correção segura:** use **queries parametrizadas** (prepared statements) ou **ORM** com bind de parâmetros. Trate a entrada sempre como *dado*, nunca como código SQL.

## XSS (Cross-Site Scripting)

- **O que é:** falha que permite injetar scripts (geralmente JavaScript) em páginas vistas por outros usuários quando dados não confiáveis são inseridos no HTML/DOM sem tratamento adequado.
- **Sinais no código:** uso direto de `innerHTML`, `dangerouslySetInnerHTML`, `document.write` ou templates sem auto-escape exibindo texto vindo do usuário ou da URL.
- **Impacto típico:** execução de ações no navegador da vítima, alteração da página e potencial exposição de sessões ou dados visíveis.
- **Correção segura:** aplique **escape contextual** (encode) na saída, prefira APIs seguras como `textContent`, evite renderizar HTML cru e, se precisar aceitar HTML formatado, sanitize com biblioteca confiável. **CSP (Content Security Policy)** ajuda como camada extra.

## Gestão de segredos e credenciais

- **O que são segredos:** senhas, chaves de API, tokens, certificados, segredos JWT e strings de conexão de banco.
- **Sinais no código:** valores sensíveis fixos no código-fonte (*hardcoded*), arquivos `.env` commitados ou credenciais aparecendo em logs e respostas de erro.
- **Impacto típico:** acesso não autorizado a bancos, nuvem e APIs externas, inclusive por meio de repositórios públicos ou históricos do Git.
- **Correção segura:**
  - guarde segredos em **variáveis de ambiente** ou **cofre de segredos** (secret manager);
  - mantenha `.env` no `.gitignore` e versione apenas um `.env.example` sem valores reais;
  - se um segredo vazou no Git ou em logs, **revogue e rotacione** a chave imediatamente (apenas apagar do commit atual não resolve).

## Validação de entrada

- **Princípio:** nunca confie em dados vindos de fora (formulários, URL, cabeçalhos, APIs externas ou uploads).
- **Como aplicar:**
  - valide sempre no **servidor** (validação no front-end é apenas usabilidade);
  - prefira **allowlist** (definir o que é aceito: tipo, formato, tamanho, intervalo) em vez de tentar bloquear apenas palavras ruins (*denylist*);
  - valide uploads de arquivo (tipo real, extensão permitida, tamanho máximo e armazenamento seguro).

## Princípio do menor privilégio

- **O que é:** cada usuário, serviço, processo ou chave de API deve ter **apenas** as permissões mínimas necessárias para cumprir sua função — e por quanto tempo precisar.
- **Aplicação prática:**
  - a aplicação não deve conectar ao banco com usuário administrador (`root`);
  - rotas administrativas devem checar papel/permissão no servidor a cada requisição;
  - tokens e chaves de serviço devem ter escopo restrito e expiração definida.
- **Benefício:** mesmo se um componente ou credencial for comprometido, o estrago fica limitado.

## Referência de alto nível ao MITRE ATT&CK

O **MITRE ATT&CK** (https://attack.mitre.org/) é uma base pública que organiza táticas e técnicas observadas em ataques reais. Na revisão de código, use-o **apenas quando fizer sentido** para dar contexto ao risco — sem forçar mapeamentos nem inventar IDs.

Exemplos comuns em nível de tática:

| Situação no código | Tática de alto nível | Por que se relaciona |
|--------------------|----------------------|----------------------|
| Falha explorável em app/API exposta (ex.: SQLi, XSS) | **Initial Access** | Pode servir de porta de entrada para a aplicação. |
| Credenciais ou chaves expostas em arquivos/código | **Credential Access** | Facilita o acesso a segredos e contas válidas. |
| Dados não validados chegando a comandos do sistema | **Execution** | Pode levar à execução indevida de comandos ou scripts. |
| Ausência de checagem de permissão entre usuários/papéis | **Privilege Escalation** (quando permite elevar acesso) | Permite agir com nível de acesso maior do que o devido. |

> Quando precisar citar um ID de técnica específico ou atualizado, confirme antes na documentação oficial em https://attack.mitre.org/ (usando a skill `web-search`).
