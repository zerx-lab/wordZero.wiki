# Markdown转Word功能实现方案

## 概述

本文档详细描述了将Markdown文件转换为Word文档（.docx）的实现方案。该功能将利用goldmark作为Markdown解析引擎，结合WordZero现有的Word文档操作能力，实现高质量的格式转换。

## 技术选型

### Markdown解析引擎：goldmark

**选择理由：**
- ✅ 完全符合CommonMark 0.31.2规范
- ✅ 高度可扩展，支持自定义渲染器
- ✅ 性能优秀，与C语言cmark相当
- ✅ 支持GitHub Flavored Markdown (GFM)
- ✅ 丰富的扩展生态系统
- ✅ 纯Go实现，无外部依赖

**依赖库：**
```go
github.com/yuin/goldmark v1.7.12
github.com/yuin/goldmark/extension // GFM扩展
```

## 架构设计

### 核心组件

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Markdown文件   │ -> │  goldmark解析器   │ -> │  AST抽象语法树   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
                                                         v
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Word文档输出   │ <- │  WordZero渲染器   │ <- │  AST遍历处理    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

### 主要模块

1. **MarkdownParser** - Markdown解析模块
2. **WordRenderer** - Word文档渲染器
3. **ElementMapper** - Markdown元素到Word元素的映射器
4. **StyleManager** - 样式管理器
5. **ConfigManager** - 转换配置管理器

## 兼容性设计原则

### 与现有代码的兼容性

为确保不破坏现有实现，markdown转换功能遵循以下设计原则：

1. **独立包设计** - 创建独立的`pkg/markdown`包，不修改现有`pkg/document`包
2. **复用现有结构** - 使用现有的`document.PageSettings`、`document.PageMargin`等结构体
3. **扩展而非修改** - 通过组合和扩展现有接口，而不是修改现有方法签名
4. **向后兼容** - 确保现有的document包API完全不受影响

### 现有功能复用策略

| 功能域 | 现有实现 | 复用方式 |
|-------|---------|----------|
| 页面设置 | `document.PageSettings` | 直接使用现有结构体 |
| 样式管理 | `document.AddHeadingParagraph()` | 调用现有方法 |
| 表格操作 | `document.AddTable()` | 复用现有表格API |
| 图片处理 | `document.AddImageFromFile()` | 使用现有图片方法 |
| 脚注功能 | `document.AddFootnote()` | 调用现有脚注API |
| 目录生成 | `document.AddHeadingWithBookmark()` | 使用现有书签标题 |

### 命名冲突避免

- 新增接口以`Markdown`前缀命名（如`MarkdownConverter`）
- 内部类型使用`md`包前缀避免冲突
- 不在`document`包中添加新的公开类型

## 详细实现方案

### 1. 核心接口设计

```go
// MarkdownConverter 主要转换接口
type MarkdownConverter interface {
    // ConvertFile 转换单个文件
    ConvertFile(mdPath, docxPath string, options *ConvertOptions) error
    
    // ConvertBytes 转换字节数据
    ConvertBytes(mdContent []byte, options *ConvertOptions) (*document.Document, error)
    
    // ConvertString 转换字符串
    ConvertString(mdContent string, options *ConvertOptions) (*document.Document, error)
    
    // BatchConvert 批量转换
    BatchConvert(inputs []string, outputDir string, options *ConvertOptions) error
}

// ConvertOptions 转换选项配置
type ConvertOptions struct {
    // 基础配置
    EnableGFM          bool                    // 启用GitHub Flavored Markdown
    EnableFootnotes    bool                    // 启用脚注支持
    EnableTables       bool                    // 启用表格支持
    EnableTaskList     bool                    // 启用任务列表
    
    // 样式配置
    StyleMapping       map[string]string       // 自定义样式映射
    DefaultFontFamily  string                  // 默认字体
    DefaultFontSize    float64                 // 默认字号
    
    // 图片处理
    ImageBasePath      string                  // 图片基础路径
    EmbedImages        bool                    // 是否嵌入图片
    MaxImageWidth      float64                 // 最大图片宽度（英寸）
    
    // 链接处理
    PreserveLinkStyle  bool                    // 保留链接样式
    ConvertToBookmarks bool                    // 内部链接转书签
    
    // 文档设置
    GenerateTOC        bool                    // 生成目录
    TOCMaxLevel        int                     // 目录最大级别
    PageSettings       *document.PageSettings  // 页面设置（使用现有结构）
    
    // 错误处理
    StrictMode         bool                    // 严格模式
    IgnoreErrors       bool                    // 忽略转换错误
    ErrorCallback      func(error)             // 错误回调
    
    // 进度报告
    ProgressCallback   func(int, int)          // 进度回调
}
```

