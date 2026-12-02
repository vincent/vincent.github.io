+++
widget = "portfolio"
headless = true
active = true
weight = 60

title = "Projects"
subtitle = "A SELECTION FROM MY GITHUB"

[content]
  page_type = "project"
  filter_default = 0

  [[content.filter_button]]
    name = "All"
    tag = "*"

  [[content.filter_button]]
    name = "JavaScript"
    tag = "JavaScript"

  [[content.filter_button]]
    name = "Go"
    tag = "Go"

  [[content.filter_button]]
    name = "Svelte"
    tag = "Svelte"

  [[content.filter_button]]
    name = "3D & games"
    tag = "Games"

[design]
  columns = "2"
  # 1 = List, 3 = Card, 5 = Showcase
  view = 3
  flip_alt_rows = false

[design.background]

[advanced]
  css_style = ""
  css_class = ""
+++
