# Template Features

WordZero provides a powerful template system that enables dynamic document generation from templates with variable substitution, conditional logic, and data binding. This chapter covers template creation, processing, and advanced template features.

## 🎯 Template Basics

### Creating Simple Templates

```go
import "github.com/ZeroHawkeye/wordZero/pkg/document"

// Create a template with variables
template := document.NewTemplate()

// Add content with placeholders
template.AddParagraph("Hello {{.Name}}, welcome to {{.Company}}!")
template.AddParagraph("Your position is: {{.Position}}")

// Define data for template
data := map[string]interface{}{
    "Name":     "John Doe",
    "Company":  "WordZero Corp",
    "Position": "Software Engineer",
}

// Process template with data
doc, err := template.Process(data)
if err != nil {
    log.Fatal(err)
}

// Save processed document
doc.Save("processed_template.docx")
```

### Template from File

```go
// Load template from existing document
template, err := document.LoadTemplate("template.docx")
if err != nil {
    log.Fatal(err)
}

// Process with data
data := map[string]interface{}{
    "Title":       "Annual Report",
    "Year":        2023,
    "Department":  "Sales",
}

doc, err := template.Process(data)
if err != nil {
    log.Fatal(err)
}
```

## 🔄 Variable Substitution

### Basic Variables

```go
template := document.NewTemplate()

// Text variables
template.AddParagraph("Welcome {{.FirstName}} {{.LastName}}")

// Numeric variables
template.AddParagraph("Total sales: ${{.Revenue}}")

// Date variables
template.AddParagraph("Report date: {{.Date}}")

// Data for processing
data := map[string]interface{}{
    "FirstName": "Alice",
    "LastName":  "Johnson", 
    "Revenue":   125000,
    "Date":      "2023-12-31",
}

doc, _ := template.Process(data)
```

### Nested Data Structures

```go
// Template with nested data
template := document.NewTemplate()
template.AddParagraph("Employee: {{.Employee.Name}}")
template.AddParagraph("Department: {{.Employee.Department.Name}}")
template.AddParagraph("Manager: {{.Employee.Department.Manager}}")

// Nested data structure
data := map[string]interface{}{
    "Employee": map[string]interface{}{
        "Name": "Bob Wilson",
        "Department": map[string]interface{}{
            "Name":    "Engineering",
            "Manager": "Sarah Smith",
        },
    },
}

doc, _ := template.Process(data)
```

## 💡 Best Practices

### 1. Template Organization
- Keep templates modular and reusable
- Use template inheritance for common layouts
- Separate data logic from presentation

### 2. Data Structure
- Use consistent data structures
- Validate data before processing
- Handle missing or null values gracefully

### 3. Performance
- Cache compiled templates for repeated use
- Minimize complex logic in templates
- Use efficient data structures

### 4. Error Handling
- Validate template syntax before processing
- Handle missing variables gracefully
- Provide meaningful error messages

## ⚠️ Common Issues

### Template Syntax Errors
- Check variable names and brackets
- Verify function calls and parameters
- Test templates with sample data

### Data Binding Problems
- Ensure data structure matches template expectations
- Handle null or missing values
- Validate data types

### Performance Issues
- Avoid complex calculations in templates
- Cache processed templates when possible
- Optimize data queries

## Next Steps

Continue learning about document optimization:

- [Best Practices](en-Best-Practices) - Performance optimization
- [API Reference](en-API-Reference) - Complete API documentation
- [Example Projects](en-Example-Projects) - Real-world examples

---

Master template features to create dynamic, data-driven documents!