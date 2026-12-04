---
title: "Website Builder and E-commerce"
wiki_page_id: "page-app-website"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/website/README.md](addons/website/README.md)
- [addons/website_sale/README.md](addons/website_sale/README.md)
- [addons/website/data/website_data.xml](addons/website/data/website_data.xml)
- [addons/website_sale/__manifest__.py](addons/website_sale/__manifest__.py)
- [addons/website/views/new_page_template_templates.xml](addons/website/views/new_page_template_templates.xml)
- [addons/website/views/snippets/s_table_of_content.xml](addons/website/views/snippets/s_table_of_content.xml)
</details>

# Website Builder and E-commerce

Odoo Website Builder provides a suite of tools for creating enterprise-grade websites using an "edit inline" approach. Users construct pages by dragging and dropping predefined building blocks, which eliminates the need for complex backend configurations or technical design knowledge. The system generates mobile-friendly, responsive designs based on the Bootstrap CSS framework by default.

The e-commerce module integrates directly with the Website Builder to provide online storefront capabilities. It manages product catalogs, shopping carts, and checkout processes while remaining synchronized with core business logic such as inventory, sales orders, and accounting.

## Core Architecture and Components

The system relies on a modular architecture where the `website` module provides the base framework and `website_sale` extends it with commercial features.

### Building Blocks and Snippets
The frontend experience centers on "Snippets"—reusable HTML/CSS/JS components. Designers use these to create layouts like FAQs, Table of Contents, and Features lists.

```mermaid
flowchart TD
    A[Website Builder UI] --> B[Snippet Catalog]
    B --> C[s_text_block]
    B --> D[s_faq_horizontal]
    B --> E[s_images_wall]
    C --> F[Final Web Page]
    D --> F
    E --> F
    F --> G[Responsive Viewport]
```

*This diagram shows how building blocks (snippets) are selected from a catalog and assembled into a final responsive web page.*
Sources: [addons/website/README.md](addons/website/README.md), [addons/website/views/snippets/s_table_of_content.xml](addons/website/views/snippets/s_table_of_content.xml)

### Page Templates
Odoo uses XML-defined templates to maintain consistent structures for common pages. The `new_page_template_groups` template organizes layouts into categories such as About Us, Services, Pricing, and Contact Us.

| Template Group | Purpose |
| :--- | :--- |
| `about_us` | Information and statistics about the company |
| `services` | Descriptions of service offerings |
| `pricing` | Subscription plans and product pricing |
| `contact_us` | Inquiry forms and location maps |
Sources: [addons/website/views/new_page_template_templates.xml:15-23](addons/website/views/new_page_template_templates.xml#L15-L23), [addons/website/data/website_data.xml:433-441](addons/website/data/website_data.xml#L433-L441)

## E-commerce Integration

The `website_sale` module enables online transactions by linking website visitors to the Odoo sales machinery. It handles the product lifecycle from catalog display to order confirmation.

### Sales Funnel Flow
The e-commerce system implements a multi-step checkout process designed to maximize conversion.

```mermaid
sequenceDiagram
    participant V as Visitor
    participant C as Catalog/Product Page
    participant K as Cart Service
    participant O as Sale Order (Backend)
    
    V->>C: View Product
    V->>C: Select Variants
    V->>K: Add to Cart
    K->>O: Create/Update draft SO
    V->>K: Proceed to Checkout
    O-->>V: Address & Payment steps
    V->>O: Confirm Payment
    O->>O: Convert to Sales Order
```

*The sequence illustrates the transition from a website visitor browsing the catalog to the creation of a backend Sales Order.*
Sources: [addons/website_sale/README.md](addons/website_sale/README.md), [addons/website_sale/__manifest__.py:45-56](addons/website_sale/__manifest__.py#L45-L56)

### Key E-commerce Features
*  **Product Variants:** Supports products with different attributes (size, color).
*  **Pricelists:** Applies flexible pricing structures based on customer segments or promotions.
*  **Cross-selling/Upselling:** Suggests related accessories or premium alternatives during the shopping experience.
*  **Checkout Customization:** Configuration of payment modes and delivery methods to fit business needs.
Sources: [addons/website_sale/README.md](addons/website_sale/README.md)

## Technical Implementation Details

### Data Models and Configuration
The `website` model manages the high-level configuration of the site, including multi-website support.

| Feature Model | Description |
| :--- | :--- |
| `website.page` | Stores URL, view ID, and publication status for web pages. |
| `website.menu` | Manages the navigation hierarchy and menu sequences. |
| `website.configurator.feature` | Defines optional apps/modules available during site setup (e.g., Shop, Live Chat). |
Sources: [addons/website/data/website_data.xml:135-150, 433-518](addons/website/data/website_data.xml#L135-L150)

### Asset Management
Odoo bundles assets for different environments. The `web.assets_frontend` bundle contains the JavaScript and SCSS required for the public-facing website, while `website.assets_editor` provides the builder's interface tools.
Sources: [addons/website_sale/__manifest__.py:93-138](addons/website_sale/__manifest__.py#L93-L138)

### Interaction Testing
The system includes automated tests to ensure snippet behavior remains consistent across different header types (standard, fixed, disappears, fade-out).

```javascript
// Example test for FAQ snippet interaction
test("faq_horizontal updates titles position with a o_header_standard", async () => {
    const { core } = await startInteractions(getTemplate("o_header_standard"));
    const title = queryFirst(".s_faq_horizontal_entry_title");
    // Validates that sticky titles adjust based on header height
    expect(correctedTop).toBe(isHeaderVisible ? HEADER_SIZE + DEFAULT_OFFSET : DEFAULT_OFFSET);
});
```

Sources: [addons/website/static/tests/interactions/snippets/faq_horizontal.test.js:103-118](addons/website/static/tests/interactions/snippets/faq_horizontal.test.js#L103-L118)

## Search Engine Optimization (SEO)

Odoo automates several SEO tasks without requiring manual configuration:
1.  **Keyword Suggestions:** The *Promote* tool analyzes Google's most searched terms to suggest titles.
2.  **Structured Content:** The system generates structured data automatically to improve indexing of products and events.
3.  **Sitemaps:** XML sitemaps are created and updated automatically for search engine crawlers.
4.  **Automatic Redirects:** Maintains SEO value when URLs change.
Sources: [addons/website/README.md](addons/website/README.md), [addons/website_sale/README.md](addons/website_sale/README.md)

## Conclusion

The Website Builder and E-commerce system provides a unified platform for digital presence and online sales. By combining drag-and-drop design with deep integration into Odoo's ERP core, it allows businesses to manage frontend user experiences and backend operations (inventory, accounting, shipping) within a single ecosystem.
