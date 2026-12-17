# VFT licensing strategy

> FREE SOFTWARE FOR HUMANITY.  
> RECOGNITION FOR ITS CREATORS.  
> FREEDOM TO STUDY, IMPROVE AND SHARE.
>
> MAXIMUM INTERNAL INTELLIGENCE.  
> MINIMUM EXTERNAL COMPLEXITY.
>
> ONE BUTTON. JUST LISTEN.

## Which terms apply?

| Material | Status | Terms |
| --- | --- | --- |
| Original documentation, translations and diagrams | Current | [CC BY-SA 4.0](../LICENSE) to the extent the contributors can license the material. See [credit and reuse](../COPYRIGHT.md). |
| Mascot artwork, banner and visual identity | Current | Excluded from the documentation grant and any proposed software grant. [Applicable rights only](../TRADEMARKS.md) are reserved. [AI provenance](AI-ATTRIBUTION.md) limits what can be asserted. |
| Original VFT software | Future proposal | GPL-3.0-or-later, subject to confirming dependency and distribution compatibility. No implementation or current software grant exists. |
| Voice models and related files | Future, none bundled | Each asset retains its individual upstream license. |
| Third-party components | Future, none bundled | Each component retains its original terms. Review obligations for combined works separately. See [third-party notices](../THIRD_PARTY_NOTICES.md). |

The root [LICENSE](../LICENSE) contains the unchanged [Creative Commons legal code](https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt). The [CC summary](https://creativecommons.org/licenses/by-sa/4.0/) explains attribution and ShareAlike. [GitHub’s licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) describes repository license detection. A repository badge cannot describe the scope of every asset.

## Before adopting a software license

1. Inventory the exact code, dependencies, native bridges and runtime files proposed for each browser, extension, application and package. Record provenance, license versions, exceptions and redistribution terms.
2. Assess how the components interact and ship. Review linking, separate processes, bundled files, source availability and distribution-channel conditions for compatibility. Resolve conflicts by changing the component, obtaining permission or reconsidering the proposal.
3. If adopted, include the unmodified [GNU GPL version 3](https://www.gnu.org/licenses/gpl-3.0.html) and explicit notices allowing version 3 or later, consistent with section 14. Identify covered source files and preserve separate notices for documentation, branding and upstream materials.
4. Review each voice independently, including its model card, configuration, attribution and permission for bundling or downloading. Keep a candidate out of distribution when the necessary rights remain unclear.

The first planned default voices and the [one-button design](ARCHITECTURE.md) depend on these checks. This framework grants no permission on behalf of third parties.
