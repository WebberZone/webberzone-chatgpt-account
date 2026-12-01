=== WebberZone ChatGPT Account ===
Contributors: webberzone, ajaydsouza
Tags: ai, chatgpt, openai, ai client, connectors
Requires at least: 7.0
Tested up to: 7.2
Requires PHP: 7.4
Requires Plugins: ai-provider-for-openai
Stable tag: 1.1.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Use your ChatGPT subscription for text and image generation in the WordPress AI Client, instead of an OpenAI API key.

== Description ==

WebberZone ChatGPT Account adds a "ChatGPT Account" provider to the WordPress AI Client. Instead of pasting an OpenAI API key, you sign in with your ChatGPT account and usage counts against your ChatGPT plan.

It sits alongside the AI Provider for OpenAI plugin, which it requires and reuses for request and response handling. Keep that plugin for anything that still needs an API key.

= Maintenance =

This single-provider plugin is in maintenance. WebberZone will ship security fixes and changes required when OpenAI changes or blocks the integration; there are no planned new features. Existing ChatGPT-only installs can keep using it. For new sites that need ChatGPT and Grok together, use [WebberZone AI Account Connector](https://github.com/WebberZone/webberzone-ai-account-connector).

= Features =

* Sign in from Settings → Connectors using a one-time device code. No API key, no command-line helper, no public REST endpoint.
* Text generation with the GPT models available to your plan, including chat history, structured JSON output and function calling.
* Image generation with GPT Image 2.
* Tokens are stored encrypted and refreshed automatically.

= Not supported =

* Embeddings and text-to-speech. Use the AI Provider for OpenAI with an API key.
* Image editing (sending an image to modify).
* Sampling options such as temperature and top_p are accepted but ignored, as the ChatGPT backend rejects them.

= Before you connect =

This plugin uses the public Codex OAuth client and an undocumented ChatGPT backend.

* OpenAI may change or block this integration.
* WordPress features on the site can use your ChatGPT plan allowance while the account is connected. Connect only on a site you control.
* Review the [OpenAI Terms of Use](https://openai.com/policies/terms-of-use/) before signing in.

== Installation ==

1. Install and activate the AI Provider for OpenAI plugin.
2. Upload this plugin to `/wp-content/plugins/webberzone-chatgpt-account` and activate it.
3. In ChatGPT, open Settings → Security and enable device code login for Codex.
4. In WordPress, go to Settings → Connectors, click "Sign in with ChatGPT" on the ChatGPT Account card, and follow the prompts.
5. If the AI plugin shows a connector approval notice, approve ChatGPT Account for the plugins that should use it.

== Frequently Asked Questions ==

= Where are my ChatGPT tokens stored? =

In the `wzcga_tokens` option, encrypted with a key derived from your site's authentication salts. Define `AUTH_KEY` and `AUTH_SALT` in wp-config.php; if they are missing, WordPress stores generated salts in the database and the plugin warns you on Settings → Connectors.

Deactivating keeps the connection. Disconnecting or uninstalling deletes the tokens and revokes the sign-in with OpenAI; on multisite, uninstalling cleans up every site. If OpenAI does not confirm the revocation, Settings → Connectors asks you to sign out of all sessions in your account settings. Changing the salts makes the stored tokens unreadable but does not revoke them, so disconnect before you change them.

= The sign-in says device code login is turned off =

Enable it in ChatGPT under Settings → Security, then try again. Workspace (Business, Enterprise, Edu) accounts may need an admin to allow it.

== External Services ==

* The plugin contacts api.github.com to check for updates from GitHub releases. WordPress may include your site URL in the HTTP User-Agent. Return false from the `wzcga_enable_update_checks` filter to disable update checks.

== Changelog ==

= 1.1.0 =

Release date: 1 December 2026

**Added**

* WordPress can check for and install updates from GitHub releases.
* ChatGPT image requests support widescreen 16:9 and vertical 9:16 aspect ratios.

= Earlier versions =

For the changelog of earlier versions, please refer to the [releases page on GitHub](https://github.com/WebberZone/webberzone-chatgpt-account/releases).

== Upgrade Notice ==

= 1.1.0 =
Install webberzone-chatgpt-account.zip from GitHub Releases to get future updates in WordPress.
