---
name: Blazor design rules
description: Blazor design edit rules. Use when editing Blazor source from Design Mode or for design changes in that stack.
trigger: manual
---
# Blazor: Design Mode edit rules

Blazor. Click to source uses search: Blazor renders components without file markers. Components are .razor files (markup plus an @code block); routable pages have @page.
Change classes in the markup; keep @bind, @onclick, @code and render-mode attributes intact.
Scoped CSS is Name.razor.css next to the component (CSS isolation); global styles in wwwroot/app.css.
