## Avoid `page.title` for layouting.

**Bad**
```
if (page.title === 'Homepage')
  hideSidebar();
```

**Good**
```
if (page.pathname === "")
  hideSidebar();
```

**Good**
```
if (page.originalPath === "documentation")
  addDocumentations();
```

**Good**
```
if (!page.showSidebar)
  hideSidebar();
```