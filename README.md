# VaanGoods Shopify Theme

A custom Shopify theme for VaanGoods store.

## Development Setup

1. Install Node.js and npm if you haven't already
2. Install the Shopify CLI:
```bash
npm install -g @shopify/cli @shopify/theme
```

3. Install project dependencies:
```bash
npm install
```

4. Authenticate with your Shopify store:
```bash
shopify auth login --store=your-store.myshopify.com
```

## Available Commands

- `npm run dev` - Start local development server
- `npm run pull` - Pull theme files from Shopify
- `npm run push` - Push theme files to Shopify
- `npm run preview` - Preview theme changes
- `npm run check` - Run theme check for errors
- `npm run serve` - Serve theme locally

## Theme Structure

- `assets/` - Static assets (CSS, JavaScript, images)
- `config/` - Theme settings and locales
- `layout/` - Theme layout templates
- `sections/` - Customizable sections
- `snippets/` - Reusable code snippets
- `templates/` - Page templates

## Development Workflow

1. Run `npm run dev` to start development server
2. Make changes to theme files
3. Changes will automatically sync with your development theme
4. Use the Shopify Theme Editor to customize settings
5. Run `npm run check` to validate changes
6. Push changes using `npm run push`

## Best Practices

1. Use Liquid's built-in filters and tags
2. Follow Shopify's theme requirements
3. Test on multiple devices and browsers
4. Keep sections modular and reusable
5. Use meaningful variable names
6. Comment complex logic

## Resources

- [Shopify Theme Development](https://shopify.dev/themes)
- [Liquid Documentation](https://shopify.dev/api/liquid)
- [Shopify CLI](https://shopify.dev/themes/tools/cli)
