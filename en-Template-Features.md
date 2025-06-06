# Template Features Implementation Tutorial

WordZero provides a powerful template engine that supports dynamic content generation, variable substitution, conditional rendering, loop processing, and other advanced features. This tutorial will detail how to use template functionality to create dynamic documents.

## Table of Contents

1. [Template Engine Overview](#template-engine-overview)
2. [Core Concepts](#core-concepts)
3. [Basic Features](#basic-features)
4. [Advanced Features](#advanced-features)
5. [Practical Application Examples](#practical-application-examples)
6. [Template Example Index](#template-example-index)
7. [Best Practices](#best-practices)
8. [Error Handling](#error-handling)
9. [Performance Optimization](#performance-optimization)

## Template Engine Overview

### What is a Template Engine

The template engine is WordZero's dynamic document generation tool that allows you to:

- **Dynamic Content Replacement**: Use variable placeholders to dynamically replace document content
- **Conditional Rendering**: Decide whether to display certain content based on conditions
- **Loop Processing**: Handle list data and automatically generate repeated content
- **Template Inheritance**: Create extended templates based on base templates
- **Struct Binding**: Generate template data directly from Go structs
- **Image Placeholders**: Insert images dynamically using placeholder syntax ✨ **New**

### Supported Template Syntax

| Syntax | Description | Example |
|--------|-------------|---------|
| `{{variableName}}` | Variable substitution | `{{customerName}}` |
| `{{#if condition}}...{{/if}}` | Conditional statement | `{{#if isVip}}VIP content{{/if}}` |
| `{{#each list}}...{{/each}}` | Loop statement | `{{#each items}}{{name}}{{/each}}` |
| `{{#image variableName}}` | Image placeholder | `{{#image productImage}}` |
| `{{extends "templateName"}}` | Template inheritance | `{{extends "base_template"}}` |
| `{{#block "blockName"}}...{{/block}}` | Block definition/override | `{{#block "content"}}content{{/block}}` |
| `{{this}}` | Current loop item value | Used within loops |
| `{{@index}}` | Loop index | 0,1,2... |
| `{{@first}}` | Whether first item | true/false |
| `{{@last}}` | Whether last item | true/false |

## Core Concepts

### 1. TemplateEngine (Template Engine)

The template engine is the core of the entire template system, responsible for template loading, parsing, caching, and rendering.

```go
// Create template engine
engine := document.NewTemplateEngine()

// Set base path (optional)
engine.SetBasePath("templates/")

// Clear cache
engine.ClearCache()

// Remove specific template
engine.RemoveTemplate("template_name")
```

### 2. TemplateRenderer (Template Renderer) ✨ **Recommended**

The template renderer is an advanced wrapper for the template engine, providing a more user-friendly API and comprehensive logging functionality.

```go
// Create template renderer (recommended approach)
renderer := document.NewTemplateRenderer()

// Set logging
renderer.SetLogging(true)  // Enable logging
renderer.SetLogging(false) // Disable logging
```

## Basic Features

### 1. Creating and Managing Template Engine

#### NewTemplateEngine()
Create a new template engine instance.

```go
engine := document.NewTemplateEngine()
```

#### NewTemplateRenderer() ✨ **Recommended**
Create a new template renderer instance (recommended).

```go
renderer := document.NewTemplateRenderer()
```

### 2. Loading Templates

#### LoadTemplate(name, content string)
Load template from string content.

```go
templateContent := `
Hello {{name}}!
Welcome to {{company}}.
`

template, err := engine.LoadTemplate("greeting", templateContent)
if err != nil {
    log.Fatal(err)
}
```

#### LoadTemplateFromFile(name, filePath string) - TemplateRenderer ✨ **New**
Load template from DOCX file (only available in TemplateRenderer).

```go
renderer := document.NewTemplateRenderer()

// Load template from existing DOCX file
template, err := renderer.LoadTemplateFromFile("invoice_template", "templates/invoice.docx")
if err != nil {
    log.Fatal(err)
}

// Renderer automatically logs the loading process
```

### 3. Template Data Operations

#### NewTemplateData()
Create a new template data instance.

```go
data := document.NewTemplateData()
```

#### Setting Data

```go
// Set single variable
data.SetVariable("name", "John Doe")
data.SetVariable("age", 30)

// Batch set variables
variables := map[string]interface{}{
    "title": "Welcome Document",
    "date":  "2024-12-01",
}
data.SetVariables(variables)

// Set list data
items := []interface{}{
    map[string]interface{}{"name": "Product 1", "price": 100},
    map[string]interface{}{"name": "Product 2", "price": 200},
}
data.SetList("products", items)

// Set conditions
data.SetCondition("isVip", true)
data.SetCondition("showDiscount", false)
```

## Advanced Features

### 1. Image Placeholders ✨ **New Feature**

Use `{{#image variableName}}` syntax to insert image placeholders in templates.

#### Basic Image Placeholder Syntax

```go
templateContent := `
Product Introduction Document

Product Name: {{productName}}

Product Image:
{{#image productImage}}

Product Description: {{productDescription}}
Price: {{price}}
`

// Create template engine
engine := document.NewTemplateEngine()
engine.LoadTemplate("product_intro", templateContent)

// Prepare data
data := document.NewTemplateData()
data.SetVariable("productName", "Smart Watch Pro")
data.SetVariable("productDescription", "Powerful smart watch")
data.SetVariable("price", "$299")

// Configure image style
imageConfig := &document.ImageConfig{
    Position:  document.ImagePositionInline,
    Alignment: document.AlignCenter,
    Size: &document.ImageSize{
        Width:           100, // 100mm width
        KeepAspectRatio: true,
    },
    AltText: "Product image",
    Title:   "Smart Watch Pro",
}

// Set image data (supports binary data)
imageData := loadImageFromFile("product.png") // Your image loading function
data.SetImageFromData("productImage", imageData, imageConfig)

// Render template
doc, _ := engine.RenderToDocument("product_intro", data)
doc.Save("product_intro.docx")
```

#### Image Configuration Options

```go
// Complete image configuration example
imageConfig := &document.ImageConfig{
    // Image position
    Position: document.ImagePositionInline, // Inline (default) | Float left | Float right
    
    // Alignment (for inline images)
    Alignment: document.AlignCenter, // Left | Center | Right
    
    // Image size
    Size: &document.ImageSize{
        Width:           80,   // Width (millimeters)
        Height:          60,   // Height (millimeters)
        KeepAspectRatio: true, // Keep aspect ratio
    },
    
    // Text wrapping
    WrapText: document.ImageWrapSquare, // None | Square | Tight | Top and bottom
    
    // Image description
    AltText: "Product display image",
    Title:   "Smart watch display",
    
    // Offset (millimeters)
    OffsetX: 5.0,  // Horizontal offset
    OffsetY: 3.0,  // Vertical offset
}
```

#### Multi-Image Template Example

```go
templateContent := `
Installation Guide: {{title}}

Step 1: {{step1Description}}
{{#image step1Image}}

Step 2: {{step2Description}}
{{#image step2Image}}

Step 3: {{step3Description}}
{{#image step3Image}}

Installation complete!
`

data := document.NewTemplateData()
data.SetVariable("title", "Device Installation Guide")
data.SetVariable("step1Description", "Unpack and remove all components")
data.SetVariable("step2Description", "Connect power cable")
data.SetVariable("step3Description", "Start device")

// Configure different images for each step
stepImageConfig := &document.ImageConfig{
    Position:  document.ImagePositionInline,
    Alignment: document.AlignCenter,
    Size: &document.ImageSize{
        Width:           70,
        KeepAspectRatio: true,
    },
}

// Set multiple images
step1ImageData := loadImageFromFile("step1.png")
step2ImageData := loadImageFromFile("step2.png") 
step3ImageData := loadImageFromFile("step3.png")

data.SetImageFromData("step1Image", step1ImageData, stepImageConfig)
data.SetImageFromData("step2Image", step2ImageData, stepImageConfig)
data.SetImageFromData("step3Image", step3ImageData, stepImageConfig)

doc, _ := engine.RenderToDocument("install_guide", data)
```

#### Supported Image Formats

WordZero supports the following image formats:
- **JPEG** (.jpg, .jpeg)
- **PNG** (.png) - Supports transparent backgrounds
- **GIF** (.gif) - Supports animation

### 2. Variable Substitution

Basic variable substitution uses `{{variableName}}` syntax.

```go
templateContent := `
Customer Information
Name: {{customerName}}
Phone: {{phone}}
Email: {{email}}
Registration Date: {{registerDate}}
`

data := document.NewTemplateData()
data.SetVariable("customerName", "John Smith")
data.SetVariable("phone", "555-0000-0000")
data.SetVariable("email", "john.smith@example.com")
data.SetVariable("registerDate", "2024-12-01")
```

### 3. Conditional Statements

Use `{{#if condition}}...{{/if}}` syntax for conditional rendering.

```go
templateContent := `
User Report

Basic Information:
Username: {{username}}

{{#if isPremium}}
🎖️ Distinguished Premium Member
You enjoy the following privileges:
- Unlimited downloads
- Priority customer support
- Exclusive event invitations
{{/if}}

{{#if hasUnreadMessages}}
📧 You have {{unreadCount}} unread messages
{{/if}}
`

data := document.NewTemplateData()
data.SetVariable("username", "Premium User")
data.SetVariable("unreadCount", 5)
data.SetCondition("isPremium", true)
data.SetCondition("hasUnreadMessages", true)
```

### 4. Loop Statements

Use `{{#each listName}}...{{/each}}` syntax to process list data.

```go
templateContent := `
Sales Report

Product Sales Details:
{{#each products}}
{{@index}}. Product Name: {{name}}
   Sales Quantity: {{quantity}} units
   Unit Price: ${{price}}
   Total Amount: ${{total}}
   {{#if isPopular}}⭐ Hot-selling product{{/if}}
   
{{/each}}

Grand Total: ${{grandTotal}}
`

// Prepare product data
products := []interface{}{
    map[string]interface{}{
        "name":      "WordZero Professional",
        "quantity":  150,
        "price":     299.00,
        "total":     44850.00,
        "isPopular": true,
    },
}

data := document.NewTemplateData()
data.SetList("products", products)
data.SetVariable("grandTotal", 44850.00)
```

## Practical Application Examples

### Product Catalog with Images ✨ **Image Placeholder Example**

```go
func generateProductCatalogWithImages() {
    engine := document.NewTemplateEngine()
    
    catalogTemplate := `{{companyName}} Product Catalog 2024

Welcome to browse our latest product series!

{{#each products}}
Product {{@index}}: {{name}}

Product Image:
{{#image productImage}}

Product Information:
- Model: {{model}}
- Price: {{price}}
- Stock Status: {{#if inStock}}✅ In Stock{{/if}}{{#unless inStock}}❌ Out of Stock{{/unless}}

Product Features:
{{#each features}}
• {{this}}
{{/each}}

{{#if hasPromotion}}
🎉 Special Offer: {{promotionText}}
{{/if}}

---
{{/each}}

Contact Us:
Phone: {{contactPhone}}
Email: {{contactEmail}}
Address: {{contactAddress}}
`

    engine.LoadTemplate("product_catalog", catalogTemplate)
    
    // Prepare product data
    data := document.NewTemplateData()
    data.SetVariable("companyName", "Innovation Tech")
    data.SetVariable("contactPhone", "1-800-123-4567")
    data.SetVariable("contactEmail", "sales@example.com")
    data.SetVariable("contactAddress", "123 Tech Park, Innovation City")
    
    // Create product list (including images)
    products := []interface{}{
        map[string]interface{}{
            "name":         "Smart Speaker Pro",
            "model":        "AS-2024-Pro",
            "price":        "$199",
            "inStock":      true,
            "hasPromotion": true,
            "promotionText": "Limited time 10% off",
            "features":      []interface{}{"AI Voice Assistant", "360° Surround Sound", "Smart Home Control"},
            "productImage": "speaker_image",
        },
    }
    data.SetList("products", products)
    
    // Configure image for product
    speakerImageConfig := &document.ImageConfig{
        Position:  document.ImagePositionInline,
        Alignment: document.AlignCenter,
        Size: &document.ImageSize{
            Width:           80,
            KeepAspectRatio: true,
        },
        AltText: "Smart speaker product image",
        Title:   "Smart Speaker Pro",
    }
    speakerImageData := createProductImage(200, 150, "Smart Speaker")
    data.SetImageFromData("speaker_image", speakerImageData, speakerImageConfig)
    
    // Render and save
    doc, _ := engine.RenderToDocument("product_catalog", data)
    doc.Save("examples/output/product_catalog_with_images.docx")
}
```

## Template Example Index

### 🖼️ Image Template Examples ✨ **New Feature**
- **Product Catalog with Images** - Image placeholder syntax, multi-image configuration, loop image processing

### Template Feature Demonstrations

| Template Feature | Basic | Images | Advanced |
|-----------------|-------|--------|----------|
| Variable Substitution | ✅ | ✅ | ✅ |
| Conditional Statements | ✅ | ✅ | ✅ |
| Loop Statements | ✅ | ✅ | ✅ |
| Image Placeholders | ❌ | ✅ | ✅ |
| Template Inheritance | ❌ | ❌ | ✅ |

## Best Practices

### 1. Template Design Principles

#### Prioritize TemplateRenderer ✨
```go
// ✅ Recommended: Use TemplateRenderer
renderer := document.NewTemplateRenderer()
renderer.SetLogging(true)
template, _ := renderer.LoadTemplateFromFile("invoice", "templates/invoice.docx")
doc, _ := renderer.RenderTemplate("invoice", data)
```

#### Image Processing Best Practices

```go
// ✅ Recommended: Reasonable image size
imageConfig := &document.ImageConfig{
    Size: &document.ImageSize{
        Width:           100, // Moderate width
        KeepAspectRatio: true, // Keep aspect ratio
    },
}

// ✅ Recommended: Set alt text and title
imageConfig.AltText = "Product display image"
imageConfig.Title = "Smart device product image"

// ❌ Avoid: Oversized images
imageConfig.Size.Width = 300 // May cause page layout issues
```

### 2. Data Organization

#### Reasonable Use of Structs
```go
type OrderInfo struct {
    OrderNumber    string
    CustomerName   string
    OrderDate      string
    TotalAmount    float64
    IsExpressDelivery bool
}

// Use struct to automatically fill template data
order := OrderInfo{
    OrderNumber:       "ORD20241201001",
    CustomerName:      "John Doe",
    OrderDate:         "2024-12-01",
    TotalAmount:       299.99,
    IsExpressDelivery: true,
}

data := document.NewTemplateData()
data.FromStruct(order)
```

## Error Handling

### Template-Related Error Types

WordZero defines the following template-related errors:

```go
// Template not found
ErrTemplateNotFound = NewDocumentError("template_not_found", fmt.Errorf("template not found"), "")

// Template syntax error
ErrTemplateSyntaxError = NewDocumentError("template_syntax_error", fmt.Errorf("template syntax error"), "")

// Template rendering error
ErrTemplateRenderError = NewDocumentError("template_render_error", fmt.Errorf("template render error"), "")
```

## Performance Optimization

### 1. Template Caching

The template engine has built-in caching mechanism that automatically caches loaded templates.

```go
// First template load (slower)
template1, _ := engine.LoadTemplate("test", content)

// Subsequent template retrieval (fast, from cache)
template2, _ := engine.GetTemplate("test")
```

### 2. Batch Data Setting

```go
// ✅ Recommended: Batch set variables
variables := map[string]interface{}{
    "name":    "John Doe",
    "age":     30,
    "email":   "john@example.com",
    "phone":   "555-0000-0000",
}
data.SetVariables(variables)
```

## Summary

WordZero's template functionality provides a powerful and flexible solution for dynamic document generation. By properly using variable substitution, conditional rendering, loop processing, image placeholders, and template inheritance features, you can easily create complex dynamic documents.

### Key Points

1. **Template Renderer**: Use `NewTemplateRenderer()` to create renderer instance (recommended)
2. **Template Engine**: Use `NewTemplateEngine()` to create engine instance (low-level API)
3. **Template Loading**: Support loading from strings, existing documents, and DOCX files
4. **Data Binding**: Support manual setting and automatic struct binding
5. **Syntax Support**: Complete syntax including variables, conditions, loops, image placeholders, inheritance
6. **Image Processing**: Support `{{#image variableName}}` syntax for inserting images with rich configuration ✨ **New**
7. **Template Analysis**: Automatic analysis of template structure and dependencies
8. **Logging**: Comprehensive logging system for debugging and monitoring
9. **Error Handling**: Complete validation and error handling mechanisms
10. **Performance Optimization**: Built-in caching and optimization recommendations

### Implementation Status

All features mentioned in the documentation are fully implemented and tested:

- ✅ Template engine core functionality
- ✅ Template renderer advanced wrapper ✨ **New**
- ✅ Variable substitution and conditional rendering
- ✅ Loop processing and context variables
- ✅ Image placeholder functionality ✨ **New Feature**
- ✅ Template inheritance mechanism
- ✅ Struct data binding
- ✅ Template analysis functionality ✨ **New**
- ✅ Loading templates from DOCX files ✨ **New**
- ✅ Comprehensive logging system ✨ **New**
- ✅ Automatic template data validation ✨ **New**
- ✅ Template validation and error handling
- ✅ Cache management and performance optimization
- ✅ Complete test suite

Through this tutorial, you should be able to proficiently use WordZero's template functionality to meet various dynamic document generation needs.

---

Master template features to create dynamic, data-driven documents with image support!