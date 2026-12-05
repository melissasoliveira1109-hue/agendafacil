# AgendaFácil — primeira versão pública (pré-lançamento)

Este ZIP contém uma landing page responsiva de apresentação e validação da ideia AgendaFácil.

## Importante: o que está e o que não está pronto

**Pronto:** página inicial responsiva, explicação do produto, proposta de planos, formulário demonstrativo que prepara uma mensagem localmente.

**Ainda não pronto:** contas de profissionais, agenda real, pedidos de clientes salvos em banco de dados, notificações, cobrança/assinaturas e coleta efetiva dos contatos. O formulário não envia dados para nenhum servidor. A página informa isso claramente para não prometer um serviço que ainda não existe.

## Publicar como site estático no Render

- Criar um repositório GitHub separado chamado `agendafacil`.
- Enviar o arquivo `index.html` da pasta `public` para a raiz do repositório (ou manter em `public` e configurar o caminho de publicação).
- No Render, criar um **Static Site** conectado ao repositório.
- Build Command: deixar vazio.
- Publish Directory: `public` (se o index.html estiver dentro da pasta public) ou `.` se estiver na raiz.

## Próxima etapa antes de cobrar

Conectar autenticação e banco de dados (por exemplo, Supabase), criar regras de acesso para que cada profissional veja apenas seus próprios agendamentos, testar o fluxo de reservas e só então integrar um provedor de pagamentos em conta administrada pelo responsável adulto.

Não coloque senhas, tokens privados ou chaves secretas em arquivos públicos do GitHub.
