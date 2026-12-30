# Grammars

Identify the site's naming convention from its Style Guide, existing classes and project instructions. Several signals are needed, not one class:

| Grammar | Signals | File |
| --- | --- | --- |
| Client-First | `page-wrapper`, `main-wrapper`, `section_…`, `container-large`, `padding-global`, `is-*` | [client-first.md](client-first.md) |
| Relume | Client-First signals plus numbered Relume component names (`navbar1_…`, `header1_…`, `layout1_…`) and the Relume style guide page | [client-first.md](client-first.md) |
| Mast | `page-main`, `row`/`col`, `u-*`, `cc-*`, `col-lg-8` | [mast.md](mast.md) |
| Lumos | `u-section`, `u-container`, `u-text-style-*`, `u-theme-*`, `[name]_wrap` / `_contain` / `_layout` | [lumos.md](lumos.md) |
| Hatch | Unprefixed utilities on a numeric scale: `padding-4`, `margin-bottom-8`, `margin-y-12`, `container-1280`, `flex-row-middle`, `text-4xl`; breakpoint combos `tablet-*`, `landscape-*`, `portrait-*` | None: see Starter sites below |
| Knockout | Triple-hyphen utilities `margin-bottom---s`, `padding---m`, `text---primary`, `background---tertiary`; sizes `xxs`…`xxl` with `-tab` / `-mob` variants; `headline` | None: see Starter sites below |
| BLOCKS | Slot components in underscore form: `section_slot`, `container_slot`, `row_slot`, `content_slot`, `slot_contents`, `grid_columns`, `content_gap`, `heading_wrap`; `is-*` modifiers | None: see Starter sites below |
| Small Medium Large | `page-wrapper`, `component-wrapper`, `row` / `col` / `col-slot`, `flex-target`, `spacer`, `text-xs`…`text-m`, `sml__*`; layout set through component props, not stacked classes | None: see Starter sites below |
| Other | An in-house system | None: follow the Style Guide and existing class names |

Read the matching file before naming or choosing any class. For a new site with no established system or user preference, propose [Client-First](client-first.md) as the default. If an existing site's signals are mixed or unclear, present the candidates and wait for the user.

The Style Guide wins over the framework on class names. When they disagree, follow it and tell the user.

## Starter sites

These are the starters Webflow offers under New site > Templates > Style guides. A site cloned from one keeps its classes, so the signals above apply.

| Starter | Author | Cloneable | Conventions |
| --- | --- | --- | --- |
| Mast <> A CSS & Component Framework | Corey Moen (No-Code Supply) | [mast-framework](https://webflow.com/made-in-webflow/website/mast-framework) | Component-first, 12-column grid (`row`, `col`, `col-lg-*`), `u-*` utilities, `cc-*` combo classes. See [mast.md](mast.md). |
| Client-First Cloneable | Finsweet | [client-first-cloneable](https://webflow.com/made-in-webflow/website/client-first-cloneable) | Underscore for custom component classes (`section_hero`, `hero_content`), hyphen for utilities (`padding-global`, `text-size-large`), `is-*` combos. See [client-first.md](client-first.md). |
| Relume Style Guide (Official Starter Project) | Relume | [relume-library-styleguide](https://webflow.com/made-in-webflow/website/relume-library-styleguide) | Client-First plus Relume's style guide classes; pasted Relume components are numbered (`header1_component`, `layout1_content`). Follow [client-first.md](client-first.md). |
| Lumos V2 | Timothy Ricks | [lumos-v2-beta](https://webflow.com/made-in-webflow/website/lumos-v2-beta) | `u-*` utilities, `[component]_wrap` / `_contain` / `_layout` for components, variable-driven themes (`u-theme-*`) and component props. See [lumos.md](lumos.md). |
| Hatch - A Utility Framework | Mackenzie Child (Flowmingo) | [hatch-a-utility-framework-for-webflow](https://webflow.com/made-in-webflow/website/hatch-a-utility-framework-for-webflow) | 2,000+ low-level utilities in plain words on a rem scale (`margin-bottom-8` = 2rem). Stack utilities; override per breakpoint with a combo that starts `tablet-`, `landscape-` or `portrait-`. Colours live in global swatches. [Live style guide](https://hatch-framework.webflow.io/). |
| Knockout Webflow Framework | Edgar Allan | [knockout-webflow-framework](https://webflow.com/made-in-webflow/website/knockout-webflow-framework) | Utilities as `property---value` with three hyphens (`margin-bottom---s`, `text---primary`); t-shirt sizes `xxs`…`xxl`; append `-tab` / `-mob` to switch columns, headline sizes or flex direction per breakpoint. Edit colours in the palette, not the class. Has a matching Figma kit. [Docs](https://knockout-framework.webflow.io/docs/setup). |
| BLOCKS v1 | Code & Wander | [blocks-framework](https://webflow.com/made-in-webflow/website/blocks-framework) | Component framework of nested slot components (section > container > row > content) named `block_part` with underscores (`section_slot`, `grid_columns`, `content_alignment`); `is-*` modifiers. Build with its components and props rather than new classes. [Live site](https://blocks-framework.webflow.io/). |
| Small Medium Large | Marcel Deelen | [small-medium-large-v2](https://webflow.com/made-in-webflow/website/small-medium-large-v2) | Controlled component framework: layout, spacing, alignment and type are set through component properties and variants over a small set of predefined classes (`row`, `col`, `spacer`, `text-*`). Don't stack classes. The author publishes an [SML skill](https://www.small-medium-large.com/) for agents. |
