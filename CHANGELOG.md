# Changelog

## [Unreleased] — from 0e5ba83 to 7821a59 (2026-11-29)

### Added
- **Automatic rechecks.** Instructions have a new "Recheck answers after (days)" setting. Once a processed record is older than that many days, the LLM is asked again, using the current value as the starting point. Each recheck creates a new process log and keeps the old one as history. Rechecks ignore the record selection, and they update the original record automatically. If someone edited the value by hand since the last run, the new answer is held back for review.
- **HTML sanitiser for LLM output.** LLM-written HTML is now filtered through an allow-list of safe tags and attributes. Links are limited to http(s) and relative URLs.
- **Selection clarity in the CMS.** The Main tab shows how many records an instruction targets and which selection is in use. The selection tab is renamed "Which records? (Selection)" and has better help text.
- **Confirmation step for state-changing quick-edit links.** See "Security" below.

### Changed
- **LLM connection moved to a separate module**, `sunnysideup/ai-llm-connector`. The connector classes, the environment and YML settings docs, and the "Test LLM" task now live there. OpenAI, Anthropic and Gemini client libraries are now optional (`suggest`) rather than required.
- The LLM client, model and API key fields were removed from the Site Config LLM tab. Connection settings now come from the connector module.
- The temperature is now set explicitly for every record, so one instruction's value no longer carries over to the next one.
- Completed instructions stay processable while rechecks are enabled.
- Dependencies on `sunnysideup/*` modules now point at `5.x-dev` branches instead of `dev-main` and `dev-master`.
- Instruction placeholders no longer use the full Silverstripe template engine. Only database fields (`$Field`, `$Field.Nice`), `$HasOne.Field`, `$RelatedList` and simple `<% if %>` blocks work. Loops and method calls are not supported.
- The docs now describe rechecks and point to the connector module for setup.
- Code tidying: stricter typing, `getOwner()` usage and consistent formatting, with no intended behaviour change.

### Removed
- The built-in connector classes (`ConnectorBaseClass`, the OpenAI, Claude and Test connectors) and the `TestLLM` task. These now live in `sunnysideup/ai-llm-connector`.
- Site Config database fields `LLMClient`, `LLMModel` and `LLMKey`.
- Instruction field `FindRelatedRecordThroughFieldMatching`.
- Template loop support in instruction placeholders (see above).

### Fixed
- `$RelatedList` used a wrong property name (`FieldForRelationList`), so the chosen field was ignored. It now uses `FieldForRelatedList`.
- Field-name matching for enabled fields is now strict.
- Completed-instruction progress counts no longer include recheck runs.

### Security
- Quick-edit actions (accept, reject, enable or disable LLM, etc.) now need a POST with a valid security token or an AJAX request. A plain link shows a confirmation form. This blocks cross-site request forgery.
- Redirects only go to URLs on this site, and the URL is safely encoded in the script.
- LLM answers and titles are HTML-escaped or sanitised wherever they are displayed or stored. This includes shown answers, link text and textareas.
- Instructions can no longer target sensitive models (members, groups, permissions, login attempts, site config, change sets, and similar). Class names from URLs are validated.
- Only admins can turn on "accept answers immediately", "accept all" or the recheck setting.
- Template placeholders can no longer reach globals or arbitrary methods. Fields with names like password, token or hash are blocked.
- URL-like fields filled by an LLM are restricted to http(s) or relative links.

### Dependencies
- Added: `sunnysideup/ai-llm-connector` (5.x-dev).
- Removed from required: `openai-php/client` and `mozex/anthropic-php`. They are now suggestions, along with `google-gemini-php/client`.
- Changed: the `sunnysideup/classes-and-fields-info`, `selections`, `add-casted-variables`, `optionsetfield-grouped`, `yes-no-any-filter` and `sswebpack_engine_only` constraints moved from `dev-main` or `dev-master` to `5.x-dev`.
- No major version bumps are visible in the composer.json changes. The lock file was not reviewed.

### ⚠️ Review carefully
- **Database changes: run `dev/build`.** New fields: `Instruction.RecheckAfterDays`, `RecordProcess.RecheckOfID`, `RecordProcess.AutoAccept` and `RecordProcess.HeldForReview`. The SiteConfig LLM fields and `FindRelatedRecordThroughFieldMatching` are dropped from the model.
- **Configuration will break on upgrade.** The module requires `sunnysideup/ai-llm-connector`. LLM client, model and API key previously stored in Site Config no longer work, so move them to environment variables or YML for the new module. The YML namespace changes to `Sunnysideup\AiLlmConnector\Api\ConnectorBaseClass`.
- **Removed public APIs.** `Sunnysideup\AutomatedContentManagement\Api\ConnectorBaseClass`, the connector classes and `TestLLM` are gone. Custom connectors or code that references them must be updated. The `sendToLLM` override signature in the docs is now `sendToLLM(string $question): string`.
- **Automatic content changes.** Rechecks write LLM answers to live records, and publish them if the record was published, without review, unless a manual edit is detected. Check this against your editorial process.
- **Security and permission changes.** Existing bookmarked or emailed quick-edit links now show a confirmation page. Non-admins lose the ability to enable auto-accept. Instructions targeting now-excluded models (such as Member or SiteConfig) will stop working.
- **Instruction templates.** Existing instruction text that uses loops or other template code will no longer be rendered. Unknown placeholders stay as literal text in the prompt.
- The docs link to the connector docs through a relative path to a sibling `ai-llm-connector` folder, which may not resolve in all installs.
