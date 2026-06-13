# Product Scraping & Shopify CSV Automation Pipeline

> This repository serves as a public technical overview of the project.
>
> The source code remains private because it contains production business logic, supplier integrations, authentication workflows, and operational infrastructure used in active commercial environments.
>
> This README documents the system architecture, scraping workflows, data enrichment processes, and technical implementation details.

---

## Overview

A production-oriented automation pipeline designed to acquire, enrich, and transform supplier product data into Shopify-compatible product catalogs.

The system combines XML feed processing, authenticated web scraping, image processing, content enrichment, inventory management rules, and CSV generation to automate product onboarding workflows for large e-commerce catalogs.

The platform imports supplier catalog feeds, extracts product identifiers, retrieves detailed product information from authenticated supplier portals, enriches product content, processes images, and generates Shopify-ready import files.

---

## Highlights

- XML catalog processing
- Authenticated web scraping
- Playwright browser automation
- BeautifulSoup content extraction
- Product data enrichment
- Automated image processing
- ImageKit CDN integration
- Shopify CSV generation
- Inventory automation rules
- Pricing automation
- Product lifecycle management

---

## Business Problem

Many suppliers provide incomplete product feeds.

Typical XML catalogs often contain:

- Product identifiers
- Stock information
- Pricing
- Basic metadata

However, they frequently lack:

- Detailed descriptions
- Technical specifications
- Marketing content
- Product imagery
- Structured product attributes

Manually collecting and preparing this information for Shopify can become extremely time-consuming.

This platform was designed to automate that process.

---

## Core Capabilities

### XML Feed Processing

The platform imports supplier product feeds and extracts product information required for catalog synchronization.

Supported data includes:

- EAN identifiers
- Supplier SKUs
- Product categories
- Inventory information
- Supplier pricing
- Availability codes

The XML processing layer acts as the foundation of the enrichment workflow.

---

### Authenticated Supplier Scraping

Many product details are available only through authenticated supplier portals.

The platform automates:

- Portal authentication
- Product search workflows
- Product page navigation
- Dynamic content extraction
- Session management

Browser automation is performed using Playwright.

---

### Product Content Enrichment

The enrichment engine collects detailed product information directly from supplier product pages.

Extracted content includes:

- Product titles
- Marketing descriptions
- Technical specifications
- Product attributes
- Product dimensions
- Weight information

Raw supplier content is transformed into structured Shopify-compatible product data.

---

### HTML Cleaning & Normalization

Supplier product pages often contain:

- Hidden elements
- Styling artifacts
- Invalid markup
- Marketing widgets
- Unnecessary scripts

The normalization layer:

- Removes hidden content
- Cleans HTML structure
- Standardizes formatting
- Extracts meaningful content
- Converts technical specifications into structured tables

This ensures clean and consistent product descriptions.

---

### Product Specification Extraction

Technical specifications are automatically extracted and organized into structured HTML sections.

Supported data includes:

- Technical characteristics
- Product attributes
- Dimensions
- Weight information
- Manufacturer details

This significantly improves product quality and customer-facing content.

---

### Image Processing Pipeline

The platform automatically collects product images from supplier pages.

Supported workflows include:

- Image discovery
- Duplicate detection
- Image downloading
- Image validation
- CDN uploads
- Image URL replacement

Both gallery images and embedded content images are processed automatically.

---

### ImageKit CDN Integration

Images are uploaded to ImageKit for centralized storage and delivery.

Features include:

- CDN-based image hosting
- Duplicate detection
- Existing image reuse
- Consistent image URLs
- Optimized image delivery

This reduces dependency on supplier-hosted assets.

---

### Pricing Automation

The platform automatically calculates retail pricing using configurable business rules.

Pricing calculations incorporate:

- Supplier cost
- VAT
- Profit margins
- Retail pricing adjustments

Generated prices are exported directly into Shopify-compatible formats.

---

### Inventory Management Rules

Supplier availability codes are translated into inventory and product status rules.

Supported workflows include:

- Product activation
- Product archival
- Inventory assignment
- Availability mapping
- Out-of-stock handling

This enables automated product lifecycle management.

---

### Change Detection & Update Generation

The platform maintains a local catalog history and compares incoming supplier data against existing records.

Generated outputs include:

- New products
- Updated products
- Archived products
- Removed products

Only necessary updates are exported for synchronization.

---

### Shopify CSV Generation

The final output is generated as Shopify-compatible CSV files.

Generated files include:

#### Product Creation Export

```text
to_be_created.csv
```

Used for importing new products into Shopify.

#### Product Update Export

```text
to_be_updated.csv
```

Used for updating inventory, pricing, and product status.

#### Master Catalog Export

```text
supplier_products.csv
```

Acts as the local catalog reference.

---

## Architecture

```text
Supplier XML Feed
         │
         ▼
    XML Parser
         │
         ▼
 Product Discovery
         │
         ▼
 Playwright Scraper
         │
         ▼
 Content Extraction
         │
         ▼
 HTML Normalization
         │
         ▼
 Image Processing
         │
         ▼
 ImageKit CDN
         │
         ▼
 Product Enrichment
         │
         ▼
 Pricing & Inventory Rules
         │
         ▼
 Shopify CSV Exports
```

---

## Project Structure

### XML Processing Layer

Responsible for:

- XML parsing
- Product discovery
- Supplier data extraction
- Product filtering
- Inventory interpretation

---

### Scraping Layer

Responsible for:

- Authentication
- Browser automation
- Product page retrieval
- Dynamic content extraction
- Session handling

---

### Enrichment Layer

Responsible for:

- Product description extraction
- Technical specification extraction
- Product attribute normalization
- Weight extraction
- Content formatting

---

### Image Processing Layer

Responsible for:

- Image discovery
- Duplicate detection
- Image downloading
- CDN uploads
- Image replacement

---

### Export Layer

Responsible for:

- Product creation exports
- Product update exports
- Catalog persistence
- Shopify CSV formatting

---

## Technology Stack

### Backend

- Python

### Web Automation

- Playwright

### Content Processing

- BeautifulSoup
- HTML Parsing

### Data Processing

- XML
- CSV

### Integrations

- ImageKit CDN

### Infrastructure

- Linux
- Environment-based configuration

---

## Scalability Considerations

The platform was designed around large supplier catalogs and automated product onboarding workflows.

Key optimizations include:

- Incremental catalog processing
- Product history tracking
- Duplicate image detection
- Existing asset reuse
- Automated content normalization
- Structured CSV exports
- Session reuse during scraping

These optimizations allow efficient processing of large product catalogs while minimizing manual intervention.

---

## Future Improvements

Planned enhancements include:

- Multi-supplier support
- Parallel scraping workflows
- PostgreSQL integration
- Administration dashboard
- AI-assisted content enrichment
- Automated product categorization

---

## Status

Production use for active e-commerce operations.

Designed and developed as a custom product acquisition, enrichment, and Shopify catalog automation platform.
