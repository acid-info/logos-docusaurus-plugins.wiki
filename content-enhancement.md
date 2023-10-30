---
title: Content Enhancement
---

# Content Enhancement

## MDX Components
MDX (Markdown + JSX) is a powerful and flexible format that allows you to seamlessly combine Markdown content with React components. This means you can create interactive and dynamic content using a familiar Markdown syntax while incorporating the full range of capabilities provided by React.

In the context of Docusaurus and the Logos Docusaurus Theme, MDX components are reusable, pre-built React components that are designed to enrich your web pages with interactive elements, like call-to-action sections, hero banners, feature lists, and more.

### Logos Docusaurus Theme's MDX Components

The Logos Docusaurus Theme comes with a collection of MDX components to enhance your documentation and web pages. These components are designed to help you create engaging, informative, and visually appealing content for your audience. Some of the MDX components provided by the theme include:

- **Hero:** A versatile component for creating engaging hero sections at the top of your pages.
- **FeatureList:** An easy way to showcase the features of your project.
- **TimelineItem:** Ideal for presenting chronological information or milestones.
- ...and many more!

For a comprehensive list of MDX components available in the Logos Docusaurus Theme, you can refer to the [Logos Docusaurus Theme documentation](#) for detailed information on each component.

### How to Use MDX Components

To incorporate MDX components into your documentation, follow these simple steps:

**Step 1: File Extension**

Ensure your documentation files have the `.mdx` extension. This extension tells Docusaurus that the file contains MDX content.

**Step 2: Import Components**

In your Markdown file, you can easily import MDX components. If you're using one of [our templates](../blob/main/README.md#use-a-template), import components from the `@site/src/components/mdx` directory, like this:

```jsx
import { ProfileCard } from '@site/src/components/mdx';
```

**Note:** If you're not using one of our templates, you can import components from `@acid-info/logos-docusaurus-theme/lib/components/mdx`. Alternatively, you can export them all from the `src/components/mdx/index.ts` file of your project as shown below:

```js
// src/components/mdx/index.ts

export * from '@acid-info/logos-docusaurus-theme/lib/theme';
```

**Step 3: Incorporate the Component in Your Content**

With the ProfileCard component imported and configured, you can now include it in your content. To do this, add the component within your Markdown file, providing the necessary information as props. Below is an example of how to use the ProfileCard component:

```tsx
<ProfileCard
  name='Name'                // Replace with the team member's name
  githubUsername='Github'    // Replace with the team member's GitHub username
  githubLink='https://github.com/'  // Replace with the GitHub link
  discordUsername='Discord'  // Replace with the team member's Discord username
  discordLink='https://discord.gg/'  // Replace with the Discord link
/>
```

Remember to customize the values within the component to match the details of the team member you wish to feature on your website. This will allow you to create engaging and informative sections about your team, contributors, or other community members.

### Utilizing the Grid Component

The Grid component is a versatile tool for creating responsive and visually appealing layouts for your web content. It allows you to organize and present information in a structured manner. The Logos Docusaurus Theme provides the Grid component, which can be effectively used with various other MDX components to design web pages and sections like Community Pages, User Endorsements, and Team Sections.

#### When to Use the Grid Component

The Grid component should be used when you need to structure your content into a grid layout. It's particularly useful when you want to:

- Create organized and visually pleasing sections on your website.
- Showcase multiple pieces of content, such as team member profiles or user endorsements.
- Ensure your content is displayed neatly and uniformly on different devices.

#### How to Use the Grid Component

Using the Grid component is straightforward. You can create grid layouts by adding the `Grid` component with specific properties to your MDX content. Here's how:

1. **Insert the Grid Component**: To use the Grid component, insert the following code into your MDX content:

   ```jsx
   <Grid xs={{ cols: 2, wrap: true, gap: '1.5rem 1em' }}>
     <Grid.Item xs={1}>
       <!-- Your content goes here -->
     </Grid.Item>
     <Grid.Item xs={1}>
       <!-- Your content goes here -->
     </Grid.Item>
   </Grid>
   ```

   - `xs`: Specifies the layout for extra-small screens. You can also use other screen size options like `sm`, `md`, `lg`, and `xl`.
   - `cols`: Defines the number of columns in the grid.
   - `wrap`: By default, set to `true`, making items wrap to the next row when there's no horizontal space. When set to `false`, it creates a horizontal scrollbar if there's limited space.

2. **Customization**: Adjust the `cols` and `wrap` properties to control the number of columns and wrapping behavior. You can also experiment with different screen sizes (`xs`, `sm`, `md`, `lg`, `xl`) to fine-tune the layout for various devices.

#### Example: Using the Grid Component with ProfileCard 

As an example, let's explore how to use the Grid component with the ProfileCard component to create a grid layout featuring team members.

1. **Insert the Grid Component**: Place the Grid component within your MDX content as shown in the previous example.

2. **Incorporate ProfileCard**: Inside each `Grid.Item`, insert a ProfileCard component, providing the necessary information as props. Here's an example:

```tsx
<Grid 
  xs={{ cols: 3, gap: '1rem', wrap: false }}
  md={{ cols: 4, gap: '1rem', wrap: true }}
>
  <Grid.Item xs={1}>
    <ProfileCard
      name='Team Member 1'
      githubUsername='Github1'
      githubLink='https://github.com/github1'
      discordUsername='Discord1'
      discordLink='https://discord.gg/discord1'
    />
  </Grid.Item>
  <Grid.Item xs={1}>
    <ProfileCard
      name='Team Member 2'
      githubUsername='Github2'
      githubLink='https://github.com/github2'
      discordUsername='Discord2'
      discordLink='https://discord.gg/discord2'
    />
  </Grid.Item>
</Grid>
```

Now you can efficiently use the Grid component in combination with other MDX components to design compelling layouts for your web content. Whether you're showcasing team members, user endorsements, or any other content, the Grid component provides a structured and visually pleasing solution.

### Adding Call-to-Action Sections

## Customizing Markdown Page Appearance 
### Hiding the Table of Contents
Add the following to the frontmatter of the page:
```yaml
hide_table_of_contents: true
```

### Disabling the Navigation Sidebar:
To hide the sidebar for a specific page, add the following to the frontmatter of the page:
```yaml
displayed_sidebar: null
```

This is useful for pages that are not part of the main documentation, such as the "Terms of Use" page.

> [!NOTE]  
> For disabling the sidebar for all pages of a documentation section, please refer to the [Logos Docusaurus Theme](../blob/main/packages/logos-docusaurus-theme/README.md#theme-options) documentation.

### Custom Page Layouts
Customizing the page layout should be done judiciously. It's essential to consider whether the default layout is sufficient for your needs. Generally, the theme offers a clean and organized structure, and customizing layouts should be reserved for scenarios where it's necessary to achieve your website's goals.

**Avoid Using Raw HTML**

It's important to note that using raw HTML for layout customization should be avoided whenever possible. While it's technically feasible to add HTML code to your Markdown or MDX files, it's not recommended for the sake of maintaining consistency in your website's design. Instead, if you need to customize the layout, you can use the `wrapperClassName` front matter option.

The `wrapperClassName` option allows you to add a custom CSS class name to the wrapper element of a specific page. You can specify this class name in the front matter of the page to apply custom CSS styles: 

1. Add the `wrapperClassName` option with the custom class name you want to use. For example:

```yaml
---
title: My Custom Page
wrapperClassName: custom-layout
---

Your content goes here
```

3. In your project's custom CSS file, such as `custom.scss`, define styles for the custom class name. For instance:

```css
.custom-layout {
  /* Add your custom styles here */
}
```

## Markdown Plugins
### Adding KaTeX (Mathematical Notation) Support
To add KaTeX support to your website, follow these steps:

1. Install the following packages:
```bash
yarn add remark-math@3 rehype-katex@5 hast-util-is-element@1.1.0
``` 

2. Add the following lines to the start of your `docusaurus.config.js` file:
```js
// docusaurus.config.js
const math = require('remark-math')
const katex = require('rehype-katex')
```

3. Add the plugins to the `remarkPlugins` and `rehypePlugins` options of the content plugin(i.e., docs, pages, blog) in your `docusaurus.config.js` file:
```js
// docusaurus.config.js

// for default content plugins in the preset
presets: [
  [
    '@acid-info/logos-docusaurus-preset',
    /** @type {import('@acid-info/logos-docusaurus-preset').PluginOptions} */
    ({
      docs: {
        remarkPlugins: [math],
        rehypePlugins: [katex],
      },
      blog: {
        remarkPlugins: [math],
        rehypePlugins: [katex],
      },
      pages: {
        remarkPlugins: [math],
        rehypePlugins: [katex],
      },
    }),
  ],
],

// for extra content plugins
plugins: [
  [
    '@docusaurus/plugin-content-blog',
    /** @type {import('@docusaurus/plugin-content-blog').PluginOptions} */
    ({
      id: 'blog',
      remarkPlugins: [math],
      rehypePlugins: [katex],
    }),
  ]
],
```

## Tips

### Inserting Inline Images
The Logos Docusaurus theme wraps the markdown images in a Lightbox component to provide fullscreen functionality, which requires images to be displayed in a block element. This means if you want to insert an image inline with text, you need to use HTML syntax instead of Markdown syntax.
For example, instead of this:
```md
Text before image ![alt text](/static/path-to-image.png)
```
Use this HTML:
```md
Text before image <img alt="alt text" src="/static/path-to-image.png`"/>
```
