# Cozinha Pro 2.0 — Fase 1 (implementação incremental)

Aplicação offline-first para gestão de estoque de cozinhas profissionais. Esta versão evolui a fundação técnica com uma primeira interface operacional, sem apagar a aplicação original preservada em `legacy/`.

## Funcionalidades desta entrega

- Dashboard com total de insumos, estoque baixo, zerado e últimas movimentações.
- Cadastro e edição de insumos com categoria, unidade, precisão individual, favorito e observações.
- Estoque isolado por cozinha.
- Entradas, saídas e ajustes de saldo com histórico transacional.
- Estoque mínimo, estoque desejado e sugestão de reposição.
- Filtros por nome, categoria e situação; ordenação alfabética, favoritos e prioridade.
- Cadastro e seleção de cozinhas.
- Exportação e restauração de backup JSON com confirmação.
- Migração do legado `cozinha_pro_db` e `gerente_phone`, mantendo as chaves originais.
- Conversão das quantidades em inteiros escalados para evitar erros de ponto flutuante.
- Interface responsiva em tema escuro, com verde como destaque.

## Limitações ainda existentes

- A integração completa do módulo de compras antigo com o novo cadastro/estoque ainda está pendente; a versão original continua preservada em `legacy/index-original.html`.
- O telefone legado é preservado, mas a tela de configuração e o fluxo de pedidos WhatsApp ainda serão conectados na etapa de integração de compras.
- O PWA/service worker e a sincronização remota ainda não foram implementados. A fila local está preparada, mas não existe servidor nem sincronização nesta fase.
- A gestão de categorias é feita a partir das categorias padrão migradas/inicializadas; interface para criar/editar categorias poderá ser adicionada na próxima iteração.
- Não foi possível validar visualmente em navegador real neste ambiente; valide em localhost antes de usar dados de produção.

## Como executar

1. Extraia o ZIP e abra a pasta `cozinha-pro-2.0-fase1` no Cursor.
2. Inicie um servidor local, por exemplo:

   ```bash
   npx serve .
   ```

3. Abra o endereço local apresentado pelo servidor e acesse `index.html`.
4. Para importar dados antigos, use **Configurações → Verificar migração**, ou abra `migrate.html`.
5. Se o sistema antigo estiver em outra origem, exporte suas chaves pelo procedimento descrito em `legacy/`/na ferramenta de migração e importe o JSON.

Não abra por `file://`: módulos ES e service workers exigem localhost ou HTTPS.

## Testes

```bash
npm test
```

Os testes atuais cobrem a conversão de precisão e quantidade. As operações IndexedDB e os fluxos visuais ainda precisam de validação funcional no navegador, especialmente antes de migrar dados reais.

## Estrutura principal

- `index.html`: interface operacional.
- `assets/css/app.css`: identidade visual responsiva.
- `js/app.js`: inicialização, navegação e integração da interface.
- `js/database/`: esquema, migrações, importação legada e backup.
- `js/services/catalog-service.js`: cozinhas e cadastro de insumos.
- `js/services/stock-service.js`: movimentações transacionais.
- `js/services/quantity-service.js`: precisão e formatação de quantidades.
- `legacy/`: cópias originais recebidas, sem alterações.

## Segurança e dados

- A migração cria backup antes de importar e não remove as chaves antigas.
- O campo antigo `qty` é mantido apenas como informação de compra; não vira saldo de estoque.
- A restauração substitui as coleções cobertas pelo backup. Exporte um backup atual antes de restaurar.
- Antes de utilizar em produção, teste em uma cópia dos dados e confirme a origem/porta usada pelo sistema antigo, pois o `localStorage` é isolado por origem.


## Módulo de compras (incremento 2.0.1)

- A área **Compras** permite montar pedidos a partir dos insumos cadastrados.
- Os modelos são salvos por cozinha e podem ser nomeados como Abertura, Fechamento, Semanal ou outro nome.
- O envio abre o WhatsApp Web/aplicativo com a mensagem preenchida; o usuário confirma o envio no próprio WhatsApp.
- Pedidos podem ser salvos no histórico local.
- Ao receber um pedido, cada linha gera uma entrada de estoque identificada de forma idempotente. Se a operação for interrompida, repetir o recebimento não duplica linhas já processadas.
- O telefone do responsável é configurado em **Configurações** e preserva a chave legada `gerente_phone`.
- O IndexedDB foi atualizado para a versão 2, adicionando `purchaseOrders` e `purchaseTemplates`.
- Backups versão 2 incluem pedidos e modelos; restauração de backups versão 1 continua aceita, iniciando as novas coleções vazias.

### Executar

```bash
npm test
npx serve .
```

Abra o endereço local informado pelo servidor. O uso de módulos ES e IndexedDB exige `localhost` ou HTTPS; não abra o HTML diretamente por `file://`.