### 2. Markdown元素到Word元素映射

| Markdown语法 | Word元素 | 实现方式 |
|-------------|----------|----------|
| `# 标题` | Heading1样式 | `AddHeadingParagraph(text, 1)` |
| `## 标题` | Heading2样式 | `AddHeadingParagraph(text, 2)` |
| `**粗体**` | 粗体格式 | `RunProperties.Bold = true` |
| `*斜体*` | 斜体格式 | `RunProperties.Italic = true` |
| `` `代码` `` | 代码字符样式 | 应用CodeChar样式 |
| ```` 代码块 ```` | 代码块样式 | 应用CodeBlock样式 |
| `[链接](url)` | 超链接 | `AddHyperlink()` |
| `![图片](src)` | 图片 | `AddImageFromFile()` |
| `> 引用` | 引用样式 | 应用Quote样式 |
| `- 列表` | 项目符号列表 | `AddBulletList()` |
| `1. 列表` | 编号列表 | `AddNumberedList()` |
| `\| 表格 \|` | Word表格 | `AddTable()` |
| `~~删除线~~` | 删除线格式 | `RunProperties.Strike = true` |
| `---` | 分页符 | `AddPageBreak()` |
| `[^1]` | 脚注 | `AddFootnote()` |

### 3. 实现步骤

#### 第一阶段：基础框架

1. **创建核心模块文件**
   ```
   pkg/markdown/
   ├── converter.go      // 主转换器
   ├── parser.go         // Markdown解析器
   ├── renderer.go       // Word渲染器
   ├── mapper.go         // 元素映射器
   ├── config.go         // 配置管理
   └── errors.go         // 错误定义
   ```

2. **集成goldmark库**
   ```bash
   go get github.com/yuin/goldmark@v1.7.12
   go get github.com/yuin/goldmark/extension
   ```

3. **实现基础转换框架**
   - 创建MarkdownConverter接口实现
   - 实现ConvertString和ConvertBytes方法
   - 建立基本的AST遍历机制

#### 第二阶段：基础语法支持

1. **标题转换**
   - H1-H6 → Heading1-6样式
   - 自动生成书签（用于目录）

2. **文本格式化**
   - 粗体、斜体、粗斜体
   - 行内代码样式
   - 删除线支持

3. **段落处理**
   - 正文段落
   - 引用块样式
   - 换行符处理

#### 第三阶段：列表和表格

1. **列表转换**
   - 无序列表（项目符号）
   - 有序列表（编号）
   - 嵌套列表支持
   - 任务列表（复选框）

2. **表格转换**
   - 基础表格结构
   - 表头样式
   - 单元格对齐
   - 表格边框

#### 第四阶段：高级功能

1. **链接和图片**
   - 超链接转换
   - 图片插入和调整
   - 相对路径解析

2. **代码块**
   - 代码块样式应用
   - 语法高亮（可选）

3. **扩展功能**
   - 脚注转换
   - 分割线/分页符
   - 前言元数据处理

#### 第五阶段：GFM支持和优化

1. **GitHub Flavored Markdown**
   - 扩展表格语法
   - 自动链接
   - 任务列表增强

2. **转换质量优化**
   - 错误处理机制
   - 格式保持优化
   - 性能优化

### 4. 核心代码示例

#### 基础转换器实现

```go
package markdown

import (
    "github.com/yuin/goldmark"
    "github.com/yuin/goldmark/ast"
    "github.com/yuin/goldmark/extension"
    "github.com/yuin/goldmark/parser"
    "github.com/yuin/goldmark/text"
    "github.com/ZeroHawkeye/wordZero/pkg/document"
)

type Converter struct {
    md   goldmark.Markdown
    opts *ConvertOptions
}

func NewConverter(opts *ConvertOptions) *Converter {
    if opts == nil {
        opts = DefaultOptions()
    }
    
    extensions := []goldmark.Extender{}
    if opts.EnableGFM {
        extensions = append(extensions, extension.GFM)
    }
    if opts.EnableFootnotes {
        extensions = append(extensions, extension.Footnote)
    }
    
    md := goldmark.New(
        goldmark.WithExtensions(extensions...),
        goldmark.WithParserOptions(
            parser.WithAutoHeadingID(),
        ),
    )
    
    return &Converter{md: md, opts: opts}
}

func (c *Converter) ConvertString(content string, opts *ConvertOptions) (*document.Document, error) {
    return c.ConvertBytes([]byte(content), opts)
}

func (c *Converter) ConvertBytes(content []byte, opts *ConvertOptions) (*document.Document, error) {
    if opts != nil {
        c.opts = opts
    }
    
    doc := document.New()
    reader := text.NewReader(content)
    astDoc := c.md.Parser().Parse(reader)
    
    renderer := &WordRenderer{
        doc:  doc,
        opts: c.opts,
    }
    
    return doc, renderer.Render(astDoc, content)
}
```

