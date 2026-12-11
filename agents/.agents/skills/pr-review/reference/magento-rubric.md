# Magento review rubric

What a principal Magento developer checks a change for. Used by `pr-review` and by
`review-loop` reviewers on Magento repos.

## Security
- Raw SQL / `$connection->query()` with interpolated input; missing `?` binds
- Unescaped output in `.phtml` — `$block->escapeHtml()`, `escapeUrl()`,
  `escapeHtmlAttr()`, `escapeJs()` missing or the wrong one for the context
- Controllers: missing `CsrfAwareActionInterface` or ACL in `<resource>`;
  admin controllers without `ADMIN_RESOURCE`
- Frontend controllers reachable unauthenticated that read/write customer data;
  IDOR — entity loaded by request param without ownership check against session
- `ObjectManager::getInstance()` in non-factory code, `unserialize()` on
  untrusted data, `eval`, dynamic class names from request input
- Secrets, API keys, passwords in `config.php`/`env.php`/committed files
- File uploads without extension/MIME allowlist; path traversal in file params
- `@api`/webhook endpoints in `webapi.xml` with `anonymous` ACL that shouldn't be
- Template/layout XML injection: `<block>` names or template paths from input
- GraphQL resolvers returning customer or order data without checking the context's user
- Mass assignment: `setData($request->getParams())` or unfiltered request arrays into models
- SSRF and open redirects: outbound requests or redirects built from request parameters
- XML parsed with external entities enabled (XXE); `unserialize` or `simplexml` on uploads
- Customer-specific output inside a full-page-cached block: one customer's data served to
  others. Private data belongs in customer sections or uncached ESI
- `csp_whitelist.xml` additions (wildcards, `unsafe-inline`) and new third-party scripts
- Secrets, tokens or personal data written to logs or exception messages

## Stability
- Plugins: `around` where `before`/`after` works; not calling `$proceed`. Plugins on final,
  static or private methods, or on virtual types, silently never run. A plugin on a final
  class fails outright: the generated interceptor cannot extend it.
- `di.xml` preferences that override core classes wholesale instead of plugins
- Plugin arguments type-hinted to a `<preference>` interface: generated classes need not implement
  it (`ProductRenderSearchResults` does not implement its interface), so the plugin fatals.
  Type loosely and narrow with `instanceof`
- Observers doing heavy work synchronously in checkout/order-placement paths
- Uncaught exceptions in observers or plugins that will break the whole flow
- Transactions: writes split across multiple non-transactional saves
- `save()` inside a loop; model save vs resource save mixing
- Cache invalidation: FPC/block cache keys missing new variable inputs —
  `getCacheKeyInfo()` not updated when block output starts varying
- Indexer mode assumptions (`Update on Save` vs `Schedule`)
- Missing store/website scope — `getValue()` without `ScopeInterface::SCOPE_STORE`
- Cron: overlapping jobs, no locking, unbounded work per run
- Third-party module conflicts; core file edits or `app/code` overrides of vendor
- Adobe Commerce content staging: joins or lookups on `entity_id` where staged entities use
  `row_id`. Works on Open Source, breaks on Commerce
- Backward compatibility: changed constructor or `@api` signatures that other modules extend,
  renamed events, removed columns, GraphQL schema changes that break existing clients

## Callers a code search misses
Before calling a class, method or event unused or safe to change, check the wiring a search
for the PHP name skips: `di.xml` preferences, plugins, virtual types and constructor
arguments; `events.xml` observers; layout XML blocks and templates; `webapi.xml` and
`schema.graphqls` resolvers; `crontab.xml` and queue `communication.xml`; class names stored
in `core_config_data` or EAV `backend_model`/`source_model` columns.

## Performance
- N+1: `getCollection()` in a loop, or `load()` inside a foreach
- Collections without `addFieldToSelect()` / with `addAttributeToSelect('*')`
- Missing pagination or `setPageSize()` on unbounded collections
- Joins on non-indexed columns; new queries against EAV in hot paths
- Blocks without cache lifetime, or `setCacheLifetime(null)` on cheap blocks
- `cacheable="false"` on any block in a layout: it disables full-page cache for the whole page
- Plugins and observers on hot paths: `around` on price or product load, observers on
  `*_load_after` or `catalog_product_collection_load_after`
- `db_schema.xml` changes adding columns/indexes to large tables — flag the
  migration cost and whether it needs downtime

## Maintainability
- Business logic in controllers/blocks/templates instead of services/models
- Duplicated logic that already exists in a core or existing project class
- Hardcoded IDs — store, attribute set, customer group, CMS block, category
- New module missing its `composer.json` dependencies or `module.xml` `<sequence>`
- `setup_version` vs declarative schema mismatch
- Debug output left in (`var_dump`, verbose logging); it often leaks personal data too

## Deployment
- `app/etc/config.php` changes: `magento-config-diff <base-sha> <head-sha>` lists modules
  added, removed, enabled or disabled, without checking anything out.
- `composer.lock` changes: `composer diff <base-sha>:composer.lock <head-sha>:composer.lock`.
  Call out major version jumps, removed packages and new transitive dependencies.
- Data patches that are not idempotent or not reversible
- Queue consumers, webhooks and cron jobs that duplicate work when a message is redelivered
  or a run retries
- Environment-specific values committed to `config.php` that belong in `env.php`
- Anything requiring a specific deploy order or manual step not documented
