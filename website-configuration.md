Welcome to the Website Configuration guide for the Logos Docusaurus preset. This guide provides instructions on how to set up and configure your website based on your business unit (BU) requirements. If you've already installed the preset, follow the steps below to customize your website settings.

### Business Unit Configuration

If you've already installed the Logos Docusaurus preset and want to configure it for a different business unit (BU), follow these steps:

1. Open your existing `docusaurus.config.js` file in your project.

2. Locate the `businessUnit` option within the `@acid-info/logos-docusaurus-preset` configuration in your `docusaurus.config.js`.

3. Change the value of the `businessUnit` option to your desired BU. For example, if you want to switch to the 'Codex' BU, your configuration should look like this:

```javascript
// docusaurus.config.js
module.exports = {
  presets: [
    [
      '@acid-info/logos-docusaurus-preset',
      /** @type {import('@acid-info/logos-docusaurus-preset').PluginOptions} */
      ({
        businessUnit: 'Codex', // Replace 'Codex' with your desired BU
      }),
    ],
  ],
};
```

By modifying the `businessUnit` option with your preferred BU, you can quickly switch your website's configuration to align with different branding guidelines.

### Custom Website Configuration
In some cases, you may want to use the Logos Docusaurus preset but with custom settings not covered by the BU-specific configuration. To do this, you can retain your own custom website settings by adding the `customSiteConfig` option in your `docusaurus.config.js`. This option allows you to specify custom values for settings such as `title`, `tagline`, `url`, `favicon`.

To enable custom website configuration:

1. Open your `docusaurus.config.js` file in your project.

2. Locate the `@acid-info/logos-docusaurus-preset` configuration within your `docusaurus.config.js` file.

3. Add the `customSiteConfig` option to the preset configuration as shown in the example below:

```javascript
// docusaurus.config.js
module.exports = {
  title: 'Custom Title',
  tagline: 'Custom Tagline',
  url: 'https://custom.url',
  favicon: 'img/favicon.ico',
  onBrokenLinks: 'throw',
  onBrokenMarkdownLinks: 'warn',

  presets: [
    [
      '@acid-info/logos-docusaurus-preset',
      {
        businessUnit: 'Logos', // Replace with your desired BU
        customSiteConfig: true,  // Enable custom website configuration
      },
    ],
  ],
};
```

With the `customSiteConfig` option set to `true`, your custom settings will take precedence over the BU-specific settings for `title`, `tagline`, and other website configurations.
