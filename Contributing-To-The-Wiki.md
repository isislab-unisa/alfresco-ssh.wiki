![Static Badge](https://img.shields.io/badge/alfresco--ssh-%23B77350?style=for-the-badge)
![Introduction Badge](https://img.shields.io/badge/Introduction-red?style=for-the-badge&logo=bookstack&logoColor=white&labelColor=black)

## Start contributing
To contribute to this GitHub Wiki, you can clone it locally using the following command:

```sh
git clone https://github.com/isislab-unisa/alfresco-ssh.wiki.git
```

> [!IMPORTANT]
> GitHub Wikis do not support pages in folders, so all pages files are stored in the root directory.
>
> But storing images in other folders **works**.

Alternatively, you can contribute in the browser on the Wiki page of the repository.

## Sidebar and footer
GitHub Wikis allow for a custom sidebar and footer using `_Sidebar.md` and `_Footer.md` files respectively. These files are automatically rendered by GitHub when they exist in the wiki root.

## Documentation standards
- **Bullet lists / Numeric lists**:
  - When a sentence is over, write a dot, except when:
    - The sentence is just a link.
    - You're listing objects (with just a couple of words at max).
- **Headers**:
  - Capitalize only the first letter of the sentence.
  - Use only `H2` and `H3` headers. If you need more, use lists or a bold sentence.
- **File names**:
  - Capitalize all words in the name.
  - Spaces must be represented by a `-` to make the file recognizable by the wiki.



## Badges
Badges are visual indicators used to highlight what section of the wiki is being viewed. They should be set at the top of the page. 

Below are examples of badges for various sections, along with their corresponding markdown code.

### Introduction section
![Introduction Badge](https://img.shields.io/badge/Introduction-red?style=for-the-badge&logo=bookstack&logoColor=white&labelColor=black)

```md
![Introduction Badge](https://img.shields.io/badge/Introduction-red?style=for-the-badge&logo=bookstack&logoColor=white&labelColor=black)
```

### Development section
![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)

```md
![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)
```

### Project Structure section
![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)

```md
![Project Structure Badge](https://img.shields.io/badge/Project_Structure-darkgreen?style=for-the-badge&logo=gitbook&logoColor=white&labelColor=black)
```

### Deployment section
![Deployment Badge](https://img.shields.io/badge/Deployment-yellow?style=for-the-badge&logo=docker&logoColor=white&labelColor=black)

```md
![Deployment Badge](https://img.shields.io/badge/Deployment-yellow?style=for-the-badge&logo=docker&logoColor=white&labelColor=black)
```


## Graphs
You can use [Mermaid](https://mermaid.js.org/syntax/flowchart.html) to create graphs in Markdown and render them when viewing the page.


### Colors of nodes

Use the `classDef` to define a class and input the optional styles:
- `fill`: background color
- `stroke`: border color
- `color`: font color

```
graph TD
  MyNode[Configuration]:::myclass 
  classDef myclass fill:#1E90FF,stroke:#000,color:#1E90FF;
```


## Templates
Use the following templates to maintain consistency and clarity across all wiki pages.

### General page
```md
![Introduction Badge](https://img.shields.io/badge/Introduction-red?style=for-the-badge&logo=bookstack&logoColor=white&labelColor=black)

## Overview
Provide a brief description of the topic covered in this page.

## Prerequisites
List any requirements or dependencies needed to follow this guide.

## Steps
1. Detailed explanation.
2. Detailed explanation.
3. Detailed explanation.

## Examples
Provide code snippets, screenshots, or examples to clarify the steps.

## Notes
Additional information, best practices...

### Useful links
- [Link 1](link1)
- [Link 2](link2)
- [Link 3](link3)
```

### Function or component page

```md
![Development Badge](https://img.shields.io/badge/Development-blue?style=for-the-badge&logo=htmx&logoColor=white&labelColor=black)

## Overview
Provide a brief description of the `function` or `component` covered in this page.

## Prerequisites
List any requirements or dependencies needed to follow this guide.

## Input
- **ParameterName1** (*type*): Description.
- **ParameterName2** (*type*): Description.

## Output
- **PossibleValue1** (*type*): Description.
- **PossibleValue2** (*type*): Description.

## Examples
Provide code snippets, screenshots, or examples to clarify the steps.

## Notes
Additional information, best practices...

### Useful links
- [Link 1](link1)
- [Link 2](link2)
- [Link 3](link3)
```

## Useful links
For more info refer to the [GitHub Docs](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki) page.