#### Word渲染器实现

```go
type WordRenderer struct {
    doc  *document.Document
    opts *ConvertOptions
}

func (r *WordRenderer) Render(astDoc ast.Node, source []byte) error {
    return ast.Walk(astDoc, func(node ast.Node, entering bool) (ast.WalkStatus, error) {
        if !entering {
            return ast.WalkContinue, nil
        }
        
        switch n := node.(type) {
        case *ast.Heading:
            return r.renderHeading(n, source)
        case *ast.Paragraph:
            return r.renderParagraph(n, source)
        case *ast.List:
            return r.renderList(n, source)
        case *ast.Table:
            return r.renderTable(n, source)
        case *ast.Image:
            return r.renderImage(n, source)
        case *ast.Link:
            return r.renderLink(n, source)
        // 更多节点类型...
        }
        
        return ast.WalkContinue, nil
    })
}

func (r *WordRenderer) renderHeading(node *ast.Heading, source []byte) (ast.WalkStatus, error) {
    text := string(node.Text(source))
    level := node.Level
    
    // 使用现有的API，确保兼容性
    if r.opts.GenerateTOC && level <= r.opts.TOCMaxLevel {
        // 复用现有的AddHeadingWithBookmark方法
        r.doc.AddHeadingWithBookmark(text, level, "")
    } else {
        // 复用现有的AddHeadingParagraph方法
        r.doc.AddHeadingParagraph(text, level)
    }
    
    return ast.WalkSkipChildren, nil
}
```

### 5. 测试方案

#### 单元测试

```go
func TestBasicConversion(t *testing.T) {
    converter := NewConverter(DefaultOptions())
    
    markdown := `
# 标题一
这是一个段落，包含**粗体**和*斜体*文本。

## 标题二
- 列表项1
- 列表项2

| 列1 | 列2 |
|-----|-----|
| 数据1 | 数据2 |
`
    
    doc, err := converter.ConvertString(markdown, nil)
    assert.NoError(t, err)
    assert.NotNil(t, doc)
    
    // 验证转换结果
    // ...
}
```

#### 集成测试

```go
func TestFileConversion(t *testing.T) {
    converter := NewConverter(DefaultOptions())
    
    err := converter.ConvertFile("test.md", "test.docx", nil)
    assert.NoError(t, err)
    
    // 验证输出文件
    assert.FileExists(t, "test.docx")
}
```

### 6. 配置示例

```go
// 默认配置
func DefaultOptions() *ConvertOptions {
    return &ConvertOptions{
        EnableGFM:         true,
        EnableFootnotes:   true,
        EnableTables:      true,
        EnableTaskList:    true,
        DefaultFontFamily: "Calibri",
        DefaultFontSize:   11.0,
        EmbedImages:       false,
        MaxImageWidth:     6.0, // 英寸
        GenerateTOC:       true,
        TOCMaxLevel:       3,
        StrictMode:        false,
        IgnoreErrors:      true,
    }
}

// 高质量转换配置
func HighQualityOptions() *ConvertOptions {
    opts := DefaultOptions()
    opts.EmbedImages = true
    opts.PreserveLinkStyle = true
    opts.ConvertToBookmarks = true
    opts.StrictMode = true
    opts.IgnoreErrors = false
    return opts
}
```

## 使用示例

### 基本使用

```go
package main

import (
    "fmt"
    "github.com/ZeroHawkeye/wordZero/pkg/markdown"
)

func main() {
    converter := markdown.NewConverter(markdown.DefaultOptions())
    
    // 转换字符串
    doc, err := converter.ConvertString("# Hello World\n\n这是一个**测试**文档。", nil)
    if err != nil {
        panic(err)
    }
    
    // 保存文档
    err = doc.Save("output.docx")
    if err != nil {
        panic(err)
    }
    
    fmt.Println("转换完成！")
}
```

