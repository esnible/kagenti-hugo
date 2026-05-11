---
title: Kagenti
description: Govern agents your teams already use.<br>Deploy new agents on the same platform.<br>Secure everything with zero-trust identity.
params:
  body_class: td-navbar-links-all-active
---

{{% blocks/cover
  title="The open-source platform for deploying, securing, and governing AI agents."
  height="full td-below-navbar"
  image_anchor="top"
  color="primary bg-gradient td-below-navbar"
%}}

<!--
  Want a cover with the image?  Remove the 'color='
  line above.  (Note that the Kagenti image doesn't
  look good when scaled.)

  Want a cover without an image?
  Add the following argument to the blocks/cover shortcode:
    color="primary bg-gradient td-below-navbar"
-->

<!-- prettier-ignore -->
{{% _param description %}}
{.display-6}

<!-- prettier-ignore -->
<div class="td-cta-buttons my-5">
  <a {{% _param btn-lg primary %}} href="docs/">
    Learn more
  </a>
  <a {{% _param btn-lg secondary %}}
    href="{{% param github_repo %}}"
    target="_blank" rel="noopener noreferrer">
    Get the code
    {{% _param FA brands github "" %}}
  </a>
</div>

{{% blocks/link-down color="info" %}}

{{% /blocks/cover %}}

{{% blocks/lead color="white" %}}

Open-source infrastructure built
on the stack you already run.

{{% /blocks/lead %}}

{{% blocks/section color="primary" type="row" %}}

<!--
{{% blocks/feature title="@@@ New chair metrics!" icon="fa-lightbulb" %}}

@@@ The Goldydocs UI now shows chair size metrics by default.

Please follow this space for updates!

{{% /blocks/feature %}}
-->

{{% blocks/feature
  title="Contributions welcome!" icon="fab fa-github"
  url="https://github.com/kagenti/kagenti"
%}}

[Contributor Guidelines](https://github.com/kagenti/kagenti/blob/main/CONTRIBUTING.md). New users are always welcome!

{{% /blocks/feature %}}

<!--
{{% blocks/feature
  title="Follow us on X!" icon="fab fa-x-twitter"
  url="https://x.com/docsydocs"
%}}

For announcement of latest features etc.

{{% /blocks/feature %}}
-->

<!--
{{% /blocks/section %}}

{{% blocks/section color="white" type="row text-center h1" %}}

This is the second section

{{% /blocks/section %}}
-->

<!--
{{% blocks/section color="secondary" type="row text-center h1" %}}

This is the another section with center alignment

{{% /blocks/section %}}
-->
