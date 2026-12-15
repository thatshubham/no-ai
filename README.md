# The No-AI Software Directory

This repository will be a community-curated list of software and resources that explicitly avoid the integration of artificial intelligence.

## Criteria

To ensure this directory remains universally useful to a broad audience, it prioritizes **general-purpose software and daily computing tools** (such as web browsers, text editors, email clients and more) over highly specialized industry or niche platforms. To be included in this list, a project should meet **any one or more** of the following criteria:

* Explicitly "No-AI": The project's developers have made a public statement or have a clear philosophy against integrating AI features.

* AI-Free by default: The core functionality of the software does not include AI-driven features. While plugins may exist, they are not part of the default installation.

## Software Categories

* Integrated Development Environments (IDEs) & text editors:

  * [Vim](https://www.vim.org): A highly configurable text editor built to make creating and changing any kind of text very efficient.

  * [Neovim](https://neovim.io): A hyperextensible Vim-based text editor.

  * [GNU Emacs](https://www.gnu.org/software/emacs/download.html): An extensible, customizable, free text editor and much more.

  * [Sublime Text](https://www.sublimetext.com): A sophisticated text editor for code, markup and prose. (Note: While some AI plugins exist, the core editor is AI-free).

  * [Gram](https://gram-editor.com/): An actively maintained fork of the Zed code editor with AI integration and telemetry removed. The developer explains their motivation in their mission statement. [[Link]](https://gram-editor.com/docs/mission/)
 
* Office Suite

  * [LibreOffice](https://www.libreoffice.org): An open-source, privacy-oriented office suite that is developed and distributed without out-of-the-box AI functionality.
 
* Email Providers:
  
  * [Tutanota](https://tuta.com): A secure and private email service that offers end-to-end encryption for all data. Has a publicly stated policy against integrating AI features for privacy reasons. [[Link]](https://tuta.com/blog/no-ai-email)

 * Creative Tools:
   * [Procreate](https://procreate.com): A popular raster graphics editor app for digital painting developed for iOS and iPadOS. The developers have taken a firm, public stance against integrating any generative AI features, promising not to access user art or track user activity. [[Link]](https://procreate.com/ai)

* Writing Tools:

  * [JSpell](https://www.jspell.com/): A free NO AI spelling and grammar checker with an optional extension for Chrome, Edge and Firefox. It checks with dictionaries and hand-written rules, not AI, and never rewrites your text. The extension runs on your own computer, nothing you write is sent anywhere. [[Link]](https://www.jspell.com/extension/)
 
* Social Networks:
  
  * [Mastodon](https://joinmastodon.org): It is a free and open-source software platform for decentralized social networking with microblogging features similar to Twitter.
  * [Pillowfort](https://www.pillowfort.social): A social blogging platform with a blend of features inspired by Tumblr and LiveJournal. Their Terms of Service explicitly prohibit the posting of images created through the use of generative AI programs. [[Link]](https://www.pillowfort.social/posts/4317673)
 
* Web Browsers:
  * [Waterfox](https://www.waterfox.com/): Waterfox is a free and open-source web browser and fork of Firefox. It claims to be ethical and user-centric, emphasizing performance and privacy. Claims it will not include LLMs in their current form or for the foreseeable future. [[Link]](https://www.waterfox.com/blog/no-ai-here-response-to-mozilla/)
  * [Vivaldi](https://vivaldi.com/): Vivaldi is a cross-platform web browser based on Chromium. Its design and feature-set primarily targets power users. Claims it will not use an LLM to add chatbots, summarization solutions or suggestion engines. [[2025]](https://vivaldi.com/blog/keep-exploring/) [[2024]](https://vivaldi.com/blog/technology/vivaldi-wont-allow-a-machine-to-lie-to-you/)
  * [LibreWolf](https://librewolf.net): A custom, independent fork of Firefox with the primary goals of privacy, security, and user freedom. The development team has a publicly stated policy against supporting generative AI features, promising to remove or disable any that slip through. [[Link]](https://chaos.social/@librewolf/115716906957137196)
  * [Pale Moon](https://www.palemoon.org/): A highly customizable, open-source web browser built on an independent platform with zero telemetry. The developers have a strict policy against integrating AI or LLMs within the browser, stating that probabilistic AI models have no place in a tool designed for reliably retrieving and consuming web content. [[Link]](https://forum.palemoon.org/viewtopic.php?t=33007)

* Git Repository Hosting
  * [Codeberg](https://codeberg.org/): A nonprofit repo-hosting site that recently banned LLM contributions. They host the source code for several projects on this list, notably Zig, LibreWolf, and Gram. [[Link]](https://blog.codeberg.org/protecting-our-floss-commons-from-llms.html)
 
  ---
  
* Operating Systems:  
_(Only category which adheres to no-AI code contributions in this list. Currently in the iffy category since this list is made for software that doesn't have AI features enabled by default or does away with them altogether. Several other lists focus on software made with no LLM generated code in the first place. This isn't that list.)_
  
  * [Gentoo Linux](https://www.gentoo.org): Known for its source-based package management, offering a high degree of user control. It has a stated policy against AI-generated contributions.
  * [NetBSD](https://www.netbsd.org): NetBSD is a free and open-source Unix-like operating system based on the Berkeley Software Distribution. It prohibits AI-generated code contributions. [[Link]](https://www.netbsd.org/developers/commit-guidelines.html)

## Community & further reading

  * [Why I'm not letting the juniors use GenAI for coding](https://lukeplant.me.uk/blog/posts/why-im-not-letting-the-juniors-use-genai-for-coding/) by Luke Plant: A post discussing the negative impacts of LLMs on the learning curve, code comprehension and long-term skill development of junior developers.
  * [Modern software quality, or why I think using language models for programming is a bad idea](https://softwarecrisis.dev/letters/ai-and-software-quality/) by Baldur Bjarnason: A critical analysis arguing that language models act as "liability engines" that generate code developers don't understand, ultimately accelerating the accumulation of technical debt.
  * [Is there a no-AI audience?](https://thatshubham.com/blog/ai) by Shubham Bose: A blog post exploring the growing user frustration with forced, opt-out AI integrations in everyday software, the resulting privacy and performance implications, and the core philosophy behind building this no-AI directory.
  * [AI Is Destroying the World](https://gornak40.org/blog/ai-is-destroying-the-world.html) by Alexander Gornak: A blog post explaining why AI "tools" are not tools and what a destructive impact the LLMs could have on education, institution of trust and culture.
> Coming up. Links to more forums and other online communities where developers discuss traditional and AI-free development practices.

## No-AI project policies & manifestos

* [Zig Programming Language](https://ziglang.org/): The official Zig project maintains a strict No LLM/No AI policy for its ecosystem. The policy is comprehensive, strictly prohibiting the use of LLMs for generating code or prose, paraphrasing, grammar editing, translation, brainstorming and finding bugs. [[Link]](https://ziglang.org/code-of-conduct/#strict-no-llm-no-ai-policy)
* [Another list](https://codeberg.org/ethical-foss/ai-free-foss-alternatives) with more AI-free softwares listed.

## How to Contribute

Sure thing, you are welcome to contribute! The primary rule is to ensure any additions align with the no-AI philosophy of this repository.