### 高级配置

```go
func main() {
    options := &markdown.ConvertOptions{
        EnableGFM:      true,
        GenerateTOC:    true,
        TOCMaxLevel:    2,
        EmbedImages:    true,
        MaxImageWidth:  5.0,
        ProgressCallback: func(current, total int) {
            fmt.Printf("进度: %d/%d\n", current, total)
        },
    }
    
    converter := markdown.NewConverter(options)
    
    // 批量转换
    files := []string{"doc1.md", "doc2.md", "doc3.md"}
    err := converter.BatchConvert(files, "output/", options)
    if err != nil {
        panic(err)
    }
}
```

## 扩展和自定义

### 自定义样式映射

```go
options := &ConvertOptions{
    StyleMapping: map[string]string{
        "heading1": "CustomTitle",
        "quote":    "CustomQuote",
        "code":     "CustomCode",
    },
}
```

### 自定义渲染器

```go
type CustomRenderer struct {
    *WordRenderer
}

func (r *CustomRenderer) renderCustomElement(node ast.Node, source []byte) error {
    // 自定义渲染逻辑，复用现有document方法
    return nil
}
```

### 扩展现有功能（安全方式）

```go
// 通过组合扩展，而非修改现有结构
type EnhancedDocument struct {
    *document.Document
    mdOptions *ConvertOptions
}

// 添加markdown特定的方法，不影响原有Document
func (ed *EnhancedDocument) ApplyMarkdownStyles() {
    // 使用现有的样式API进行配置
    // 不修改document.Document的任何现有方法
}

// 安全的样式映射，复用现有样式系统
func (r *WordRenderer) applyTextStyle(run *document.Run, mdStyle string) {
    switch mdStyle {
    case "bold":
        // 使用现有的格式设置方法
        if run.Properties == nil {
            run.Properties = &document.RunProperties{}
        }
        run.Properties.Bold = &document.BoolValue{Val: "true"}
    case "italic":
        if run.Properties == nil {
            run.Properties = &document.RunProperties{}
        }
        run.Properties.Italic = &document.BoolValue{Val: "true"}
    // 更多样式映射...
    }
}
```

## 性能考虑

1. **流式处理** - 对于大型文档使用流式解析
2. **内存管理** - 及时释放不需要的AST节点
3. **并发处理** - 批量转换时使用goroutine
4. **缓存机制** - 缓存样式和配置对象

## 错误处理

1. **语法错误** - 记录但不中断转换
2. **资源缺失** - 图片文件不存在时的处理
3. **格式不支持** - 未支持的Markdown扩展语法
4. **文件IO错误** - 读写文件时的错误处理

## 部署和分发

### 作为库使用

```go
go get github.com/ZeroHawkeye/wordZero/pkg/markdown
```

### 作为命令行工具

```bash
go install github.com/ZeroHawkeye/wordZero/cmd/md2docx
md2docx input.md output.docx
```

## 实施注意事项

### 兼容性检查清单

在实施markdown转换功能时，请确保：

1. **✅ 不修改现有导出类型** - 所有`pkg/document`中的公开类型保持不变
2. **✅ 不修改现有方法签名** - 现有方法的参数和返回值不变
3. **✅ 不添加新的依赖到document包** - goldmark等依赖仅在markdown包中使用
4. **✅ 测试向后兼容** - 确保现有测试全部通过
5. **✅ 文档API保持一致** - 现有API文档不需要更新

### 开发阶段验证

每个开发阶段完成后，运行以下验证：

```bash
# 1. 确保现有测试通过
go test ./pkg/document/...

# 2. 检查API兼容性
go test ./test/...

# 3. 验证示例代码工作正常
go run examples/basic/main.go
go run examples/table/main.go

# 4. 检查markdown包独立性
go test ./pkg/markdown/...
```

### 版本管理策略

- **主版本号不变** - 这是新增功能，不是破坏性变更
- **次版本号递增** - 新增markdown转换功能
- **保持API稳定性** - 现有用户代码无需修改

## 后续扩展方向

1. **数学公式支持** - 集成MathJax或KaTeX
2. **图表支持** - 支持Mermaid图表转换
3. **模板系统** - 基于Word模板的转换
4. **Web界面** - 提供在线转换服务
5. **API服务** - RESTful API接口

---

**注意**: 本方案严格遵循向后兼容原则，不包含任何破坏性变更。数学公式和Mermaid图表的转换将在后续版本中考虑实现。 