## Avoid using `page.title` for constructing theme layouts.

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